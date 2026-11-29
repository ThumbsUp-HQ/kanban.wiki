# [Architectural] Autonomous Agent Lease Fencing, Workpad Rework Breaker, and Secret Push-Protection Guide

Authoritative architectural reference and engineering guide for distributed agent coordination: atomic PostgreSQL issue leases with monotonic fencing tokens, silent per-issue workpads, rework loop circuit breakers, and pre-persistence Shannon-entropy secret push-protection.

---

## 1. The Autonomous Multi-Agent Coordination Challenge

Deploying autonomous AI agents (such as Codex, Gemini, Claude, and local LLM runners) at enterprise scale introduces unique distributed systems challenges that do not exist in purely human-driven issue trackers:
1. **Split-Brain Race Conditions:** Two autonomous agents can simultaneously pick up the same ticket, overwrite each other's commits, and corrupt ticket state.
2. **Zombie Agent Lockout:** If an agent encounters a network timeout, container eviction, or unhandled crash while holding an exclusive lock, human workflows must not remain permanently frozen.
3. **Comment Stream Pollution:** Autonomous agents generate extensive chain-of-thought traces, bash command outputs, and intermediate test results. Dumping these into public ticket comment threads creates overwhelming noise for human stakeholders.
4. **Infinite Rework Prompt Loops:** When an agent's code submission fails an automated QA gate or security check, the agent may attempt immediate fixes in an unconstrained loop, rapidly consuming token quotas and thrashing CI/CD pipelines.
5. **Accidental Credential Ingestion:** Autonomous agents routinely handle environment variables, API tokens, and private keys. Without strict pre-persistence filters, credentials can easily leak into database tables, search indexes, and immutable audit logs.

👍kanban resolves all five challenges through a layered autonomous agent safety architecture:

```mermaid
graph TD
    Agent["Autonomous Sub-Agent (Gemini / Claude / Codex / Runner)"] --> LeaseGate["Atomic Lease Fencing (p6_05 CAS Fencing Token)"]
    LeaseGate --> Workpad["Silent Per-Issue Workpad (p6_10 issue_workpads)"]
    Workpad --> PushProtection["Synchronous Secret Push-Protection (Shannon Entropy Scanner)"]
    PushProtection --> BreakerCheck["Rework Circuit Breaker Gate (Streak Tracking)"]
    BreakerCheck --> Transition["Atomic PostgreSQL Transition & Audit Hash-Chain"]
```

---

## 2. PostgreSQL Issue Leases and Monotonic Fencing Tokens

Ticket `KAN-69` implements distributed coordination primitives directly inside PostgreSQL (`database/migrations/sql/p6_05_issue_leases_and_fencing.up.sql` and `kanban/api/v1/issue_workflow.py`), preventing split-brain race conditions without requiring external Redis or ZooKeeper dependencies.

### Database Schema and Invariants

Every issue record tracks its exclusive execution lease:

```sql
ALTER TABLE issues
    ADD COLUMN fencing_token BIGINT NOT NULL DEFAULT 0,
    ADD COLUMN lease_expires_at TIMESTAMPTZ,
    ADD COLUMN leased_by_principal_id UUID REFERENCES users(id) ON DELETE SET NULL;

CREATE INDEX ix_issues_lease_expires_at ON issues(lease_expires_at)
    WHERE lease_expires_at IS NOT NULL;
```

### Compare-And-Swap (CAS) Lease Acquisition

When an agent invokes `begin_work` (via REST API or the `/mcp/agent` tool), the server executes an atomic Compare-And-Swap (CAS) query:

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

The returned `fencing_token` is an integer that strictly increments with every lease acquisition or extension. When an agent attempts to mutate the ticket (transitioning state, posting workpads, or modifying properties), it must include its assigned `fencing_token`:
- If the token matches the current database record, the write succeeds.
- If another agent acquired a newer lease while the first agent was computing, the database record contains a higher `fencing_token`. The outdated write is rejected with `409 LEASE_CONFLICT`.
- If an agent crashes or loses network connectivity, its lease expires automatically after 15 minutes (`lease_expires_at < clock_timestamp()`), allowing standby agents or human engineers to take over without manual intervention.

---

## 3. Dedicated Issue Workpads and Rework Circuit Breakers

Ticket `KAN-71` resolves the twin issues of comment pollution and runaway prompt loops (`database/migrations/sql/p6_10_issue_workpads_and_rework_breaker.up.sql` and `mcp/surfaces/agent/workpad.py`).

### Silent Per-Issue Workpad Slot

Each issue maintains a dedicated, isolated scratchpad table (`issue_workpads`):
- **Zero Comment Spam:** Agents write intermediate reasoning traces, scratch scripts, sub-task breakdowns, and tool outputs to the workpad instead of creating hundreds of notification-triggering comments.
- **Model Context Protocol Tool:** Exposed on `/mcp/agent` as `update_workpad` within a compact schema budget (1,674 tokens).
- **Payload & Surrogate Bounds:** Workpad bodies are bounded to 65,536 bytes (`WORKPAD_PAYLOAD_TOO_LARGE`) and enforce strict UTF-16 lone surrogate rejection (`INVALID_UTF8_SURROGATE`).
- **Web UI Rendering:** The web application displays the workpad inside a collapsible `🤖 Workpad` drawer in `IssueSurface.tsx`, keeping human comment streams pristine.

