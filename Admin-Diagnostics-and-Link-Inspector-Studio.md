# [Guide] Admin Diagnostics and Link Inspector Studio Guide and Architecture Walkthrough

Authoritative operational runbook and engineering architecture guide for the Unified Admin Diagnostics Studio, Link Inspector Studio, real-time subsystem telemetry, and Universal Object Graph defect remediation.

---

## 1. Executive Summary and Architecture Overview

The Unified Admin Diagnostics Studio (mounted at `/admin/diagnostics` and `/admin/link-auditor`) provides enterprise platform administrators with continuous visibility into system health, database migration integrity, Row-Level Security (RLS) enforcement, event relay queues, background worker execution, and object link topology across 👍kanban.

Designed under Security Priority #0 and Agent-First Priority #1, the Diagnostics Studio serves two distinct operational functions:
1. **Real-Time Subsystem Health Probing** (`/admin/diagnostics`): Collects synchronous and asynchronous telemetry across 7 core subsystems: PostgreSQL RLS connectivity, transactional outbox message lag, background job worker pools, Wasmtime sandboxed execution runners, AI provider runtime availability, remote mTLS runner nodes, and request rate limiters.
2. **Universal Object Graph Link Inspector & Purger** (`/admin/link-auditor`): Discovers, classifies, inspects, and remediates referential integrity anomalies across 7 invalidity classes without locking production tables or requiring system downtime.

```mermaid
graph TD
    UI["Admin Diagnostics Studio UI (/admin/diagnostics, /admin/link-auditor)"] --> AAL2["AAL2 Session Gate (require_admin_aal2)"]
    AAL2 --> Router["FastAPI Diagnostics & Link Auditor Router (/api/v1/admin/*)"]
    Router --> DBProbe["PostgreSQL Health & Migration Check (82 Migrations, 100 Tables)"]
    Router --> RLSProbe["PostgreSQL FORCE RLS Policy Audit"]
    Router --> RelayProbe["Outbox Relay Broker Telemetry (database/outbox)"]
    Router --> WSProbe["WebSocket Realtime Hub Ping/Pong Frame Telemetry"]
    Router --> WasmProbe["Wasmtime & nsjail Sandbox Worker Telemetry"]
    Router --> Auditor["Link Auditor Engine (7 Defect Classes)"]
    Auditor --> Inspector["Forensic Link Inspection Drawer"]
    Auditor --> Purge["Two-Stage Destructive Confirmation & Blast-Radius Engine"]
```

![Admin Diagnostics Studio - Desktop Light](images/slice4-diagnostics-1440x900-light.png)

---

## 2. Multi-Tier Security, Authentication, and AAL2 Session Governance

Every endpoint mounted under `/api/v1/admin/diagnostics` and `/api/v1/admin/object-links:*` enforces Authenticator Assurance Level 2 (AAL2) multi-factor authentication. 

### Security Invariants
- **AAL2 Session Dependency:** Route declarations strictly mandate `Depends(require_admin_aal2)` and `Depends(require_server_admin)` at both the router mount and endpoint handler levels.
- **Fail-Closed Route Protection:** Automated test suites (`assert_admin_routes_protected`) scan the OpenAPI routing table at build time. Any administrative route lacking explicit AAL2 session validation fails CI/CD immediately.
- **Zero-Information Exposure:** Unauthenticated callers receive RFC 7807 problem responses without leaking database schema versions, internal hostnames, CIDR blocks, or subsystem topology.

---

## 3. Real-Time Telemetry and the 7 Core Subsystems

The Diagnostics Studio executes comprehensive health checks against core application subsystems, reporting structured telemetry to the administrative UI and monitoring agents:

### Subsystem Telemetry Breakdown

