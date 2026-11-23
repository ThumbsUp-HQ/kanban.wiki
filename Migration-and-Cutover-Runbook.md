# [Guide] Legacy Tracker Migration and Cutover Runbook

## Overview

Organizations seeking to escape SaaS paywalls, Jira seat taxes, and single-vendor agent lock-in require a safe, deterministic migration path. Legacy project management tools often store data in proprietary formats, making manual migration prone to data loss, dropped comments, and broken ticket linkages.

👍kanban provides a battle-tested **7-Phase Live Cutover Protocol** (`docs/CUTOVER.md`) designed for migrating from legacy issue trackers (such as Jira, Vibe Kanban, or self-hosted boards) to 👍kanban with zero data loss and minimal operational disruption.

---

## The 7-Phase Live Cutover Protocol

```mermaid
flowchart TD
    P1["Phase 1: Pre-Cutover Readiness & Schema Alignment<br/>- Deploy target stack, configure Multi-Card Auth<br/>- Run healthchecks and verify checksums"]
    P2["Phase 2: Read-Only Freeze of Source Platform<br/>- Place legacy tracker in maintenance mode<br/>- Capture baseline snapshot"]
    P3["Phase 3: Extraction & Markdown Normalization<br/>- Ingest JSON/XML export<br/>- Run Unicode Surrogate & Paste-Jacking pipeline"]
    P4["Phase 4: Universal Object Graph Hydration & Linking<br/>- Populate UOG spine & typed object_links<br/>- Generate redirect aliases"]
    P5["Phase 5: Six Non-Bypassable Verification Gates<br/>- Entity counts, Link Auditor, Markdown fidelity,<br/>ACL parity, MCP health, SLA latency"]
    P6["Phase 6: DNS Cutover & Traffic Switch<br/>- Point domain to 👍kanban Caddy ingress"]
    P7["Phase 7: Post-Cutover Monitoring & Rollback Window<br/>- 7-day read-only fallback window"]

    P1 --> P2
    P2 --> P3
    P3 --> P4
    P4 --> P5
    P5 -->|Certified PASSED| P6
    P6 --> P7
```

![Standalone to Production Compose Export](images/27-standalone-compose-export.png)

### Phase 1: Pre-Cutover Readiness and Schema Alignment
- Deploy target 👍kanban production stack.
- Configure Multi-Card Authentication cards to match source identity providers (OIDC/SAML/LDAP).
- Run migration pre-flight checks: `uv run kanban-ctl ops healthcheck` and verify source export snapshot checksums (`sha256sum -c manifest.sha256`).

### Phase 2: Read-Only Freeze of Source Platform
- Place the legacy tracker instance into read-only maintenance mode.
- Notify engineering teams and pause active CI/CD webhooks.
- Capture baseline snapshot of source database.

### Phase 3: Extraction and Markdown Normalization
- Extract work items, cycles, modules, pages, stickies, and attachments via source tracker export APIs.
- Pass all textual descriptions and comments through the 👍kanban **Canonical Markdown Pipeline**:
  - Rejects Unicode lone surrogates.
  - Strips hidden DOM paste-jacking sequences.
  - Converts legacy HTML into clean, standardized CommonMark.

### Phase 4: Universal Object Graph Hydration
- Ingest normalized objects into the PostgreSQL Universal Object Graph (`kanban_migrator`).
- Translate legacy issue references (`PROJ-123`) into canonical 👍kanban identifiers while creating redirect aliases.
- Establish typed `object_links` for all parent-child relationships, sub-issues, and blockers.

### Phase 5: The Six Non-Bypassable Verification Gates
Before DNS can be redirected, the migration must pass all 6 automated verification gates:

```mermaid
flowchart LR
    Gate1["Gate 1<br/>Entity Parity"] --> Gate2["Gate 2<br/>Link Auditor"]
    Gate2 --> Gate3["Gate 3<br/>Markdown Fidelity"]
    Gate3 --> Gate4["Gate 4<br/>ACL Parity"]
    Gate4 --> Gate5["Gate 5<br/>MCP Health"]
    Gate5 --> Gate6["Gate 6<br/>SLA Latency"]
    Gate6 --> Cutover["Ready for Live Cutover"]
```

