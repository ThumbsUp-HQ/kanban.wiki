# [Guide] Legacy Tracker Migration and Cutover Runbook

## Overview

Organizations seeking to escape SaaS paywalls, Jira seat taxes, and single-vendor agent lock-in require a safe, deterministic migration path. Legacy project management tools often store data in proprietary formats, making manual migration prone to data loss, dropped comments, and broken ticket linkages.

👍kanban provides a battle-tested **7-Phase Live Cutover Protocol** (`docs/CUTOVER.md`) designed for migrating from legacy issue trackers (such as Jira, Plane, GitHub Issues, Linear, or self-hosted boards) to 👍kanban with zero data loss and minimal operational disruption.

---

## The 7-Phase Live Cutover Protocol

```mermaid
flowchart TD
    P1["Phase 1: Pre-Cutover Readiness - Deploy target stack, configure Multi-Card Auth, verify migrations"]
    P2["Phase 2: Read-Only Freeze of Source Platform - Place legacy tracker in maintenance mode and capture snapshot"]
    P3["Phase 3: Extraction & Markdown Normalization - Ingest export, run surrogate guard and paste-jacking pruner"]
    P4["Phase 4: Universal Object Graph Hydration & Linking - Populate UOG spine, register aliases, establish links"]
    P5["Phase 5: Six Non-Bypassable Verification Gates - Entity parity, Link Auditor, Markdown, ACLs, MCP, SLAs"]
    P6["Phase 6: DNS Cutover & Traffic Switch - Point domain to 👍kanban Caddy ingress"]
    P7["Phase 7: Post-Cutover Monitoring & Rollback Window - 7-day read-only fallback window"]

    P1 --> P2
    P2 --> P3
    P3 --> P4
    P4 --> P5
    P5 -->|Certified PASSED| P6
    P6 --> P7
```

![Migration Import Studio - Desktop Light](images/slice4-imports-1440x900-light.png)

### Phase 1: Pre-Cutover Readiness and Schema Alignment
- Deploy target 👍kanban production stack using `thumbs-up-kanban:latest` or 5-network Compose.
- Configure Multi-Card Authentication cards to match source identity providers (OIDC, SAML, LDAP, Passkeys).
- Run migration pre-flight checks: `uv run kanban-ctl db check-migrations` and verify source export snapshot checksums (`sha256sum -c manifest.sha256`).

### Phase 2: Read-Only Freeze of Source Platform
- Place the legacy tracker instance into read-only maintenance mode.
- Notify engineering teams and pause active CI/CD webhooks.
- Capture baseline snapshot of source database and uploaded attachments.

### Phase 3: Extraction and Markdown Normalization
- Extract work items, cycles, modules, pages, stickies, and attachments via source tracker export APIs or database dumps.
- Pass all textual descriptions and comments through the 👍kanban **Canonical Markdown Pipeline**:
  - Rejects Unicode lone surrogates (`0xD800 <= ord(c) <= 0xDFFF` -> `INVALID_UTF8_SURROGATE`) before byte encoding.
  - Strips hidden DOM paste-jacking sequences and malicious script injection vectors.
  - Converts proprietary AST trees (Atlassian Document Format ADF, HTML, Markdown) into standardized UTF-8 CommonMark.

### Phase 4: Universal Object Graph Hydration
- Ingest normalized objects into the PostgreSQL Universal Object Graph under `kanban_migrator` authority.
- Translate legacy issue references (`PROJ-123`, `JIRA-101`, `GH-88`, `ENG-42`) into canonical 👍kanban identifiers while registering permanent `issue_key_aliases` records.
- Establish typed `object_links` for all parent-child relationships, sub-issues, and blockers.

### Phase 5: The Six Non-Bypassable Verification Gates
Before DNS can be redirected, the migration must pass all 6 automated verification gates:

```mermaid
flowchart LR
    Gate1["Gate 1 - Entity Parity"] --> Gate2["Gate 2 - Link Auditor"]
    Gate2 --> Gate3["Gate 3 - Markdown Fidelity"]
    Gate3 --> Gate4["Gate 4 - ACL Parity"]
    Gate4 --> Gate5["Gate 5 - MCP Health"]
    Gate5 --> Gate6["Gate 6 - SLA Latency"]
    Gate6 --> Cutover["Ready for Live Cutover"]
```

| Gate # | Verification Gate | Success Threshold | Exact Audit Check |
| :---: | :--- | :--- | :--- |
| **1** | **Entity Count Parity** | 100% match across issues, states, cycles, modules, comments, and attachments | Verify `extractEntityCounts` matches source metrics exactly |
| **2** | **Object Link Auditor** | Zero orphaned links, cross-tenant leaks, or invalid hierarchy cycles | `POST /api/v1/admin/object-links:audit` returns 0 invalid links |
| **3** | **Markdown Fidelity** | 100% of descriptions render valid Markdown; zero unparsed HTML tags | CommonMark AST validator with lone-surrogate rejection |
| **4** | **Principal & ACL Parity** | All users, groups, and permissions map accurately to 👍kanban roles | Verified user mapping JSON matches active principals |
| **5** | **MCP Surface Health** | All 24 MCP tools return clean schemas and pass handshake benchmarks | `/mcp/agent`, `/mcp/docs`, `/mcp/admin` initialize with 200 OK |
| **6** | **Performance Latency** | Board view initial load under 100ms; REST API p95 latency under 50ms | Realtime WebSocket `/ws` probe RTT < 50ms |

### Phase 6: DNS Cutover and Traffic Switch
- Update internal DNS records or reverse proxy routing (Caddy or Nginx) to point domain `kanban.example.com` to the 👍kanban production ingress (`edge_net`).
- Restart agent background workers with updated MCP endpoint URLs (`/mcp/agent`).

### Phase 7: Post-Cutover Monitoring and Rollback Window
- Maintain legacy tracker instance in read-only state for a 7-day observation window.
- Monitor real-time WebSocket connection stability, activity logs, and link health in Admin Diagnostics.

---

## Migration Import Studio (`/admin/imports`)

To streamline cutover from legacy issue trackers to 👍kanban without authoring bespoke extraction scripts, 👍kanban provides a native **Migration Import Studio** accessible at `/admin/imports` (and through the Administration navigation under Data Management).

```mermaid
flowchart TD
    subgraph ImportPipeline["Migration Import Studio Pipeline"]
        Upload["Step 1: Select Source & Input Bundle (Plane, Jira, GitHub Issues, Linear, or Portable)"] --> Parse["JSON Schema Validation - Verify projects, states, issues, cycles, modules, comments, members"]
        Parse --> Metrics["Step 2: Entity Detection & Metrics Cards - Live counts across all 7 entity types"]
        Metrics --> DryRun["Step 3: Stage 1 Dry-Run Simulation (dry_run=true) - Idempotency checks, state mapping preview, conflict detection"]
        DryRun --> Live["Step 4: Execute Live Migration (dry_run=false) - Atomic PostgreSQL transaction (kanban_migrator)"]
        Live --> Verify["Step 5: Post-Import Integrity Audit - Run Invalid Object Link Auditor on imported graph"]
    end
```

![Migration Import Studio Multi-Source Tabs](images/slice4-imports-multi-source-tabs.png)

### Studio Controls and Backend Contracts

The Migration Import Studio exposes dedicated endpoints for each platform: `POST /api/v1/admin/imports/plane`, `POST /api/v1/admin/imports/jira`, `POST /api/v1/admin/imports/github`, and `POST /api/v1/admin/imports/linear`:

1. **Source Platform Tabs:**
   Selects the target parser and schema mapping logic for the submitted export payload (`Plane`, `Jira`, `GitHub Issues`, or `Linear`). Selecting a source automatically configures the appropriate entity mapping pipeline and CommonMark converters.

