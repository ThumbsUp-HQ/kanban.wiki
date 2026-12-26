# System Health Checks, Troubleshooting, and Database Integrity

Check PostgreSQL query latency, reverse-proxy WebSockets, background workers, and AI provider connectivity from one `/admin/diagnostics` screen, and scan or clean broken object links online with zero downtime. Built-in live probes pinpoint whether a slowdown sits in your reverse proxy, database pool, or LLM provider before your team notices.

---

## Executive Summary and Architecture Overview

**Administration -> Diagnostics** (`/admin/diagnostics` and `/admin/link-auditor`) gives platform operators real-time visibility into system health without SSHing into containers or locking production tables:

1. **System Health & Live Probes (`/admin/diagnostics`):** Reports live health across 7 core operational subsystems (`postgresql_rls`, `realtime_hub_outbox`, `job_worker_pool`, `wasm_script_sandbox`, `agent_runtime_providers`, `remote_runner_fleet`, `rate_limiter`) plus formal security verification (`lemma_security`), alongside on-demand WebSocket `/ws` and PostgreSQL `LISTEN/NOTIFY` latency probes.
2. **Broken Link Scanner & Audited Purger (`/admin/link-auditor`):** Scans `object_links` across 7 formal invalidity classes, inspects source/target snapshots in a forensic drawer, and removes confirmed defects with a mandatory written audit reason.

![Unified Admin Diagnostics Studio Overview](images/26-system-settings.png)

```mermaid
graph TD
    UI["Admin Diagnostics UI (/admin/diagnostics and /admin/link-auditor)"] --> AAL2["AAL2 Step-Up Gate (require_admin_aal2)"]
    AAL2 --> Router["FastAPI Diagnostics Router (/api/v1/admin/*)"]
    Router --> DBProbe["PostgreSQL Health, Migrations, and FORCE RLS Check"]
    Router --> RelayProbe["Outbox Relay Telemetry (database/outbox)"]
    Router --> WSProbe["WebSocket /ws Ping/Pong Latency Probe"]
    Router --> WasmProbe["Wasmtime and nsjail Sandbox Check"]
    Router --> Auditor["Link Auditor Scan (7 Invalidity Classes)"]
    Auditor --> Inspector["Forensic Link Inspection Drawer"]
    Auditor --> Purge["Audited Link Purge (reason >= 10 chars)"]
```

### Security Invariants (`require_admin_aal2`)

Every route under `/api/v1/admin/diagnostics` and `/api/v1/admin/object-links:*` enforces both `Depends(require_admin_aal2)` and `Depends(require_server_admin)`. Build-time route audits (`assert_admin_routes_protected`) fail CI immediately if any admin endpoint lacks AAL2 protection, and unauthenticated requests receive RFC 7807 errors without leaking hostnames, schema versions, or CIDR blocks.

![Admin Diagnostics Studio in Desktop Light Mode](images/slice4-diagnostics-1440x900-light.png)

---

## Real-Time Telemetry and the 7 Core Subsystems

Open `/admin/diagnostics` to inspect the **System Summary** cards (`Realtime Transport`, `Docker & Runtime`, `Configuration`, `Object Graph Links`) and the **Subsystem Operational Health (7 Subsystems)** grid.

### Subsystem Telemetry Breakdown

| Subsystem Key | What It Checks | Healthy Condition | When Degraded / Unhealthy | Quick Remediation |
| :--- | :--- | :--- | :--- | :--- |
| **`postgresql_rls`** | PostgreSQL latency, pool health, single-head Alembic migrations, `FORCE RLS` | Latency < 15ms, single Alembic head current, `FORCE RLS` verified | Missing migration or `FORCE RLS` unverified | Run `kanban-ctl db check-migrations` and `alembic upgrade head` |
| **`realtime_hub_outbox`** | WebSocket/SSE hub state, `database/outbox/relay.py` worker, oldest pending age | Hub & relay running, `last_error` null, pending age < 15s | Relay stopped, dead-letter count > 0, or lag >= 15s | Check `outbox-relay` container logs and restart worker |
| **`job_worker_pool`** | Periodic scheduler for backups, auto-archive, and trash purge | Scheduler running (`_running = true`) | Scheduler stopped | Inspect API/worker container logs for unhandled job errors |
| **`wasm_script_sandbox`** | Wasmtime Tier A availability and Tier B `nsjail` status | `tier_a_wasm.available = true` (32 MiB memory cap, fuel metered) | Wasmtime unavailable | Verify container runtime integrity and custom field fuel limits |
| **`agent_runtime_providers`** | Configured AI providers (`openai`, `gemini`, `ollama`), enabled count, air-gap flag | Providers configured and reachable within budget | Provider timeouts or air-gap blocking cloud | Check `/admin/ai` token budget cap or Ollama URL |
| **`remote_runner_fleet`** | Connected mTLS runners over port `:8444` and heartbeat freshness | Runners online (heartbeats < 45s) | Runners offline or revoked | Mint fresh enrollment token in `/admin/agent-runners` and verify port `:8444` |
| **`rate_limiter`** | Sliding-window rate limiter backend (`memory` or `valkey`) | Limiter active (`valkey_configured` if multi-container) | Valkey unreachable in cluster mode | Verify `VALKEY_URL` / `valkey` healthcheck in `data_net` |