| Gate # | Verification Gate | Success Threshold |
| :---: | :--- | :--- |
| **1** | **Entity Count Parity** | 100% match across issues, states, cycles, modules, comments, and attachments. |
| **2** | **Object Link Auditor** | Zero orphaned links, cross-tenant leaks, or invalid hierarchy cycles. |
| **3** | **Markdown Fidelity** | 100% of descriptions render valid Markdown; zero unparsed HTML tags. |
| **4** | **Principal & ACL Parity** | All users, groups, and permissions map accurately to 👍kanban roles. |
| **5** | **MCP Surface Health** | All 24 MCP tools return clean schemas and pass handshake benchmarks. |
| **6** | **Performance Latency** | Board view initial load under 100ms; REST API p95 latency under 50ms. |

### Phase 6: DNS Cutover and Traffic Switch
- Update internal DNS records or reverse proxy routing (e.g. Caddy / Nginx) to point domain `kanban.example.com` to the 👍kanban production ingress (`edge_net`).
- Restart agent background workers with updated MCP endpoint URLs.

### Phase 7: Post-Cutover Monitoring and Rollback Window
- Maintain legacy tracker instance in read-only state for a 7-day observation window.
- Monitor real-time WebSocket connection stability and activity logs.

---

## Plane Migration Import Studio (`/admin/imports`)

To streamline cutover from Plane workspaces to 👍kanban without custom extraction scripts, 👍kanban includes a native **Plane Migration Import Studio** accessible at `/admin/imports` (and `/settings/mcp` -> Plane Migration Studio tab).

```mermaid
flowchart TD
    subgraph PlaneImportPipeline["Plane Migration Studio Pipeline"]
        Upload["Step 1: Upload Plane Export Bundle<br/>(File upload or paste raw JSON)"] --> Parse["JSON Schema Validation<br/>Verify projects, states, issues, cycles, modules, comments, members"]
        Parse --> Metrics["Step 2: Entity Detection & Metrics Cards<br/>Live counts across all 7 entity types"]
        Metrics --> DryRun["Step 3: Stage 1 Dry-Run Simulation<br/>Idempotency checks, state mapping preview, conflict detection"]
        DryRun --> Live["Step 4: Execute Live Migration<br/>Atomic PostgreSQL transaction (kanban_migrator)"]
        Live --> Verify["Step 5: Post-Import Integrity Audit<br/>Run Invalid Object Link Auditor on imported graph"]
    end
```

![Plane Migration Import Studio Step 1](images/49-admin-plane-import-studio.png)

![Plane Migration Studio Dry-Run Simulation](images/71-plane-migration-dry-run.png)

### Key Plane Migration Capabilities:
1. **Direct JSON Ingestion:** Accepts standard Plane export bundles via direct drag-and-drop file upload or pasting raw JSON.
2. **Real-Time Entity Metric Cards:** Displays instant counts for detected Projects, States, Issues, Cycles, Modules, Issue Comments, and Members.
3. **Stage 1 Dry-Run Simulation:** Simulates the complete import without writing to the database. Displays state mapping translations, identifies potential duplicate keys, and computes idempotency diffs.
4. **Atomic Transactional Import:** Live migrations execute within an atomic transaction. If any entity fails validation or violates an object graph invariant, the entire migration rolls back cleanly, leaving existing data untouched.
5. **Universal Link Synthesis:** Automatically establishes typed `PARENT_OF`, `BLOCKS`, and `ATTACHED_TO` object links corresponding to source Plane relationships.

---

## Emergency Rollback Procedure

If a critical business blocker occurs during the cutover window:
1. **Revert DNS:** Immediately restore DNS routing to the legacy tracker cluster.
2. **Delta Capture:** Run `uv run kanban-ctl cutover verify` / inspect `activity_records` since cutover to extract any tickets updated in 👍kanban during the live window.
3. **Reconcile:** Re-apply the delta diff into the source tracker to ensure zero data loss.

![Workspace Home After Successful Cutover](images/05-workspace-home.png)