| Subsystem Component | Metric & Probe Target | Healthy Threshold | Degraded Condition | Remediation Action |
| :--- | :--- | :--- | :--- | :--- |
| **1. PostgreSQL Engine (`postgresql_rls`)** | Latency, connection pool saturation, 82 single-head migrations, `FORCE RLS` on 100 tables | Latency < 15ms, saturation < 75%, 82/82 migrations | Latency > 50ms, pool exhausted, missing migration | Tune `DB_POOL_SIZE`, check Alembic single head, apply missing migrations |
| **2. Transactional Outbox (`realtime_hub_outbox`)** | Queue backlog, dispatch latency, relay loop status, PostgreSQL LISTEN/NOTIFY | Lag < 5s, relay running | Backlog > 1000 events, relay stopped | Inspect `database/outbox/relay.py` worker process and restart daemon |
| **3. Job Worker Pool (`job_worker_pool`)** | Active background tasks, concurrency limits, dead-letter queue (DLQ) depth | DLQ depth = 0 | DLQ depth > 0, executor stalled | Inspect failed task payloads, verify resource limits, restart worker |
| **4. Wasmtime Sandbox (`wasm_script_sandbox`)** | Wasmtime compiler initialization, memory consumption, execution fuel budget | Memory < 32 MiB (33,554,432 bytes), fuel active | Wasmtime compilation failure, fuel exhausted | Inspect custom field scripts for infinite loops, allocate fuel |
| **5. AI Agent Runtime (`agent_runtime_providers`)** | Provider availability (Ollama, OpenAI, Gemini), response latency, monthly token budget | Primary provider healthy, budget < 90% | Provider timeout, token cap exceeded | Rotate fallback provider, adjust monthly token ceiling |
| **6. Remote Runner Fleet (`remote_runner_fleet`)** | Connected build nodes over port 8444, mTLS heartbeat status, active task leases | >= 1 runner online, heartbeat < 30s | All runners offline, expired CSR tokens | Mint fresh enrollment token, verify network port :8444 ingress |
| **7. API Rate Limiter (`rate_limiter`)** | In-memory token bucket capacity, blocked requests, IP throttle health | System error rate = 0% | Memory leak in bucket map, false-positive blocks | Clear expired IP throttle buckets, adjust tier limits |

![Admin Diagnostics Realtime Probe Active](images/slice4-diagnostics-realtime-probe-active.png)

### Real-Time Diagnostics Probes

The studio provides two active latency probes for testing live message paths:

1. **PostgreSQL Pub/Sub Probe (`POST /api/v1/admin/diagnostics/probes/realtime`):**
   Issues a synthetic transactional outbox message and measures the exact roundtrip latency for PostgreSQL `LISTEN` and `NOTIFY` notification delivery. Healthy roundtrips execute in under 1.0 ms.

2. **WebSocket Realtime Probe (`/ws` ping frame):**
   Initiates a live WebSocket connection from the browser client to the server's `/ws` endpoint, transmits a binary ping frame, and captures the roundtrip pong latency. Live connections establish in ~13 ms with roundtrip latency < 1 ms.

![Admin Diagnostics Studio - Desktop Dark](images/slice4-diagnostics-1440x900-dark.png)
![Admin Diagnostics - Tablet Portrait](images/slice4-diagnostics-768x1024-tablet-portrait.png)
![Admin Diagnostics - Mobile Portrait](images/slice4-diagnostics-390x844-mobile-portrait.png)

---

## 4. Universal Object Graph Link Auditor Studio (`/admin/link-auditor`)

👍kanban models all work items, digital stickies, technical documents, sprint cycles, and modules as registered entities connected via typed `object_links`. The Link Auditor continuously detects and repairs referential anomalies.

![Link Auditor Studio - Desktop Light](images/slice4-link-auditor-1440x900-light.png)

### The 7 Invalidity Classes

The Link Auditor (`POST /api/v1/admin/object-links:audit`) evaluates every link against 7 formal invalidity classes:

```mermaid
flowchart TD
    Scan["Integrity Audit Scan (POST /api/v1/admin/object-links:audit)"] --> C1["1. DANGLING_SOURCE<br/>Source object UUID missing from PostgreSQL"]
    Scan --> C2["2. DANGLING_TARGET<br/>Target object UUID missing from PostgreSQL"]
    Scan --> C3["3. SOFT_DELETED_ENDPOINT<br/>Endpoint object soft-deleted past retention window"]
    Scan --> C4["4. ARCHIVED_POLICY_VIOLATION<br/>Link between active and archived entities violating policy"]
    Scan --> C5["5. TYPE_MATRIX_VIOLATION<br/>Link kind forbidden between endpoint object types"]
    Scan --> C6["6. CROSS_WORKSPACE_LEAK<br/>Cross-workspace link violating multi-tenant boundary"]
    Scan --> C7["7. PERMISSION_SEVERED<br/>Principal lacks access across endpoint boundary"]
```

