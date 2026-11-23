# [Guide] Admin Diagnostics and Link Inspector Studio Guide and Architecture Walkthrough

Authoritative operational runbook and engineering architecture guide for the Unified Admin Diagnostics Studio, Link Inspector Studio, real-time subsystem telemetry, and Universal Object Graph defect remediation.

---

## 1. Executive Summary and Architecture Overview

The Unified Admin Diagnostics Studio (mounted at `/admin/diagnostics` and `/admin/link-auditor`) provides enterprise platform administrators with continuous visibility into system health, database migration integrity, Row-Level Security (RLS) enforcement, event relay queues, background worker execution, and object link topology across 👍kanban.

Designed under Security Priority #0 and Agent-First Priority #1, the Diagnostics Studio serves two distinct operational functions:
1. **Real-Time Subsystem Health Probing (`/admin/diagnostics`):** Collects synchronous and asynchronous telemetry across PostgreSQL connectivity, connection pool saturation, 76 single-head database migrations, PostgreSQL `FORCE RLS` policy status, transactional outbox message lag, WebSocket hub subscriptions, background job executor states, and Wasmtime/nsjail sandboxed execution runners.
2. **Universal Object Graph Link Inspector & Purger (`/admin/link-auditor`):** Discovers, classifies, inspects, and remediates referential integrity anomalies across the Universal Object Graph without locking production tables or requiring downtime.

```mermaid
graph TD
    UI["Admin Diagnostics Studio UI (/admin/diagnostics, /admin/link-auditor)"] --> AAL2["AAL2 Session Gate (require_admin_aal2)"]
    AAL2 --> Router["FastAPI Diagnostics & Link Auditor Router (/api/v1/admin/*)"]
    Router --> DBProbe["PostgreSQL Health & Migration Check (76 Migrations, 92 Tables)"]
    Router --> RLSProbe["PostgreSQL FORCE RLS Policy Audit"]
    Router --> RelayProbe["Outbox Relay Broker Telemetry (database/outbox)"]
    Router --> WSProbe["WebSocket Realtime Hub Ping/Pong Frame Telemetry"]
    Router --> WasmProbe["Wasmtime & nsjail Sandbox Worker Telemetry"]
    Router --> Auditor["Link Auditor Engine (6 Defect Classes)"]
    Auditor --> Inspector["Forensic Link Inspection Drawer"]
    Auditor --> Purge["Two-Stage Destructive Confirmation & Blast-Radius Engine"]
```

---

## 2. Multi-Tier Security, Authentication, and AAL2 Session Governance

Every endpoint mounted under `/api/v1/admin/diagnostics` and `/api/v1/admin/link-auditor` enforces Authenticator Assurance Level 2 (AAL2) multi-factor authentication. 

### Security Invariants
- **AAL2 Session Dependency:** Route declarations strictly mandate `Depends(require_admin_aal2)` and `Depends(require_server_admin)` at both the router mount and endpoint handler levels.
- **Fail-Closed Route Protection:** Automated tests (`assert_admin_routes_protected`) scan the OpenAPI routing table at build time. Any administrative route lacking explicit AAL2 session validation fails CI/CD immediately.
- **Zero-Information Exposure:** Unauthenticated or unauthorized callers receive RFC 7807 problem responses without leaking database schema versions, internal hostnames, CIDR blocks, or subsystem topology.

```python
# Architecture contract in kanban/api/v1/admin/diagnostics.py
router = APIRouter(
    prefix="/admin/diagnostics",
    tags=["admin-diagnostics"],
    dependencies=[Depends(require_admin_aal2)],
)
```

---

## 3. Real-Time Telemetry and Subsystem Probes

The Diagnostics Studio executes comprehensive health checks against core application subsystems, reporting structured telemetry to the administrative UI and monitoring agents:

### Telemetry Subsystem Breakdown

| Subsystem Component | Metric & Probe Target | Healthy Threshold | Degraded Condition | Remediation Action |
| :--- | :--- | :--- | :--- | :--- |
| **PostgreSQL Engine** | Latency, connection pool saturation (`pool_size`, `checked_out`) | `< 15ms`, saturation `< 75%` | Latency `> 50ms`, pool exhausted | Scale connection pool (`DB_POOL_SIZE`), tune PostgreSQL `max_connections` |
| **Migration Consistency** | Current version vs single-head Alembic tree | `76 / 76` migrations applied | Head mismatch or split branches | Run `kanban-ctl db migrate` or verify Alembic head |
| **Row-Level Security** | `FORCE ROW LEVEL SECURITY` status on all tables | 100% (92 of 92 tables) | Any table lacking `FORCE RLS` | Run `kanban-ctl db audit-rls` and apply missing security policies |
| **Transactional Outbox** | Queue backlog, dispatch latency, relay loop status | Lag `< 5s`, relay `running` | Backlog `> 1000` events, relay stopped | Inspect `database/outbox/relay.py` worker process and restart daemon |
| **Realtime WebSocket Hub** | Active client connections, ping/pong frame roundtrip | Ping latency `< 50ms` | Stalled connections, high dropped frames | Inspect Caddy/reverse-proxy timeouts and client network conditions |
| **Async Job Executor** | Active tasks, dead letter queue (DLQ) depth | DLQ depth `= 0` | DLQ depth `> 0`, executor stalled | Inspect dead-letter payloads, clear retry budgets, check worker logs |
| **Sandboxed Runners** | Wasmtime AST compiler and nsjail container isolation | Wasmtime initialized, nsjail active | nsjail unavailable (fallback to standalone) | Check kernel namespace support (`CONFIG_USER_NS`) and cgroup limits |