Diagnostics also surfaces an eighth verification card (`lemma_security`) summarizing cached QF_BV ROBDD formal security lemma proofs, delegation invariants, and RLS catalog equivalence checks.

### Active Latency Probes

![Admin Diagnostics Realtime WebSocket Ping Probe Active](images/slice4-diagnostics-realtime-probe-active.png)

1. **WebSocket Ping (`/ws`):** Click **Run WS Ping** in the header bar. The browser opens or reuses a live `/ws` connection, sends a binary ping frame, and reports roundtrip latency in milliseconds (`WS Live (19ms)`). If `/ws` fails behind Caddy or Nginx, verify `Upgrade`/`Connection` forwarding and `KB_TRUSTED_PROXIES` + `KB_PUBLIC_ORIGIN`.
2. **PostgreSQL `LISTEN/NOTIFY` Pub/Sub Probe (`POST /api/v1/admin/diagnostics/probes/realtime`):** Dispatches a synthetic transactional outbox event and measures database notification roundtrip time (typically `< 1.0 ms`).

---

## Container and Security Posture Checks

The **Docker & Runtime** and **Sanitized Configuration** tabs in `/admin/diagnostics` confirm your deployment posture at a glance:

- **Non-Root Execution:** Confirms the application process runs under non-root UID `65532` (`is_non_root: true`) rather than `root`.
- **Cgroup & Resource Limits:** Displays cgroup version (`v2`), memory limit/usage, CPU quota, and PIDs limit (`pids_current` / `pids_limit`).
- **Sanitized Config & CSP:** Verifies `KB_PUBLIC_ORIGIN`, `KB_EXTRA_PUBLIC_ORIGINS`, `KB_TRUSTED_PROXIES`, and strict `Content-Security-Policy` headers without ever echoing API secrets, database passwords, or `MASTER_KEK`.
- **Liveness Endpoint (`/api/v1/healthz`):** Zero-DB liveness probe returning `{"status": "ok"}` for Docker healthchecks and load balancers.

![Admin Diagnostics Studio Desktop Dark](images/slice4-diagnostics-1440x900-dark.png)
![Admin Diagnostics Studio Tablet Landscape](images/slice4-diagnostics-1024x768-tablet-landscape.png)
![Admin Diagnostics Studio Tablet Portrait](images/slice4-diagnostics-768x1024-tablet-portrait.png)
![Admin Diagnostics Studio Mobile Portrait](images/slice4-diagnostics-390x844-mobile-portrait.png)

---

## Universal Object Graph Link Auditor Studio (`/admin/link-auditor`)

👍kanban connects tickets, stickies, docs, cycles, and modules with typed `object_links`. Over time, hard-deleted external records, policy updates, or interrupted imports can leave orphaned links behind. The **Link Inspector & Purger** tab (`/admin/link-auditor`) finds and cleans those anomalies online without locking tables.

![Link Inspector Overview Showing 7 Invalidity Metrics](images/46-admin-link-auditor.png)
![Link Auditor Studio in Desktop Light Mode](images/slice4-link-auditor-1440x900-light.png)

### The 7 Invalidity Classes

Clicking **Run Integrity Scan** (`POST /api/v1/admin/object-links:audit`) classifies every broken or policy-invalid link into seven categories:

```mermaid
flowchart TD
    Scan["Integrity Audit Scan (POST /api/v1/admin/object-links:audit)"] --> C1["1. DANGLING_SOURCE - Source UUID missing from PostgreSQL"]
    Scan --> C2["2. DANGLING_TARGET - Target UUID missing from PostgreSQL"]
    Scan --> C3["3. SOFT_DELETED_ENDPOINT - Endpoint soft-deleted past retention"]
    Scan --> C4["4. ARCHIVED_POLICY_VIOLATION - Active-to-archived policy mismatch"]
    Scan --> C5["5. TYPE_MATRIX_VIOLATION - Forbidden link kind between object types"]
    Scan --> C6["6. CROSS_WORKSPACE_LEAK - Cross-tenant boundary violation"]
    Scan --> C7["7. PERMISSION_SEVERED - Access severed across endpoint boundary"]
```