1. **`DANGLING_SOURCE`:** The link record specifies a `source_id` entity that no longer exists in the universal objects spine.
2. **`DANGLING_TARGET`:** The link record specifies a `target_id` entity that has been hard-deleted or does not exist in the database.
3. **`SOFT_DELETED_ENDPOINT`:** One or both endpoints of the link reference an object soft-deleted beyond the workspace retention threshold.
4. **`ARCHIVED_POLICY_VIOLATION`:** The link connects an active entity to an archived entity in violation of project archiving policy.
5. **`TYPE_MATRIX_VIOLATION`:** The relation violates the registered link type matrix allowlist (valid kinds: `BLOCKS`, `BLOCKED_BY`, `RELATES_TO`, `PARENT_OF`, `CHILD_OF`, `DUPLICATES`, `DUPLICATED_BY`, `PROMOTED_TO`, `PROMOTED_FROM`, `MENTIONS`, `REFERENCED_IN`, `ATTACHED_TO`, `DERIVED_FROM`).
6. **`CROSS_WORKSPACE_LEAK`:** The link connects two entities across distinct workspace tenant boundaries without an active federation agreement, violating multi-tenant isolation.
7. **`PERMISSION_SEVERED`:** The link endpoints span access boundaries where caller or entity permissions have been revoked or severed.

![Link Auditor Integrity Scan Active](images/slice4-link-auditor-integrity-scan-active.png)

### Two-Stage Audited Purge & Mandatory Justification

To prevent accidental data loss during graph remediation, purging invalid links requires two-stage execution and audited justification:

1. **Mandatory Administrative Justification (`reason` >= 10 characters):**
   The administrator must supply a written rationale explaining the purge operation (`LinkPurgeRequest.reason`, 10 to 500 characters). Rationale strings shorter than 10 characters are strictly rejected with HTTP 422 before any deletion occurs.

2. **Immutable Audit Ledger Recording:**
   When the purge executes (`POST /api/v1/admin/object-links:purge`), the deleted links are removed in a single atomic transaction. The server records an immutable `INVALID_OBJECT_LINK_PURGED` event in the hash-chained `activity_records` ledger, returning the total `purged_count` and list of `activity_ids`.

```json
{
  "audit_ids": [
    "01935b62-1000-7000-8000-000000000001",
    "01935b62-1000-7000-8000-000000000002"
  ],
  "reason": "Purging orphaned test links following Slice-4 cutover verification"
}
```

```json
{
  "purged_count": 2,
  "activity_ids": [
    "01935b62-2000-7000-8000-000000000001",
    "01935b62-2000-7000-8000-000000000002"
  ]
}
```

![Link Auditor Studio - Desktop Dark](images/slice4-link-auditor-1440x900-dark.png)
![Link Auditor - Tablet Landscape](images/slice4-link-auditor-1024x768-tablet-landscape.png)
![Link Auditor - Tablet Portrait](images/slice4-link-auditor-768x1024-tablet-portrait.png)

---

## 5. Operational Runbooks: Inspections and Remediation

### Runbook 1: Performing Routine Diagnostics and Realtime Health Probing

1. In the web interface, navigate to `/admin/diagnostics` using an account with `SERVER_ADMIN` privileges.
2. Complete the WebSudo AAL2 step-up challenge if prompted.
3. Inspect the Subsystem Health Grid. Verify that all 7 subsystems display **Operational** (`green`).
4. Click **Run WS Ping** and **Test PG LISTEN/NOTIFY Broker**. The system issues active WebSocket and PostgreSQL outbox probes. Verify that database query latency is < 15ms and WebSocket RTT is < 50ms.
5. Inspect the **Runtime and Container** card to verify non-root UID execution, cgroup memory limits, and container runtime details.

![Admin Diagnostics - Tablet Landscape](images/slice4-diagnostics-1024x768-tablet-landscape.png)

### Runbook 2: Scanning and Purging Invalid Object Links

1. Switch to the **Link Inspector** tab or navigate directly to `/admin/link-auditor`.
2. Click **Run Integrity Scan** (`POST /api/v1/admin/object-links:audit`).
3. Review the defect summary cards grouped by the 7 `InvalidLinkReason` defect classes.
4. If defects are identified, click on any row to open the **Forensic Inspection Drawer** and review the link metadata, source/target snapshots, and timestamps.
5. Select the flagged links to remediate and click **Purge Selected Links** to open the remediation dialog.
6. Enter an administrative justification of at least 10 characters in the textarea describing why these links are being purged.
7. Click **Confirm Purge (N)**. The backend executes the audited deletion (`POST /api/v1/admin/object-links:purge`) and writes the audit ledger entry.
8. Re-run the scan to confirm zero defects remain.

![Link Auditor - Mobile Portrait](images/slice4-link-auditor-390x844-mobile-portrait.png)