---

## 4. Universal Object Graph Link Auditor and Inspector Studio

👍kanban models all work items, digital stickies, technical documents, sprint cycles, and modules as registered entities connected via typed `object_links`. The Link Auditor continuously detects and repairs referential anomalies.

### The Six Defect Classes

```mermaid
classDiagram
    class ObjectLinkDefect {
        <<enumeration>>
        ORPHAN_SOURCE
        ORPHAN_TARGET
        CROSS_WORKSPACE
        INVALID_KIND
        INVERTED_DEPENDENCY
        DANGLING_PARENT
    }
```

1. **`ORPHAN_SOURCE`:** The link record specifies a `source_id` entity that has been hard-deleted or does not exist in PostgreSQL.
2. **`ORPHAN_TARGET`:** The link record specifies a `target_id` entity that no longer exists in PostgreSQL.
3. **`CROSS_WORKSPACE`:** The link connects two entities across distinct workspace tenant boundaries without an active federation agreement, violating multi-tenant isolation.
4. **`INVALID_KIND`:** The link record specifies an unregistered or deprecated relation kind (valid kinds: `BLOCKS`, `BLOCKED_BY`, `RELATES_TO`, `DUPLICATE_OF`, `PARENT_OF`, `CHILD_OF`).
5. **`INVERTED_DEPENDENCY`:** An illegal cyclic or inverted dependency violates topological sort order (e.g. Issue A blocks Issue B while Issue B blocks Issue A).
6. **`DANGLING_PARENT`:** A hierarchical child item references a parent container that has been archived, shredded, or purged.

### Forensic Link Inspection Drawer

The Link Auditor interface renders defective links in an interactive inspection drawer. Administrators can review:
- Source and target entity types (`issue`, `sticky`, `doc`, `cycle`, `module`).
- Link kind and timestamp of creation.
- Root cause forensic classification.
- Impacted workspace and project keys.

### Two-Stage Destructive Confirmation and Blast-Radius Engine

To prevent accidental data loss during remediation, link purging requires explicit two-stage confirmation:
1. **Stage 1 (Blast-Radius Calculation):** The administrator requests a purge dry run (`POST /api/v1/admin/link-auditor/purge?dry_run=true`). The server computes the exact list of link IDs scheduled for removal and records a cryptographic summary in session state.
2. **Stage 2 (Cryptographic Confirmation):** The administrator confirms the operation by providing the exact confirmation token generated in Stage 1. The server deletes the invalid links inside a single transactional block and writes an immutable entry to the SHA-256 hash-chained `audit_events` ledger.

```json
{
  "operation": "PURGE_INVALID_OBJECT_LINKS",
  "purged_count": 14,
  "defect_breakdown": {
    "ORPHAN_TARGET": 9,
    "CROSS_WORKSPACE": 3,
    "INVALID_KIND": 2
  },
  "dry_run": false,
  "confirmed_by_principal": "usr_admin_01",
  "audit_event_id": "aud_018f92b7c4d173e2"
}
```

---

## 5. Operational Runbook: Inspections and Disaster Recovery

### Routine Diagnostic Inspection

1. Navigate to `/admin/diagnostics` in the web application using an account with `SERVER_ADMIN` credentials.
2. Verify that all status indicators in the Subsystem Overview grid display **Operational** (`green`).
3. Click **Run Health Probe** to execute active roundtrip latency measurements against the database, outbox relay, and WebSocket hub.
4. Review the **Migration State** card to confirm 76/76 migrations are applied with single-head consistency.
5. If any subsystem reports **Degraded** or **Down**, click **Inspect Subsystem** to view raw exception logs and performance percentiles.

### Link Graph Remediation Procedure

1. Switch to the **Link Inspector** tab or navigate directly to `/admin/link-auditor`.
2. Click **Start Comprehensive Scan** (`GET /api/v1/admin/link-auditor/scan`).
3. Review the defect summary cards grouped by defect class (`ORPHAN_SOURCE`, `ORPHAN_TARGET`, `CROSS_WORKSPACE`, etc.).
4. Click on any row to open the **Forensic Inspection Drawer** and review the link metadata.
5. Click **Purge Invalid Links** to open the remediation modal.
6. Review the calculated blast radius. Type the confirmation phrase `PURGE INVALID LINKS` and confirm.
7. Verify that the operation completes successfully and inspect the updated link audit counter (expected: 0 defects).

### Command-Line Diagnostics (Headless & Air-Gapped Environments)

For headless container environments or automated CI/CD maintenance jobs, platform administrators can invoke equivalent diagnostics via `kanban-ctl`:

```bash
# Verify database connection and single-head migration consistency
kanban-ctl db check-migrations

# Audit all 92 tables for Row-Level Security enforcement
kanban-ctl db audit-rls

# Scan universal object graph for orphaned or corrupt links
kanban-ctl db audit-links --verbose

# Perform dry-run link purge
kanban-ctl db purge-invalid-links --dry-run

# Execute audited link purge and write to audit chain
kanban-ctl db purge-invalid-links --confirm
```

---

## 6. Visual Reference and Studio Screenshots

The Admin Diagnostics Studio provides a clean, breathable interface matching the 👍kanban design system tokens:

![Admin Link Auditor Overview](images/46-admin-link-auditor.png)

![Link Auditor Forensic Inspection Drawer](images/47-admin-link-auditor-inspect-drawer.png)

![Link Auditor Purge Blast-Radius Modal](images/48-admin-link-auditor-purge-modal.png)

![Admin Browser QA and Diagnostics View](images/68-admin-browser-qa.png)
