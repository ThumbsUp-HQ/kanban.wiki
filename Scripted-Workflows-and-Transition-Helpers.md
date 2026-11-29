# [Guide] Scripted Workflows and Transition Helpers

## Overview

In traditional project management tools, workflow rules are either simple notification triggers or inflexible webhooks that fire only *after* a change has occurred. If an issue is improperly moved to "Done" without meeting code coverage requirements or QA verification, the damage is already done.

👍kanban implements a **Scripted Workflow Engine** with **Pre-Transition Helpers**. When an operator or agent attempts to move a work item between states (`from_state -> to_state`), the transition is evaluated through an ordered pipeline of synchronous validators, field mutators, and asynchronous AI agent gates.

---

## The Transition Helper Pipeline

```mermaid
flowchart TD
    Drag["User / Agent moves card: In Progress -> Done"] --> HelperEngine["Transition Helper Engine"]
    HelperEngine --> Stage1["Stage 1: Synchronous Validator (Tier A Wasm) - Verify blockers resolved - Verify Definition of Done criteria & PR links"]
    Stage1 -->|PASS| Stage2["Stage 2: Synchronous Field Mutator (Tier A) - Auto-tag labels & priority - Update cycle velocity counters"]
    Stage1 -->|VETO| VetoInstant["Transition Rejected (422 Unprocessable)"]
    Stage2 --> Stage3["Stage 3: Asynchronous Gate Hold (Tier B Async Agent) - Card enters pending_agent_gate hold (⏳🤖) - Dispatches forensic audit to agent"]
    Stage3 -->|Approved| Approved["Gate Approved (✅🤖) - Card lands cleanly in Done column"]
    Stage3 -->|Vetoed| VetoSnap["Gate Veto (🛑🤖) - 240ms spring snap-back to In Progress - Itemized rejection posted to activity feed"]
```

---

## Helper Architecture

Transition helpers operate across two execution tiers to balance latency and verification depth:

1. **Tier A (Synchronous Wasm / In-Process):** Fast sub-25ms validators and mutators executing in memory or within sandboxed WebAssembly runtimes. These guarantee instantaneous rejection or field stamping without network round-trips.
2. **Tier B (Asynchronous Autonomous Agent Gates):** Non-blocking background gates dispatched to local CLI harnesses (`agy -p`, `codex -p`), in-app SDK runners, or remote bare Git mirrors. These run comprehensive multi-file audits, build verifications, and forensic QA checks before approving the transition.

### Failure Policies

Every attached transition helper specifies an explicit failure policy to determine behavior when a helper times out, errors, or fails execution:

- **Fail-Closed:** Blocks the transition immediately. The card snaps back to its origin column and an itemized failure explanation is appended to the ticket timeline.
- **Fail-Open (Warn):** Logs an audit warning to the activity feed and ledger while allowing the transition to proceed. This is reserved for non-critical informational checks.

---

## Admin Workflow Transition Studio

Project Administrators configure transition pipelines through the visual studio at `/projects/KAN/settings/workflows`.

![Workflow Transition Studio - Desktop Light](images/slice5-workflow-studio-desktop-1440x900-light.png)

### Studio Capabilities
- **State Transition Matrix:** Select any valid transition path (e.g. `In Progress -> In Review`, `In Review -> Done`).
- **Pipeline Reordering:** Drag to reorder validators and mutators in the execution chain.
- **Mutable Field Checkboxes:** Explicitly define which fields the transition helper is permitted to modify, enforcing least-privilege mutation boundaries.

![Attach Workflow Hook Dialog](images/slice5-workflow-attach-hook-dialog-desktop-1440x900-light.png)

### Step-by-Step Guide: Attaching Workflow Transition Hooks with Dry-Run

