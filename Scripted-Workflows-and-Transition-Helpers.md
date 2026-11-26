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
    Stage1 -->|PASS| Stage2["Stage 2: Synchronous Field Mutator (Tier A) - Auto-set closed_at timestamp - Update cycle velocity counters"]
    Stage1 -->|VETO| VetoInstant["Transition Rejected (422 Unprocessable)"]
    Stage2 --> Stage3["Stage 3: Asynchronous Gate Hold (Tier B Async Agent) - Card enters pending_agent_gate hold (⏳🤖) - Dispatches forensic audit to agent"]
    Stage3 -->|Approved| Approved["Gate Approved (✅🤖) - Card lands cleanly in Done column"]
    Stage3 -->|Vetoed| VetoSnap["Gate Veto (🛑🤖) - 240ms spring snap-back to In Progress - Itemized rejection posted to activity feed"]
```

---

<a id="helper-architecture"></a>
## Helper Architecture

Transition helpers operate across two execution tiers to balance latency and verification depth:

1. **Tier A (Synchronous Wasm / In-Process):** Fast sub-25ms validators and mutators executing in memory or within sandboxed WebAssembly runtimes. These guarantee instantaneous rejection or field stamping without network round-trips.
2. **Tier B (Asynchronous Autonomous Agent Gates):** Non-blocking background gates dispatched to local CLI harnesses (`agy -p`, `codex -p`), in-app SDK runners, or remote bare Git mirrors. These run comprehensive multi-file audits, build verifications, and forensic QA checks before approving the transition.

<a id="failure-policies"></a>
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
3. **Click Attach Hook:** Click the **`+ Attach Hook`** button on the transition rule card to open the **Attach Workflow Hook Dialog**.
4. **Configure Hook Metadata:**
   - **Hook Name:** Enter a descriptive identifier (e.g. `reality-checker-done-gate` or `check-pr-merged`).
   - **Hook Kind:** Choose between `sync_validator` (Wasm validator), `sync_mutator` (Wasm field mutator), or `agent_interceptor` (Async AI agent gate).
   - **Failure Policy:** Select `Fail-Closed` (blocks card on error/timeout) or `Fail-Open` (logs warning and permits card).
5. **Select Engine / Agent:**
   - For Wasm modules: Choose from built-in or verified modules (e.g. `check-blockers-resolved`, `auto-timestamp-closed`).
   - For Agent Interceptors: Select the registered **Agent Definition** (grouped by harness: `CLI Pipe`, `In-App SDK`, or `Remote Runner`). The dialog auto-populates the agent's real `timeout_ms` (e.g. `60000ms`).
   - If using mutators: Explicitly select permitted mutable fields (`closed_at`, `labels`, `priority`). System invariants forbid modifying `state` or `description_markdown`.
6. **Save Hook:** Click **`Attach Hook`** to save the rule to the pipeline.
7. **Simulate in Dry-Run Drawer:**
   - Click the **`Dry-Run`** button on the transition rule.
   - Select an existing issue fixture or pick a live issue key.
   - Click **`Run Dry-Run`** to execute the pipeline inside a simulated non-mutating sandbox.
   - Inspect individual hook execution timings (e.g. `1.2ms`, `3.4ms`), returned logs, and allowed/vetoed verdicts before committing changes to production.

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

1. **Access Project Repository Bindings:** Navigate to `/projects/<PROJECT_KEY>/settings/workflows` and scroll down to the **Git Repository Bindings** section.
2. **Click Add Repository Binding:** Click **`+ Add Repository`** to open the repository configuration drawer.
3. **Specify Binding Parameters:**
   - **Repository Slug / Name:** Provide a clean identifier (e.g. `main-repo` or `kanban-core`).
   - **Remote URL / Mirror Path:** Enter the Git remote URL (e.g. `https://github.com/org/repo.git`) or local server path.
   - **Default Tracking Branch:** Specify the default branch (`main` or `master`).
   - **Sync Policy:** Enable automated fetch intervals (e.g. every 15 minutes) or manual trigger only.
4. **Enforce Read-Only Security Invariant:** The backend provisions a bare mirror under `/var/lib/kanban/repos/<project>/<slug>.git` with strict read-only POSIX permissions. Even if an agent gains shell execution capability inside a runner, commits or branch writes are rejected at the filesystem level.
5. **Verify Live Sync:** Click **`Sync Now`** to trigger an immediate fetch and inspect the last sync timestamp, head commit SHA, and branch count directly in the status table.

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