2. **Target Workspace and Project (`workspace_slug`, `project_key`):**
   Specifies the destination tenant and project key for all imported entities. If omitted, the importer creates or binds to the default workspace and project declared inside the bundle. Imported issues receive canonical sequence numbers under the target project key (e.g. `KAN-1`, `KAN-2`).

3. **Dry-Run Simulation Toggle (`dry_run`):**
   When enabled (`dry_run=true`), the importer executes a non-destructive simulation against a database savepoint. It calculates entity diff counts, validates referential links, checks user mappings, and generates an `ImportDiffReport` without committing rows to PostgreSQL. When disabled (`dry_run=false`), the import runs inside an atomic database transaction that commits only upon full validation success.

4. **Custom User Mapping JSON (`user_map`):**
   A JSON dictionary mapping source usernames, legacy IDs, or email addresses to canonical 👍kanban user accounts (e.g. `{"legacy_user": "adamoutler@gmail.com", "usr_123": "engineer@example.com"}`). Unmapped users fall back to the system administrator or are created as external inactive principals depending on organizational configuration.

5. **Legacy Key Alias Preservation (`IssueKeyAlias`):**
   Whenever legacy issues are imported from Jira, GitHub, or Linear, their historical keys (e.g. `JIRA-101`, `GH-88`, `ENG-42`) are automatically recorded in the `issue_key_aliases` catalog. For API clients querying `GET /api/v1/issues/{issue_key}`, the server returns `200 OK` JSON with the header `X-Kanban-Canonical-Key: {canonical_key}`. For browser navigation where `Accept` includes `text/html` (and not `application/json`), the server returns `HTTP 308 Permanent Redirect` with `Location: /projects/{project_key}/issues/{canonical_key}`.

![Migration Import Studio - Desktop Dark](images/slice4-imports-1440x900-dark.png)

![Migration Studio Dry-Run Simulation](images/71-plane-migration-dry-run.png)

---

## Step-by-Step Operator Guide: Executing a Production Migration

Follow this operational procedure to perform a clean cutover using the visual studio:

1. **Navigate to the Studio:** Log in as a user with `SERVER_ADMIN` credentials, satisfy the AAL2 WebSudo prompt, and open `/admin/imports`.
2. **Select the Source:** Click on the tab matching your source platform (`Plane`, `Jira`, `GitHub Issues`, or `Linear`).
3. **Upload Export Payload:** Drag and drop your source export file or paste raw JSON into the input textarea. The studio instantly displays live metric cards showing detected Projects, States, Issues, Cycles, Modules, Comments, and Members.
4. **Supply User Mapping (Optional):** If user handles differ between the source tracker and 👍kanban, expand the User Mapping section and paste your JSON mapping dictionary.
5. **Run Stage 1 Dry-Run Simulation:** Click **Stage 1: Preview Dry-Run Diff**. The backend processes the bundle with `dry_run=true` and returns an itemized diff summary detailing entities to be created and any potential conflicts.
6. **Execute Live Migration:** Once the simulation is verified, click **Stage 2: Execute Live Import**. The backend executes the atomic transaction (`dry_run=false`). A progress indicator tracks hydration progress until completion.
7. **Verify Post-Import Health:** Switch to `/admin/link-auditor` and click **Run Integrity Scan** to verify zero broken object links. For deep CLI cutover verification against the source export snapshot, execute `kanban-ctl cutover verify --bundle-dir <path_to_export_dir> --workspace <slug> --project <key>`. Request a migrated issue using its legacy key in your browser to confirm HTTP 308 redirection to the new canonical URL.

---

## Emergency Rollback Procedure

If an unrecoverable business blocker arises during the live cutover window:
1. **Revert Ingress DNS:** Immediately restore DNS routing to the legacy tracker cluster.
2. **Delta Capture:** Query the PostgreSQL immutable activity ledger (`activity_records`) to extract all work items, comments, and state changes committed during the cutover window.
3. **Reconcile State:** Re-apply the captured delta entries back into the source tracker to ensure absolute data continuity with zero dropped updates.