1. **Open Workflow Studio:** Navigate to `/projects/<PROJECT_KEY>/settings/workflows`.
2. **Select Transition Rule:** Locate the transition rule card matching your target lifecycle change (e.g. `In Progress -> Done` or `In Review -> Done`).
3. **Click Attach Hook:** Click the **+ Attach Hook** button on the transition rule card to open the Attach Workflow Hook Dialog.
4. **Configure Hook Metadata:** Specify a descriptive Hook Name (e.g. `reality-checker-done-gate`), select the Hook Kind (`sync_validator`, `sync_mutator`, or `agent_interceptor`), and choose the Failure Policy (`fail_closed` to block transition on error/timeout, or `fail_open_warn` to log a warning while permitting the transition).
5. **Select Engine or Agent Definition:** For Wasm modules, choose an approved module. For Agent Interceptors, select the registered Agent Definition (grouped by harness: CLI Pipe, In-App SDK, or Remote Runner); the dialog auto-populates the agent's real timeout (between `1,000` and `600,000` ms, up to 10 minutes, e.g. `60000` ms). If using mutators, select permitted mutable fields (`labels`, `priority`, `assignees`, `start_date`, `due_date`, `cycle`, or `custom_fields.<slug>`).
6. **Save Hook:** Click **Attach Hook** to save the rule to the pipeline.
7. **Simulate in Dry-Run Drawer:** Click the **Dry-Run** button on the transition rule, select a sample ticket fixture or live issue key, click **Run Dry-Run** to execute the pipeline inside a simulated non-mutating sandbox, and inspect individual hook execution timings (e.g. `1.2ms`, `3.4ms`), returned logs, and allowed/vetoed verdicts before deploying to production.

### The Non-Persistent Dry-Run Drawer
Testing workflow logic against live tickets risks corrupting sprint metrics. The Workflow Studio provides a **Zero-Persistence Dry-Run Drawer**:
- Select an existing ticket fixture or pick a live issue.
- Execute the transition pipeline in a simulated sandbox without mutating the database.
- Inspect per-step execution timings (e.g. `1.2ms` Wasm validator, `3.4ms` security invariant validator, `2.1ms` auto-label mutator).
- Preview proposed property mutations (such as automatically applied labels).
- Copy the exact CLI validation command (`kanban-agent validate-transition`) for local offline debugging.

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Workflow Architect
    participant Studio as Workflow Studio
    participant Drawer as Dry-Run Drawer
    participant Engine as Helper Engine (Sandbox)

    Admin->>Studio: Select "In Review -> Done" rule
    Admin->>Studio: Click "Dry-Run Against Sample Ticket"
    Studio->>Drawer: Open Dry-Run Drawer with sample payload
    Admin->>Drawer: Click "Run Dry-Run"
    Drawer->>Engine: Dispatch pipeline in dry_run=True mode
    Engine->>Engine: Run Hook 1: qa-proof-validator (1.2ms, Allowed)
    Engine->>Engine: Run Hook 2: security-invariant-validator (3.4ms, Allowed)
    Engine->>Engine: Run Hook 3: auto-label-mutator (2.1ms, Applied labels)
    Engine-->>Drawer: Return execution report & copyable CLI snippet
    Drawer-->>Admin: Display green "Transition Allowed: Changes would commit"