1. **Pending Hold (`⏳🤖`):**
   - The card displays an amber countdown timer and progress indicator.
   - The ticket enters database status `pending_agent_gate`.
   - Other users viewing the board see the real-time hold status over WebSockets.
2. **Gate Veto and 240ms Spring Snap-Back (`🛑🤖`):**
   - If the agent discovers a defect or missing verification proof, the gate is vetoed.
   - The board executes a physics-based 240ms spring snap-back animation, returning the card to its original column.
   - A non-intrusive toast notification alerts the user, and the agent automatically posts an itemized rejection explanation to the ticket's `🤖 Gates` activity feed.
3. **Gate Approval (`✅🤖`):**
   - When all criteria are certified, the gate resolves to approved.
   - The card transitions smoothly into the destination column, stamped with an immutable cryptographic verification badge.

---

## The Easiest 3-Step Recipe to Implement an Automated QA Gate on `Done`

You can enforce automated Definition-of-Done verification on any project board in three steps without writing custom glue code:

### Step 1: Register and Probe Your AI Provider (`/admin/ai`)
1. Open **AI Providers & Token Caps Studio** at `/admin/ai` and click **`+ Register Provider`**.
2. Place your API secret key in the **API Secret Key** field at the top of the drawer (optional for local Ollama), configure the **HTTP Base URL** and hard **Cutoff Timeout (ms)** (for example `20000` ms or `35000` ms), and click **`🔍 Probe Models`** to replace defaults exclusively with live discovered models.

![Gemini Provider Editor with Top API Key and Probed Models](images/62-ai-provider-gemini-top-key-probe.png)

![Ollama Provider Editor with Live Probed Models and Cutoff Timeout](images/63-ai-provider-ollama-probed-models.png)

### Step 2: Register an Agent Definition (`/admin/agents`)
1. Open **Autonomous Agent Definitions Studio** at `/admin/agents` and click **`+ Register Agent`**.
2. Choose **In-App SDK**, pick your provider (`ollama`, `openai`, or `gemini`), click one of the **Probed Models** quick-pick chips (such as `gemma3:4b` or `gpt-4o-mini`), set the timeout cutoff, and enter your QA rubric in **System Instructions**.

![QA Done Gate Agent Definition with Probed Model Quick-Picks](images/64-agent-qa-done-definition.png)

### Step 3: Attach the Hook to `In Progress -> Done` via `+ Workflow`
1. On the Kanban board, click **`+ Workflow`** on the **`Done`** column header (or open `/projects/KAN/settings/workflows`).
2. Select `From State: In Progress`, `To State: Done`, `Hook Kind: Agent Transition Helper`, your `@qa-done-gate` agent, and `Failure Policy: Fail-Closed`, then click **Attach Hook**.

![Attach Workflow Helper Hook Dialog for In Progress to Done](images/65-workflow-attach-qa-done-gate.png)

---

## In-Transition Gate Ideas Gallery

### Idea 1: Fast 2B/4B Gemma Triage & Auto-Labeler (`Backlog -> Todo`)
Attach a fast local edge model (`gemma4:e2b` or `granite3.3:2b`, `timeout_ms: 15000`) with `allowed_mutable_fields: ["labels", "priority"]` to automatically classify incoming backlog tickets, apply `needs-triage` or component labels, and reject empty one-line placeholders before sprint planning.

### Idea 2: Security & Secret Scan Gate (`Todo -> In Progress`)
Attach an `agent_interceptor` or Tier A Wasm `sync_validator` on `Todo -> In Progress` to verify that work items touching authentication, RBAC, or database migrations include a threat model checklist and zero pasted credentials before engineering begins.

### Idea 3: Automated Definition-of-Done QA Gate (`In Progress -> Done`)
Require completed acceptance criteria and documented unit/QA verification evidence before any card can land in `Done`:
- **Positive Transition (`KAN-1` Approved):** A ticket with checked Acceptance Criteria and documented Verification Proof passes the gate, lands in `Done`, and receives a persisted `## ✅🤖 Workflow Transition Gate Approved` rationale comment.

![Positive Gate Approval Landing Ticket in Done](images/66-qa-gate-positive-approved-done.png)

- **Negative Transition (`KAN-2` Vetoed):** An unverified or impossible ticket (such as `"Build a rocket ship and serve ice cream on Saturn"` with no design doc, no tests, and no proof) is **vetoed** and kept safely in `In Progress` with an itemized `🛑🤖 Gate` rejection comment.

