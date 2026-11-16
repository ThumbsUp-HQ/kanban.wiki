# Legacy Tracker Migration and Cutover Runbook

## Overview

Organizations seeking to escape SaaS paywalls, Jira seat taxes, and single-vendor agent lock-in require a safe, deterministic migration path. Legacy project management tools often store data in proprietary formats, making manual migration prone to data loss, dropped comments, and broken ticket linkages.

👍kanban provides a battle-tested **7-Phase Live Cutover Protocol** (`docs/CUTOVER.md`) designed for migrating from legacy issue trackers (such as Jira, Vibe Kanban, or self-hosted boards) to 👍kanban with zero data loss and minimal operational disruption.

---

## The 7-Phase Live Cutover Protocol

```
+---------------------------------------------------------------+
|         Phase 1: Pre-Cutover Readiness & Schema Alignment      |
+---------------------------------------------------------------+
                                |
                                v
+---------------------------------------------------------------+
|          Phase 2: Read-Only Freeze of Source Platform         |
+---------------------------------------------------------------+
                                |
                                v
+---------------------------------------------------------------+
|      Phase 3: High-Fidelity Extraction & Markdown Normalization|
+---------------------------------------------------------------+
                                |
                                v
+---------------------------------------------------------------+
|       Phase 4: Universal Object Graph Hydration & Linking     |
+---------------------------------------------------------------+
                                |
                                v
+---------------------------------------------------------------+
|      Phase 5: Six Non-Bypassable Verification Criteria Gates   |
+---------------------------------------------------------------+
                                |
                                v (Certified PASSED)
+---------------------------------------------------------------+
|             Phase 6: DNS Cutover & Traffic Switch             |
+---------------------------------------------------------------+
                                |
                                v
+---------------------------------------------------------------+
|      Phase 7: Post-Cutover Monitoring & Rollback Window       |
+---------------------------------------------------------------+
```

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

| Gate # | Verification Gate | Success Threshold |
| :---: | :--- | :--- |
| **1** | **Entity Count Parity** | 100% match across issues, states, cycles, modules, comments, and attachments. |
| **2** | **Object Link Auditor** | Zero orphaned links, cross-tenant leaks, or invalid hierarchy cycles. |
| **3** | **Markdown Fidelity** | 100% of descriptions render valid Markdown; zero unparsed HTML tags. |
| **4** | **Principal & ACL Parity** | All users, groups, and permissions map accurately to 👍kanban roles. |
| **5** | **MCP Surface Health** | All 27 MCP tools return clean schemas and pass handshake benchmarks. |
| **6** | **Performance Latency** | Board view initial load under 100ms; REST API p95 latency under 50ms. |

### Phase 6: DNS Cutover and Traffic Switch
- Update internal DNS records or reverse proxy routing (e.g. Caddy / Nginx) to point domain `kanban.example.com` to the 👍kanban production ingress (`edge_net`).
- Restart agent background workers with updated MCP endpoint URLs.

### Phase 7: Post-Cutover Monitoring and Rollback Window
- Maintain legacy tracker instance in read-only state for a 7-day observation window.
- Monitor real-time WebSocket connection stability and activity logs.

---

## Emergency Rollback Procedure

If a critical business blocker occurs during the cutover window:
1. **Revert DNS:** Immediately restore DNS routing to the legacy tracker cluster.
2. **Delta Capture:** Run `uv run kanban-ctl cutover verify` / inspect `activity_records` since cutover to extract any tickets updated in 👍kanban during the live window.
3. **Reconcile:** Re-apply the delta diff into the source tracker to ensure zero data loss.