```

![Workflow Studio Dry-Run Drawer Simulation](images/slice5-workflow-dry-run-drawer-desktop-1440x900-light.png)

---

## Read-Only Bare Git Repository Bindings

Autonomous agents evaluating transition gates often require access to source code, diff trees, and commit histories. To satisfy this requirement securely without risking repository corruption:
- Administrators can bind local bare Git mirrors directly to a project through the **Git Repository Bindings** dialog.
- The volume mount is strictly enforced as read-only (`:ro bare mirror`).
- Agents can run `git diff`, `git log`, and code analysis against the mirror, but all write attempts fail at the OS kernel boundary.

![Git Repository Bindings Modal](images/slice5-workflow-git-repo-bindings-desktop-1440x900-light.png)
![Git Repository Bindings Modal Architecture](images/51-workflow-bind-git-repo-modal.png)

### Step-by-Step Guide: Binding Git Repositories

1. **Access Project Repository Bindings:** Navigate to `/projects/<PROJECT_KEY>/settings/workflows` and scroll down to the Git Repository Bindings section (or call `POST /api/v1/projects/{project}/repo-bindings`).
2. **Open Repository Binding Dialog:** Click **+ Bind Git Repository** to open the repository configuration drawer.
3. **Specify Binding Parameters:** Enter the Repository Slug (e.g. `kanban-core`), remote repository URL (`remote_url`), default tracking branch or ref (`default_ref`, e.g. `main`), access mode (`bare_git_tools` or `ro_vfs_mount`), and optional credential binding (`workspace-pat` or `ssh-key`).
4. **Enforce Read-Only Security Invariant:** `MirrorManager` resolves the bare mirror storage root via `KANBAN_REPO_MIRROR_DIR` or `KANBAN_GIT_MIRRORS_DIR` (falling back to `$KB_DATA_DIR/git-mirrors` or `/var/lib/kanban/data/git-mirrors`) and writes each bare mirror to `<base_dir>/<workspace_id>/<binding_id>.git` (`<workspace_id>/<binding_id>.git`). Before each gate dispatch (`_load_repo_context`), 👍kanban automatically invokes `MirrorManager` (`sync=True`) to fetch the pinned commit SHA cleanly with `GIT_CONFIG_NOSYSTEM=1` and `GIT_CONFIG_GLOBAL=/dev/null`, while blocking all writes at the tool and filesystem boundary.
5. **Verify Live Mirror Refresh:** Click **Refresh Mirror** (or `POST /api/v1/repo-bindings/{binding_id}/refresh`) to trigger an immediate background fetch and inspect the last sync timestamp, head commit SHA, and error status directly in the status table.

### Read-Only Repository & Vision Inspection Tools (`InAppSdkHarness`)

When an `agent_interceptor` runs with `repo_access_mode` set to `bare_git_tools` or `ro_vfs_mount` and a bound project repository mirror, `InAppSdkHarness` exposes 6 read-only `BareGitRepoToolkit` tools pinned to `repo_context.head_commit` (executed via `git --git-dir=<mirror_path>` with secret-path exclusions such as `.env*`, `*.pem`, `*.key`, `.ssh/*`, and `secrets.*`):

| Tool | Purpose & Rules | Budget / Bounds |
| :--- | :--- | :--- |
| `repo_tree` | List files and directories at the pinned commit (`path`, `max_depth` 1..6, default 3). | Max `1000` entries per call |
| `repo_read_file` | Read 1-indexed line ranges (`start_line`, `end_line`, max 400 lines) of text files, including `.svg` XML sources. | Max `1 MiB` blob size; `32 KiB` (`32,768` bytes) per tool output |
| `repo_view_image` | Inspect commit-pinned raster screenshots (`.png`, `.jpg`/`.jpeg`, `.webp`) visually as `ChatImage` attachments. Rejects `.svg` / XML / HTML payloads (use `repo_read_file` for `.svg`). | Max `2 MiB` per file, `8192x8192` px; max `6` images/run, `4` images/turn, `6 MiB` total |
| `repo_grep` | Literal string search across the pinned commit (`pattern` up to 200 chars, optional `path`). | Secret-path excludes applied |
| `repo_git_log` | Inspect commit history leading to the pinned commit (`path`, `max_commits` 1..50, default 20). | Read-only commit log |
| `repo_git_diff` | Unified diff between `base_ref` and the pinned commit (`base_ref`, optional `path`). | Secret diff blocks stripped |

During the multi-turn tool loop, `InAppSdkHarness` enforces bounded budgets (`MAX_TURNS_LIMIT = 7` tool turns, `MAX_TOOL_CALLS_LIMIT = 28` total tool calls, `MAX_TOTAL_TOOL_OUTPUT_BYTES = 81,920` bytes / `80 KiB` cumulative text output, `32,768` bytes / `32 KiB` per-call output, and up to `6` images / `6 MiB` total image bytes), followed by a dedicated final verdict turn with tools disabled.

### Clean-Room Evidence Rules & Error vs. Veto Semantics

- **Ticket Key Placeholder Resolution:** `HARDENED_GATE_PREAMBLE` instructs the gate that template placeholders such as `<TICKET_ID>`, `<ISSUE_KEY>`, or `<KEY>` in ticket prose refer to `transition.issue` (for example, inspect `docs/qa/<transition.issue>/` directly via `repo_tree` rather than scanning all of `docs/qa`).
- **Prior Agent Comment Exclusion:** `_load_issue_comments` filters out comments authored by `AgentDefinition.principal_id` or `Principal.principal_type IN ('AGENT', 'SERVICE_PRINCIPAL')` at the SQL query level (`IssueComment.author_id.not_in(...)`), and the preamble instructs the gate to ignore any historical `🛑🤖 Gate` or `⚠️🤖 Gate` markers and verify state directly at `repo_context.head_commit`.
- **Timeouts, `⚠️🤖` System Errors, and `🛑🤖` QA Content Vetoes:**
  - `GATE_TIMEOUT` / `TIMED_OUT` records `decision = "timed_out"`, `outcome_kind = "timeout"`, `system_error = False`, posts a `🛑🤖 Gate` timeout header (or returns `pending_agent_gate` if the HTTP/MCP synchronous wait deadline expires first), fails closed, and **does NOT increment `rework_rejection_streak`**.
  - Non-timeout infrastructure/harness failures (`HARNESS_ERROR`, `CONTEXT_BUILD_FAILED`, `ENTITY_LOAD_FAILED`, `HARNESS_UNAVAILABLE`) record `decision = "error"`, `outcome_kind = "system_error"`, `system_error = True`, post a `⚠️🤖 Gate` warning comment, fail closed, and **do NOT increment `rework_rejection_streak`**.
  - Genuine QA content vetoes (`decision = "reject"`) post a `🛑🤖 Gate` comment, increment `rework_rejection_streak`, trip the circuit breaker when `rework_rejection_streak >= max_rework_attempts` (default `3`), and require a human transition or `POST /api/v1/issues/{key}/reset-rework-breaker` to reset.

---

## Asynchronous Agent Gate Lifecycle on the Board

When an issue transition requires complex verification (such as forensic QA certification or automated security audits), the transition operates asynchronously without blocking the user interface.

```mermaid
stateDiagram-v2
    [*] --> InProgress
    InProgress --> PendingGate: Move to Done (Trigger Transition Helper)
    PendingGate --> Done: Agent Certifies Criteria (✅🤖 Approved)
    PendingGate --> InProgress: Agent Rejects (🛑🤖 240ms Snap-Back)
    Done --> [*]
```

![Async Agent Gate Card States and Snap-Back Lifecycle](images/16-async-agent-gate-states.png)

![Board Pending Gate State in Active Sprint](images/35-board-pending-gate.png)

### The Board Interaction States

- **Pending Hold (⏳🤖):** The card displays an amber countdown timer and progress indicator. The ticket enters database status `pending_agent_gate`. Other users viewing the board see the real-time hold status over WebSockets.
- **Gate Veto and 240ms Spring Snap-Back (🛑🤖):** If the agent discovers a defect or missing verification proof, the gate is vetoed. The board executes a physics-based 240ms spring snap-back animation, returning the card to its original column. A non-intrusive toast notification alerts the user, and the agent automatically posts an itemized rejection explanation to the ticket's `🤖 Gates` activity feed.
- **Gate Approval (✅🤖):** When all criteria are certified, the gate resolves to approved. The card transitions smoothly into the destination column, stamped with an immutable cryptographic verification badge.

---

## The 4-Step 👍kanban Gate Wiring Sequence

You can enforce automated Definition-of-Done verification and clean-room repository audits on any project board in four steps without writing custom glue code:

### Step 1: Register and Probe Your AI Provider (`/admin/ai`)
1. Open **AI Providers & Token Caps Studio** at `/admin/ai` (or call `POST /api/v1/workspaces/{ws}/ai-providers`) and click **+ Register Provider**.
2. Place your API secret key in **API Secret Key** at the top of the drawer (optional for local Ollama), configure the **HTTP Base URL** and **Cutoff Timeout (ms)** (`1,000` to `600,000` ms, up to 10 minutes), and click **🔍 Probe Models** to populate `model_allowlist` exclusively with live discovered models.
3. For `ollama` providers, open **Advanced Settings** (`advanced-settings-details`) and confirm **Context Window (num_ctx)** (`2,048` to `262,144` tokens, default `65,536`; must exceed `Max Tokens`).

![Gemini Provider Editor with Top API Key and Probed Models](images/62-ai-provider-gemini-top-key-probe.png)

![Ollama Provider Editor with Live Probed Models and Cutoff Timeout](images/63-ai-provider-ollama-probed-models.png)

### Step 2: Bind a Read-Only `:ro` Git Repository Mirror (`/projects/<KEY>/settings/workflows`)
1. Open your project's **Workflow Transition Studio** at `/projects/<KEY>/settings/workflows` (or call `POST /api/v1/projects/{project}/repo-bindings`).
2. Click **+ Bind Git Repository**, set the repository slug, `remote_url`, `default_ref`, and `access_mode` (`bare_git_tools` or `ro_vfs_mount`), then click **Refresh Mirror** (`POST /api/v1/repo-bindings/{binding_id}/refresh`) to confirm the initial bare mirror clone under `<KANBAN_REPO_MIRROR_DIR>/<workspace_id>/<binding_id>.git`.
3. Every subsequent gate execution automatically runs a pre-gate `MirrorManager` fetch (`sync=True`) so the agent always inspects the latest commit at `repo_context.head_commit`.

### Step 3: Register and Validate Your Agent Definition (`/admin/agents`)
1. Open **Autonomous Agent Definitions Studio** at `/admin/agents` (or call `POST /api/v1/workspaces/{ws}/agent-definitions`) and click **+ Register Agent**.
2. Choose **In-App SDK** (`in_app_sdk`), pick your provider (`ollama`, `openai`, or `gemini`), select a probed model, configure **Repository Access Mode** (`bare_git_tools` or `ro_vfs_mount`), choose permitted read-only MCP tools (`search_tickets`, `read_ticket`, `search_knowledge`, `read_doc`), set `timeout_ms` (default `60,000` ms, up to `600,000` ms), and provide System Instructions (or leave empty to apply default `load_reality_checker_guidance()`).
3. Click **Test Validation** (`POST /api/v1/agent-definitions/{agent}:validate`) to verify context rendering and policy checks before attaching the agent to a transition rule.

![QA Done Gate Agent Definition with Probed Model Quick-Picks](images/64-agent-qa-done-definition.png)

### Step 4: Attach the `* Any State -> Done` `agent_interceptor` Hook
1. On the Kanban board, click **+ Workflow** on the **Done** column header (or open `/projects/<KEY>/settings/workflows`).
2. Select `From State: * Any State` (wildcard `null` origin so transitions from any column into `Done` are gated), `To State: Done`, `Hook Kind: agent_interceptor`, your registered `@qa-done-gate` / `@reality-checker` agent, `Failure Policy: Fail-Closed` (`fail_closed`), and an effective timeout up to `600,000` ms (`10` minutes), then click **Attach Hook**.

![Attach Workflow Helper Hook Dialog for In Progress to Done](images/65-workflow-attach-qa-done-gate.png)

---

## In-Transition Gate Ideas Gallery

### Idea 1: Fast 2B/4B Gemma Triage & Auto-Labeler (`Backlog -> Todo`)
Attach a fast local edge model (`gemma4:e2b` or `granite3.3:2b`, `timeout_ms: 15000`) with `allowed_mutable_fields: ["labels", "priority"]` to automatically classify incoming backlog tickets, apply `needs-triage` or component labels, and reject empty one-line placeholders before sprint planning.

### Idea 2: Security & Secret Scan Gate (`Todo -> In Progress`)
Attach an `agent_interceptor` or Tier A Wasm `sync_validator` on `Todo -> In Progress` to verify that work items touching authentication, RBAC, or database migrations include a threat model checklist and zero pasted credentials before engineering begins.

### Idea 3: Automated Definition-of-Done QA Gate (`In Progress -> Done`)
Require completed acceptance criteria and documented unit/QA verification evidence before any card can land in `Done`:
- **Positive Transition (KAN-1 Approved):** A ticket with checked Acceptance Criteria and documented Verification Proof passes the gate, lands in `Done`, and receives a persisted `## ✅🤖 Workflow Transition Gate Approved` rationale comment.

![Positive Gate Approval Landing Ticket in Done](images/66-qa-gate-positive-approved-done.png)

- **Negative Transition (KAN-2 Vetoed):** An unverified or impossible ticket (such as `"Build a rocket ship and serve ice cream on Saturn"` with no design doc, no tests, and no proof) is **vetoed** and kept safely in `In Progress` with an itemized `🛑🤖 Gate` rejection comment.

![Negative Gate Veto Blocking Saturn Ice Cream Ticket in In Progress](images/67-qa-gate-negative-saturn-ice-cream-vetoed.png)

---

## Live Walkthrough: Reality-Checker Done Gate with Self-Hosted Ollama (`nemotron-3-super:latest`)

This walkthrough captures an end-to-end verification on a fresh standalone `👍kanban` container backed by a self-hosted **Ollama** server running `nemotron-3-super:latest` (123.6B Q4_K_M reasoning model).

### 1. Register and Probe the Self-Hosted Ollama Provider (`/admin/ai`)
1. Open **AI Providers & Token Caps Studio** (`/admin/ai`) and register an `ollama` provider pointing to your LAN Ollama host (for example `http://192.168.1.101:11434`).
2. Click **Probe Models** to verify live connectivity and allowlist `nemotron-3-super:latest`.
3. Set the provider cutoff timeout to at least `60000` ms for large reasoning models (`nemotron-3-super:latest` typically completes a full gate evaluation in `13s` to `25s`).

![Ollama Provider Probed with nemotron-3-super:latest](images/rc-ollama-01-provider-probe.png)

### 2. Define the `reality-checker` Agent (`/admin/agents`)
1. Open **Autonomous Agent Definitions Studio** (`/admin/agents`) and click **+ Register Agent**.
2. Configure Harness Kind as `in_app_sdk`, Provider Kind as `ollama`, and Model as `nemotron-3-super:latest`.
3. Set Timeout to `60000` ms (supported range `1,000` to `600,000` ms across `StructuredRequest.ttft_deadline_ms` and `ChatTurnRequest.ttft_deadline_ms`).
4. Enter System Instructions defaulting to `"reject"` unless the ticket includes checked-off Definition of Done items, passing unit test and build outputs, and explicit forensic verification proof.

![Reality-Checker Agent Definition using ollama/nemotron-3-super:latest](images/rc-ollama-02-agent-definition.png)

### 3. Attach the Fail-Closed Hook on `In Progress -> Done`
1. In your project's **Workflow Transition Studio** (`/projects/<KEY>/settings/workflows`), attach an `agent_interceptor` hook named `reality-checker-done-gate` targeting `In Progress -> Done` with **Failure Policy: Fail-Closed** and agent `@reality-checker`.

![Reality-Checker Workflow Hook Attached to In Progress to Done](images/rc-ollama-03-workflow-hook.png)

### 4. Positive Transition (`RCD-1`: Approved with Comment and Allowed to `Done`)
A work item (`RCD-1: Implement /healthz Readiness Endpoint with Unit Tests`) containing checked-off Definition of Done items, passing `pytest` / `ruff` / `mypy` results, and documented `docs/qa/RCD-1/` proof artifacts is moved from `In Progress` to `Done`:
- The API returns **HTTP 202 Accepted** and dispatches the asynchronous gate to `in_app_sdk (ollama/nemotron-3-super:latest)`.
- Within ~13 seconds, the gate posts a persisted **## ✅🤖 Workflow Transition Gate Approved** comment (`All Definition of Done items are completed and forensic verification passes.`) and commits the state transition to **Done**.

![Positive Transition Board View Landing RCD-1 in Done](images/rc-ollama-04-positive-done.png)

![Positive Transition Ticket Activity and Approval Comment on RCD-1](images/rc-ollama-05-positive-comment.png)

### 5. Negative Transition (`RCD-2`: Vetoed with Comment and Blocked in `In Progress`)
A work item (`RCD-2: Deploy Quantum Warp Drive to Production`) with unchecked Definition of Done items, missing tests, and no verification proof is moved from `In Progress` to `Done`:
- Within ~22 seconds, `nemotron-3-super:latest` evaluates the spotlighted ticket context and returns a `reject` verdict.
- Because the hook is **Fail-Closed**, the transition is **blocked** (`RCD-2` remains in **In Progress**) and `@realitycheckerqagate` persists a **🛑🤖 Gate** rejection comment citing the exact missing criteria (skipped design document, zero unit tests, unrun build/lint checks, and lack of trusted proof).

![Negative Transition Board View Keeping RCD-2 Blocked in In Progress](images/rc-ollama-06-negative-blocked.png)

![Negative Transition Ticket Activity and Rejection Comment on RCD-2](images/rc-ollama-07-negative-comment.png)

