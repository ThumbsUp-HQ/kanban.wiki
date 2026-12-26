# How Agent Leases, Workpads, and Secret Scanning Work

Verify how 👍kanban coordinates parallel coding agents without Redis or ZooKeeper lock servers while blocking leaked API keys and high-entropy secrets in memory before they ever reach PostgreSQL disk or indexes. Every lease transition, workpad update, and circuit-breaker check enforces database-level invariants so crashed runners or looping prompts cannot corrupt your backlog.

---

## 1. The Autonomous Multi-Agent Coordination Challenge

Running autonomous AI agents (Claude Code, Codex, Gemini, and local Ollama runners) against a shared engineering backlog introduces five failure modes that traditional human trackers do not handle:
1. **Split-Brain Race Conditions:** Two autonomous agents claim the same ticket at once, overwrite each other's commits, and corrupt state.
2. **Zombie Agent Lockout:** An agent crashes, loses network connectivity, or gets evicted while holding an exclusive lock, leaving human workflows stuck.
3. **Comment Stream Pollution:** Agents emit verbose tool traces, test logs, and scratchpad notes that bury human review threads in noise.
4. **Infinite Rework Prompt Loops:** A coding agent repeatedly fails an automated QA gate and retries blindly in an unconstrained loop, burning token budgets and CI capacity.
5. **Accidental Credential Ingestion:** Agents frequently handle environment variables, API tokens, and private keys that can leak into ticket bodies, search indexes, and immutable audit logs if not blocked pre-persistence.

👍kanban addresses all five inside its core PostgreSQL and application layer:

```mermaid
graph TD
    Agent["Autonomous Agent (Gemini / Claude / Codex / Runner)"] --> LeaseGate["Atomic Lease Fencing (p6_05 CAS Fencing Token)"]
    LeaseGate --> Workpad["Silent Per-Issue Workpad (p6_10 issue_workpads)"]
    Workpad --> PushProtection["Synchronous Secret Push-Protection (Shannon Entropy Scanner)"]
    PushProtection --> BreakerCheck["Rework Circuit Breaker Gate (Streak Tracking)"]
    BreakerCheck --> Transition["Atomic PostgreSQL Transition & Audit Hash-Chain"]
```

---

## 2. PostgreSQL Issue Leases and Monotonic Fencing Tokens

Distributed coordination lives directly inside PostgreSQL (`database/migrations/sql/p6_05_issue_leases_and_fencing.up.sql` and `kanban/api/v1/issue_workflow.py`), eliminating external lock servers such as Redis or ZooKeeper.

### Database Schema and Invariants

Every issue record stores its active exclusive lease:

```sql
ALTER TABLE issues
    ADD COLUMN fencing_token BIGINT NOT NULL DEFAULT 0,
    ADD COLUMN lease_expires_at TIMESTAMPTZ,
    ADD COLUMN leased_by_principal_id UUID REFERENCES users(id) ON DELETE SET NULL;

CREATE INDEX ix_issues_lease_expires_at ON issues(lease_expires_at)
    WHERE lease_expires_at IS NOT NULL;
```

### Compare-And-Swap (CAS) Lease Acquisition

When an agent invokes `begin_work` (via REST API or `/mcp/agent`), the server executes an atomic Compare-And-Swap (CAS) update:

```sql
UPDATE issues
SET
    leased_by_principal_id = :agent_principal_id,
    lease_expires_at = clock_timestamp() + INTERVAL '15 minutes',
    fencing_token = fencing_token + 1
WHERE id = :issue_id
  AND (lease_expires_at IS NULL OR lease_expires_at < clock_timestamp() OR leased_by_principal_id = :agent_principal_id)
RETURNING fencing_token, lease_expires_at;
```

### The Monotonic Fencing Token Protocol