```mermaid
sequenceDiagram
    participant Agent as Autonomous Agent
    participant MCP as /mcp/agent (update_workpad)
    participant DB as PostgreSQL (issue_workpads)
    participant UI as Human Web UI (IssueSurface.tsx)

    Agent->>MCP: update_workpad(identifier="KAN-42", body="# Execution Scratchpad...")
    MCP->>DB: UPSERT INTO issue_workpads WHERE issue_id = :id
    DB-->>MCP: Success
    MCP-->>Agent: {"status": "ok", "revision": 3}
    Note over UI: Human comment feed remains clean; workpad rendered in collapsible drawer
```

### Per-Issue Rework Loop Circuit Breaker

To halt runaway execution loops when automated QA gates or specialist reviews repeatedly veto code changes:
1. **Configurable Threshold:** Workflow transition hooks define a `max_rework_attempts` threshold (default: 3).
2. **Rejection Streak Tracking:** The `issues` table tracks consecutive QA content rejections (`rework_rejection_streak`) and trip timestamps (`rework_tripped_at`).
3. **Timeouts & System Error Isolation (`⚠️🤖` vs. `🛑🤖`):**
   - **`GATE_TIMEOUT` / `TIMED_OUT`:** Records `decision="timed_out"`, `outcome_kind="timeout"`, `system_error=False`, posts a `🛑🤖 Gate` timeout header (or returns `pending_agent_gate` if the HTTP/MCP synchronous wait deadline expires first), fails closed, and **does NOT increment `rework_rejection_streak`**.
   - **Non-Timeout Infrastructure/Harness Errors (`HARNESS_ERROR`, `CONTEXT_BUILD_FAILED`, `ENTITY_LOAD_FAILED`, `HARNESS_UNAVAILABLE`):** Record `decision="error"`, `outcome_kind="system_error"`, `system_error=True`, post a `⚠️🤖 Gate` warning header, fail closed, and **do NOT increment `rework_rejection_streak`**.
   - **QA Content Vetoes (`decision="reject"`):** Post a `🛑🤖 Gate` rejection comment and **increment `rework_rejection_streak`**.
4. **Tripping the Breaker:** If an agent's submission fails QA verification 3 times consecutively, the system trips the breaker:
   - Sets `rework_tripped_at = clock_timestamp()`.
   - Agent-initiated state transitions are blocked with `409 REWORK_LOOP_LIMIT_EXCEEDED`.
   - Renders a prominent `🛑🤖 Tripped Rework Breaker` banner on the web issue screen.
5. **Human Reset Governance:** Agents are strictly forbidden from resetting their own circuit breaker (API returns `403 FORBIDDEN`). Only a human engineer can review the blockage and clear the breaker:
   - Manually transitioning the ticket automatically resets the streak to 0.
   - Alternatively, human admins can trigger `POST /api/v1/issues/{key}/reset-rework-breaker`.

---

## 4. Synchronous Pre-Persistence Secret Push-Protection

Ticket `KAN-72` establishes synchronous, fail-closed pre-persistence secret push-protection (`kanban/security/push_protection.py`) across all write paths (REST API, MCP tool calls, digital stickies, and technical documents).

### The Invariant: Block Before Persistence

Unlike asynchronous background scrubbers that attempt to clean data after insertion, 👍kanban scans prose synchronously before it touches PostgreSQL storage, search TSV indexes, vector embeddings, or the immutable SHA-256 audit ledger.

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

High-entropy random keys that do not match known regex patterns are detected via Shannon entropy analysis:

$$H(X) = -\sum_{i=1}^{n} P(x_i) \log_2 P(x_i)$$

Where $P(x_i)$ is the probability of character $x_i$ appearing within the token string.
- **Entropy Threshold:** Flags tokens where $H(X) \ge 4.5$ bits per character.
- **Length Constraint:** Applied only to candidate tokens of length $\ge 20$ characters.
- **Character Class Diversity:** Candidates must span at least three character classes (uppercase, lowercase, numeric, special symbols).

### High-Precision Signature Catalog

The scanner detects dozens of deterministic cloud credentials:
- **Private Key Blocks:** PEM headers (`BEGIN RSA PRIVATE KEY`, `BEGIN OPENSSH PRIVATE KEY`).
- **Cloud Provider Keys:** AWS Access Key IDs (`AKIA[0-9A-Z]{16}`, `ASIA...`), Google API keys (`AIzaSy...`), Gemini/Vertex keys (`AQ...`).
- **SCM & Platform Tokens:** GitHub Personal Access Tokens (`ghp_`, `github_pat_`), GitLab tokens (`glpat-`), Slack tokens (`xoxb-`, `xoxp-`), OpenAI keys (`sk-proj-...`), Anthropic keys (`sk-ant-api...`).
- **👍kanban Internal Keys:** Platform tokens (`kb_pat_`, `kb_eat_`, `kb_agt_`, `kb_runner_`).
- **Connection Strings (DSNs):** URIs containing embedded passwords (`postgresql://user:pass@host:5432/db`).

### Deterministic Exemption Engine

To prevent false-positive blocks on benign technical data, the scanner strictly exempts:
1. **Standard UUIDs:** RFC 4122 UUIDv4 and UUIDv7 strings.
2. **Hexadecimal Digests:** 32-character, 40-character, 64-character, and 128-character hex strings (Git commit SHAs, MD5, SHA-1, SHA-256 digests).
3. **Base62 Fractional Rank Keys:** Board ordering keys (e.g. `0|hzzzzz:`).
4. **Documentation URLs:** Clean HTTP/HTTPS hyperlinks containing no embedded authentication credentials.

---

## 5. Visual Reference and Studio Screenshots

![Asynchronous Agent Gate States](images/16-async-agent-gate-states.png)

![Agent Kill Switch and Emergency Fencing](images/18-agent-kill-switch.png)

![Model Context Protocol Scoping and Rework Loop Breaker](images/70-mcp-scoping-and-rework-loop.png)