![Negative Gate Veto Blocking Saturn Ice Cream Ticket in In Progress](images/67-qa-gate-negative-saturn-ice-cream-vetoed.png)

---

## Live Walkthrough: Reality-Checker Done Gate with Self-Hosted Ollama (`nemotron-3-super:latest`)

This walkthrough captures an end-to-end verification on a fresh standalone `👍kanban` container backed by a self-hosted **Ollama** server running `nemotron-3-super:latest` (123.6B Q4_K_M reasoning model).

### 1. Register and Probe the Self-Hosted Ollama Provider (`/admin/ai`)
1. Open **AI Providers & Token Caps Studio** (`/admin/ai`) and register an `ollama` provider pointing to your LAN Ollama host (for example `http://192.168.1.101:11434`).
2. Click **`Probe Models`** to verify live connectivity and allowlist `nemotron-3-super:latest`.
3. Set the provider cutoff timeout to at least `60000` ms for large reasoning models (`nemotron-3-super:latest` typically completes a full gate evaluation in `13s` to `25s`).

![Ollama Provider Probed with nemotron-3-super:latest](images/rc-ollama-01-provider-probe.png)

### 2. Define the `reality-checker` Agent (`/admin/agents`)
1. Open **Autonomous Agent Definitions Studio** (`/admin/agents`) and register `@reality-checker` with:
   - **Harness Kind:** `in_app_sdk`
   - **Provider Kind:** `ollama`
   - **Model:** `nemotron-3-super:latest`
   - **Timeout (ms):** `60000` (must stay `<= 60000` ms to match `StructuredRequest.ttft_deadline_ms` validation)
   - **System Instructions:** Default to `"reject"` unless the ticket includes checked-off Definition of Done items, concrete passing unit test and build outputs, and explicit forensic verification proof.

![Reality-Checker Agent Definition using ollama/nemotron-3-super:latest](images/rc-ollama-02-agent-definition.png)

### 3. Attach the Fail-Closed Hook on `In Progress -> Done`
1. In your project's **Workflow Transition Studio** (`/projects/<KEY>/settings/workflows`), attach an `agent_interceptor` hook named `reality-checker-done-gate` targeting `In Progress -> Done` with **Failure Policy: `Fail-Closed`** and agent `@reality-checker`.

![Reality-Checker Workflow Hook Attached to In Progress to Done](images/rc-ollama-03-workflow-hook.png)

### 4. Positive Transition (`RCD-1`: Approved with Comment and Allowed to `Done`)
A work item (`RCD-1: Implement /healthz Readiness Endpoint with Unit Tests`) containing checked-off Definition of Done items, passing `pytest` / `ruff` / `mypy` results, and documented `docs/qa/RCD-1/` proof artifacts is moved from `In Progress` to `Done`:
- The API returns **HTTP 202 Accepted** and dispatches the asynchronous gate to `in_app_sdk (ollama/nemotron-3-super:latest)`.
- Within ~13 seconds, the gate posts a persisted **`## ✅🤖 Workflow Transition Gate Approved`** comment (`All Definition of Done items are completed and forensic verification passes.`) and commits the state transition to **`Done`**.

![Positive Transition Board View Landing RCD-1 in Done](images/rc-ollama-04-positive-done.png)

![Positive Transition Ticket Activity and Approval Comment on RCD-1](images/rc-ollama-05-positive-comment.png)

### 5. Negative Transition (`RCD-2`: Vetoed with Comment and Blocked in `In Progress`)
A work item (`RCD-2: Deploy Quantum Warp Drive to Production`) with unchecked Definition of Done items, missing tests, and no verification proof is moved from `In Progress` to `Done`:
- Within ~22 seconds, `nemotron-3-super:latest` evaluates the spotlighted ticket context and returns a **`reject`** verdict.
- Because the hook is **`Fail-Closed`**, the transition is **blocked** (`RCD-2` remains in **`In Progress`**) and `@realitycheckerqagate` persists a **`🛑🤖 Gate`** rejection comment citing the exact missing criteria (skipped design document, zero unit tests, unrun build/lint checks, and lack of trusted proof).

![Negative Transition Board View Keeping RCD-2 Blocked in In Progress](images/rc-ollama-06-negative-blocked.png)

![Negative Transition Ticket Activity and Rejection Comment on RCD-2](images/rc-ollama-07-negative-comment.png)