`fencing_token` increments strictly on every lease acquisition or extension. Any subsequent agent write (moving state, updating properties, or completing work) validates the caller's token:
- If the token matches the current database row, the mutation commits.
- If another agent acquired a newer lease while the first agent was blocked or paused, the stale write is rejected with `409 LEASE_CONFLICT`.
- If an agent crashes or disconnects, its lease expires automatically after 15 minutes (`lease_expires_at < clock_timestamp()`), allowing standby agents or human engineers to take over immediately.

---

## 3. Dedicated Issue Workpads and Rework Circuit Breakers

Silent scratchpads and rework circuit breakers (`database/migrations/sql/p6_10_issue_workpads_and_rework_breaker.up.sql` and `mcp/surfaces/agent/workpad.py`) eliminate comment spam and runaway retry loops.

### Silent Per-Issue Workpad Slot

Each issue has a dedicated `issue_workpads` record separate from human comments:
- **Zero Comment Spam:** Agents write intermediate findings, command outputs, and checklists to `issue_workpads` instead of triggering notification-heavy comment threads.
- **MCP Tool:** Exposed on `/mcp/agent` as `update_workpad`.
- **Payload & Surrogate Bounds:** Workpad payloads are capped at 65,536 bytes (`WORKPAD_PAYLOAD_TOO_LARGE`) and reject UTF-16 lone surrogates (`INVALID_UTF8_SURROGATE`) prior to UTF-8 encoding.
- **Web UI Rendering:** Rendered inside a collapsible `🤖 Workpad` drawer in `IssueSurface.tsx`.

```mermaid
sequenceDiagram
    participant Agent as Autonomous Agent
    participant MCP as /mcp/agent (update_workpad)
    participant DB as PostgreSQL (issue_workpads)
    participant UI as Web UI (IssueSurface.tsx)

    Agent->>MCP: update_workpad(identifier="KAN-42", body="# Scratchpad...")
    MCP->>DB: UPSERT INTO issue_workpads WHERE issue_id = :id
    DB-->>MCP: Success
    MCP-->>Agent: {"status": "ok", "revision": 3}
    Note over UI: Human comments stay clean; workpad appears in collapsible drawer
```

### Per-Issue Rework Loop Circuit Breaker

To halt runaway loops when automated QA gates repeatedly reject submissions:
1. **Configurable Threshold:** Transition hooks specify `max_rework_attempts` (default: 3).
2. **Streak Tracking:** The `issues` table tracks consecutive QA content rejections (`rework_rejection_streak`) and trip timestamps (`rework_tripped_at`).
3. **Timeouts & System Error Isolation (`⚠️🤖` vs. `🛑🤖`):**
   - **`GATE_TIMEOUT` / `TIMED_OUT`:** Records `decision="timed_out"`, `outcome_kind="timeout"`, `system_error=False`, posts a `🛑🤖 Gate` timeout header (or returns `pending_agent_gate` when the synchronous wait expires first), fails closed, and **does NOT increment `rework_rejection_streak`**.
   - **Infrastructure/Harness Errors (`HARNESS_ERROR`, `CONTEXT_BUILD_FAILED`, `ENTITY_LOAD_FAILED`, `HARNESS_UNAVAILABLE`):** Record `decision="error"`, `outcome_kind="system_error"`, `system_error=True`, post a `⚠️🤖 Gate` warning header, fail closed, and **do NOT increment `rework_rejection_streak`**.
   - **QA Content Vetoes (`decision="reject"`):** Post a `🛑🤖 Gate` rejection comment and **increment `rework_rejection_streak`**.
4. **Tripping the Breaker:** After 3 consecutive content vetoes:
   - Sets `rework_tripped_at = clock_timestamp()`.
   - Blocks further agent transitions with `409 REWORK_LOOP_LIMIT_EXCEEDED`.
   - Displays a `🛑🤖 Tripped Rework Breaker` banner on the issue page.