1. **`DANGLING_SOURCE`:** Source object UUID no longer exists in the objects table.
2. **`DANGLING_TARGET`:** Target object UUID does not exist in PostgreSQL.
3. **`SOFT_DELETED_ENDPOINT`:** An endpoint was soft-deleted beyond the workspace retention window.
4. **`ARCHIVED_POLICY_VIOLATION`:** Link joins active and archived entities against project policy.
5. **`TYPE_MATRIX_VIOLATION`:** Link kind is outside the 16 allowed `LinkKind` types (`BLOCKS`, `BLOCKED_BY`, `RELATES_TO`, `DUPLICATES`, `PARENT_OF`, `ASSIGNED_TO`, `IN_CYCLE`, `IN_MODULE`, `PROMOTED_TO_DOC`, `VERIFIED_BY_DOC`, `DERIVED_FROM_STICKY`, `EMBEDS_OBJECT`, `GOVERNED_BY_VIEW`, `IMPLEMENTED_IN_PR`, `REFERENCED_BY_COMMIT`, `TRACKED_ON_BRANCH`).
6. **`CROSS_WORKSPACE_LEAK`:** Link crosses disjoint workspace tenant boundaries.
7. **`PERMISSION_SEVERED`:** Access permissions across the link endpoints were revoked.

![Link Auditor Integrity Scan Complete with Zero Defects](images/slice4-link-auditor-integrity-scan-active.png)

### Forensic Inspection and Audited Purge

Before removing any flagged link, click **Inspect** to review the frozen source object, target object, and link row snapshots in the slide-over drawer.

![Link Auditor Forensic Inspection Drawer](images/47-admin-link-auditor-inspect-drawer.png)

Deleting flagged links (`POST /api/v1/admin/object-links:purge`) requires a written **Mandatory Administrative Justification** (`reason` between `10` and `500` characters; shorter strings fail closed with HTTP 422). Every purge executes atomically, records an immutable `INVALID_OBJECT_LINK_PURGED` entry in `activity_records`, and returns `purged_count` and `activity_ids`.

![Confirm Audited Link Purge Modal Requiring 10+ Character Reason](images/48-admin-link-auditor-purge-modal.png)

```json
{
  "audit_ids": [
    "01935b62-1000-7000-8000-000000000001",
    "01935b62-1000-7000-8000-000000000002"
  ],
  "reason": "Purging orphaned test links following cutover verification"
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

![Link Auditor Dark and Responsive Views](images/slice4-link-auditor-1440x900-dark.png)
![Link Auditor Tablet Landscape](images/slice4-link-auditor-1024x768-tablet-landscape.png)
![Link Auditor Tablet Portrait](images/slice4-link-auditor-768x1024-tablet-portrait.png)
![Link Auditor Mobile Portrait](images/slice4-link-auditor-390x844-mobile-portrait.png)

---

## Operational Runbooks: Inspections and Remediation

### Runbook 1: Routine Health Checks and Latency Probing

1. Sign in as a `SERVER_ADMIN`, navigate to `/admin/diagnostics`, and complete the AAL2 Passkey/TOTP prompt if asked.
2. Confirm all 7 operational subsystems in **Subsystem Operational Health (7 Subsystems)** show `healthy` (`green`).
3. Click **Run WS Ping** and **Refresh Diagnostics** to verify WebSocket RTT is `< 50 ms` and PostgreSQL latency is `< 15 ms`.
4. Open the **Docker & Runtime** tab to confirm `Non-Root UID` execution and healthy cgroup memory headroom.

### Runbook 2: Scanning and Purging Broken Object Links

1. Open `/admin/link-auditor` (or click the **Link Inspector & Purger** tab inside `/admin/diagnostics`).
2. Click **Run Integrity Scan** (`POST /api/v1/admin/object-links:audit`).
3. Click **Inspect** on any flagged row to verify the source and target snapshots before removing it.
4. Select the confirmed broken links, click **Purge Selected Links**, enter a justification of at least 10 characters, and click **Confirm Purge**.
5. Re-run the scan to verify `0` unpurged defects remain.