5. **Human Reset Governance:** Agents cannot reset their own breaker (`403 FORBIDDEN`). A human engineer must either manually move the ticket (which resets the streak to 0) or invoke `POST /api/v1/issues/{key}/reset-rework-breaker`.

---

## 4. Synchronous Pre-Persistence Secret Push-Protection

Synchronous secret scanning (`kanban/security/push_protection.py`) runs fail-closed across every write path (REST API, MCP calls, comments, workpads, stickies, and docs) before data reaches PostgreSQL storage, full-text indexes, vector embeddings, or the immutable SHA-256 audit ledger.

```mermaid
graph LR
    Payload["Incoming Write Payload (Prose, Comments, Workpads)"] --> Detector["Synchronous Push Protection Filter"]
    Detector --> RegEx["High-Precision Signatures (AWS, GitHub, Slack, OpenAI, DSNs)"]
    Detector --> Shannon["Token-Level Shannon Entropy Scanner (H >= 4.5, len >= 20)"]
    RegEx & Shannon --> Exemptions["Exemptions Engine (UUIDs, Git SHAs, Hashes, Base62 Ranks)"]
    Exemptions -->|Secret Detected| Reject["HTTP 422 ProblemException (SECRET_DETECTED_IN_PAYLOAD)"]
    Exemptions -->|Clean| Persist["PostgreSQL Commit & Audit Ledger Hash"]
```

### Token-Level Shannon Entropy Scanner

Random credentials that do not match known prefixes are caught via Shannon entropy analysis:

$$H(X) = -\sum_{i=1}^{n} P(x_i) \log_2 P(x_i)$$

Where $P(x_i)$ is the probability of character $x_i$ appearing in the candidate token:
- **Entropy Threshold:** Flags tokens where $H(X) \ge 4.5$ bits per character.
- **Length Constraint:** Evaluated on candidate tokens of length $\ge 20$ characters.
- **Character Class Diversity:** Requires at least three character classes (uppercase, lowercase, numeric, symbols).

### High-Precision Signature Catalog

Detects deterministic credential formats synchronously:
- **Private Key Blocks:** PEM headers (`BEGIN RSA PRIVATE KEY`, `BEGIN OPENSSH PRIVATE KEY`).
- **Cloud Provider Keys:** AWS Access Key IDs (`AKIA[0-9A-Z]{16}`, `ASIA...`), Google API keys (`AIzaSy...`), Gemini/Vertex keys (`AQ...`).
- **SCM & Platform Tokens:** GitHub Personal Access Tokens (`ghp_`, `github_pat_`), GitLab tokens (`glpat-`), Slack tokens (`xoxb-`, `xoxp-`), OpenAI keys (`sk-proj-...`), Anthropic keys (`sk-ant-api...`).
- **👍kanban Internal Keys:** Platform tokens (`kb_pat_`, `kb_eat_`, `kb_agt_`, `kb_runner_`).
- **Connection Strings (DSNs):** URIs containing embedded credentials (`postgresql://user:pass@host:5432/db`).

### Deterministic Exemption Engine

To avoid false positives on normal engineering identifiers, the scanner strictly exempts:
1. **Standard UUIDs:** RFC 4122 UUIDv4 and UUIDv7 strings.
2. **Hexadecimal Digests:** 32-character, 40-character, 64-character, and 128-character hex digests (Git SHAs, MD5, SHA-1, SHA-256).
3. **Base62 Fractional Rank Keys:** Board ordering keys (e.g. `0|hzzzzz:`).
4. **Documentation URLs:** Clean HTTP/HTTPS URLs without embedded credentials.

---

## 5. Visual Reference and Studio Screenshots

![Asynchronous Agent Gate States on Board](images/16-async-agent-gate-states.png)

![Agent Kill Switch and Immediate Grant Revocation](images/18-agent-kill-switch.png)

![Workpad and Rework Loop Circuit Breaker State](images/70-mcp-scoping-and-rework-loop.png)
