# Automating Workflows and QA Gates

In most trackers, workflow rules are passive webhooks that fire *after* a card is already moved. If someone drags a half-finished ticket into **Done** with missing tests or broken links, the board already says it is shipped.

👍kanban stops unfinished work *before* it lands in **Done**. When a person or AI agent drags a card across columns (or calls `complete_work` / `transition_ticket`), the server runs fast column rules in milliseconds and dispatches background AI reviewers to inspect a read-only mirror of your Git repository. If anything is missing, the card snaps smoothly back to **In Progress** with an itemized checklist of what to fix.

![Async Agent Gate Card States on the Board](images/16-async-agent-gate-states.png)

![Board Column Showing Pending Agent Gate Hold](images/35-board-pending-gate.png)

- **Pending Hold (`⏳🤖`):** The card displays an amber progress indicator (`pending_agent_gate`) visible to the whole team over WebSockets while the reviewer inspects your code.
- **Veto & 240ms Snap-Back (`🛑🤖`):** If tests, acceptance criteria, or proof are missing, the card springs back to its starting column and posts the exact reasons in the ticket's `🤖 Gates` feed.
- **Approved (`✅🤖`):** Once verified, the card lands cleanly in **Done** with a persisted approval comment.

---

## The Transition Helper Pipeline

Every column transition runs through an ordered pipeline before the state change commits:

```mermaid
flowchart TD
    Drag["User or Agent moves card: In Progress -> Done"] --> HelperEngine["Transition Helper Engine"]
    HelperEngine --> Stage1["Stage 1: Synchronous Validator (Tier A Wasm) - Check blockers, PR links & required fields (<25ms)"]
    Stage1 -->|PASS| Stage2["Stage 2: Synchronous Field Mutator (Tier A) - Auto-apply labels, priority & cycle tags"]
    Stage1 -->|VETO| VetoInstant["Transition Rejected (422 Unprocessable)"]
    Stage2 --> Stage3["Stage 3: Asynchronous AI Gate (Tier B agent_interceptor) - Card holds in pending_agent_gate (⏳🤖) - Inspects read-only Git mirror"]
    Stage3 -->|Approved| Approved["Gate Approved (✅🤖) - Card lands in Done"]
    Stage3 -->|Vetoed| VetoSnap["Gate Veto (🛑🤖) - 240ms spring snap-back to In Progress - Itemized checklist posted"]
```

---

## Helper Architecture

Workflow rules run in two tiers so simple checks stay instant while deep code reviews never freeze the UI:

1. **Tier A (Instant Rules, <25ms):** Sandboxed WebAssembly validators (`sync_validator`) and field mutators (`sync_mutator`) that run synchronously before the move finishes. Use Tier A to block unlinked PRs, enforce required fields, or auto-apply labels.
2. **Tier B (Background AI Reviewers, `agent_interceptor`):** Asynchronous AI gates backed by local CLI harnesses (`agy -p`, `codex exec`), in-app SDK models (OpenAI, Gemini, local Ollama), or remote runners. They read the ticket, inspect the pinned Git commit, and verify Definition-of-Done evidence before approving **Done**.

### Failure Policies

Every rule defines what happens if the validator or AI reviewer errors or hits its timeout:

- **Fail-Closed (`fail_closed`, recommended for QA Gates):** Blocks the move immediately, returns the card to its starting column, and logs the reason in the ticket timeline.
- **Fail-Open (`fail_open_warn`):** Logs a warning to the activity stream and audit ledger while letting the transition succeed. Use only for advisory checks.

---

## Admin Workflow Transition Studio

Configure column rules, timeouts, and repository mirrors visually in **Project Settings > Workflow Automation** (`/projects/<KEY>/settings/workflows`).

![Workflow Transition Studio showing Project Default Gate Timeout and Active Hooks](images/slice5-workflow-studio-desktop-1440x900-light.png)

![Workflow Transition Studio Rules and Order](images/15-workflow-transition-studio.png)

### Studio Capabilities
- **Project Default Gate Timeout:** Set a project-wide deadline (`1,000` to `600,000` ms, up to 10 minutes, with quick presets `60s`, `3m`, `5m`, `10m`) inherited by hooks unless overridden per hook.
- **Transition Rule Cards:** Attach multiple hooks to any column move (such as `* Any State -> Done`, `In Progress -> In Review`, or `In Review -> Done`) and reorder them by dragging.
- **Scoped Field Mutations:** Explicitly check which fields (`labels`, `priority`, `assignees`, `start_date`, `due_date`, `cycle`, or `custom_fields.<slug>`) a mutator is allowed to edit.

![Attach Workflow Helper Hook Dialog](images/slice5-workflow-attach-hook-dialog-desktop-1440x900-light.png)

### Step-by-Step Guide: Attaching Workflow Transition Hooks with Dry-Run

1. **Open Workflow Studio:** Go to `/projects/<PROJECT_KEY>/settings/workflows`.
2. **Pick a Transition Rule:** Locate the rule card for your column move (or click **+ Add Transition Rule**).
3. **Click + Add Hook:** Open the **Attach Workflow Helper Hook** dialog.
4. **Name & Choose Hook Kind:** Enter a Hook Name (for example `reality-checker-done-gate`), choose `sync_validator`, `sync_mutator`, or `agent_interceptor`, and select `fail_closed` or `fail_open_warn`.
5. **Select Wasm Module or AI Agent:** Pick an approved Wasm module or registered Agent Definition. The dialog pulls the agent's timeout (`1,000` to `600,000` ms, up to 10 minutes) and lets you allow specific mutable fields.
6. **Click Attach Hook** to save it to the pipeline.
7. **Test in Dry-Run:** Click **Dry-Run Against Sample Ticket**, pick a sample fixture or live ticket, and click **Run Dry-Run** to inspect hook timings (`1.2ms`, `3.4ms`), logs, and verdicts before enabling it on live sprints.

### The Non-Persistent Dry-Run Drawer

Test workflow rules safely without touching live sprint metrics or mutating database records:

- Run against a synthetic **Sample ticket** or **Pick existing issue**.
- Inspect per-hook execution timings, proposed field mutations, and allowed/vetoed verdicts.
- Copy the generated `uv run kanban-agent validate-transition` CLI command to reproduce or debug locally.

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Project Admin
    participant Studio as Workflow Studio
    participant Drawer as Dry-Run Drawer
    participant Engine as Helper Engine (Sandbox)

    Admin->>Studio: Click "Dry-Run Against Sample Ticket"
    Studio->>Drawer: Open Dry-Run Drawer
    Admin->>Drawer: Click "Run Dry-Run"
    Drawer->>Engine: Run pipeline with dry_run=True
    Engine->>Engine: Hook 1: Wasm validator (1.2ms, Allowed)
    Engine->>Engine: Hook 2: Security validator (3.4ms, Allowed)
    Engine->>Engine: Hook 3: Auto-label mutator (2.1ms, Labels staged)
    Engine-->>Drawer: Return report + copyable CLI command
    Drawer-->>Admin: Show "Transition Allowed: Changes would commit"
```

![Dry-Run Drawer showing Simulation Results and Copyable CLI Command](images/slice5-workflow-dry-run-drawer-desktop-1440x900-light.png)

![Workflow Studio Dry-Run Drawer Simulation](images/50-workflow-studio-dry-run-drawer.png)

---

## Read-Only Bare Git Repository Bindings

AI reviewers need to verify actual code, diffs, and screenshots without risking accidental writes or SSRF leaks. 👍kanban connects your project to a strictly **read-only bare Git mirror** (`:ro bare mirror`) under `KANBAN_REPO_MIRROR_DIR`.

![Bind Git Repository Modal with SSRF Restrictions](images/slice5-workflow-git-repo-bindings-desktop-1440x900-light.png)

![Bind Git Repository (:ro Bare Mirror) Configuration](images/51-workflow-bind-git-repo-modal.png)

### Binding a Repository Mirror
1. Scroll to **Git Repository Bindings** on `/projects/<PROJECT_KEY>/settings/workflows` (or call `POST /api/v1/projects/{project}/repo-bindings`) and click **+ Bind Git Repository**.
2. Enter a **Repository Identifier / Slug** (for example `core-engine`), **Remote Git URL** (`https://...` or `git@...`; private/loopback/metadata IPs are blocked by SSRF rules), **Default Branch / Ref** (`main`), **Access Mode** (`bare_git_tools` or `ro_vfs_mount`), and optional credential (`workspace-pat` or `ssh-key`).
3. Click **Bind Repository**, then click **Refresh Mirror** (`POST /api/v1/repo-bindings/{binding_id}/refresh`) to verify the latest commit SHA.
4. Before every AI gate run, `MirrorManager` refreshes the bare mirror at `<KANBAN_REPO_MIRROR_DIR>/<workspace_id>/<binding_id>.git` with `GIT_CONFIG_NOSYSTEM=1` and `GIT_CONFIG_GLOBAL=/dev/null`, pinning the review to `repo_context.head_commit`.

### Read-Only Inspection & Vision Tools (`InAppSdkHarness`)

When an `agent_interceptor` runs with `bare_git_tools` or `ro_vfs_mount`, it receives 6 read-only `BareGitRepoToolkit` tools pinned to `repo_context.head_commit` (automatically excluding `.env*`, `*.pem`, `*.key`, `.ssh/*`, and `secrets.*`):

| Tool | What It Inspects | Bounds |
| :--- | :--- | :--- |
| `repo_tree` | Directory and file tree (`path`, `max_depth` 1..6, default 3). | Max `1000` entries |
| `repo_read_file` | Line ranges (`start_line`, `end_line`, max 400 lines) of text files and `.svg` XML. | `1 MiB` file max; `32 KiB` (`32,768` bytes) output max |
| `repo_view_image` | Inspect raster screenshots (`.png`, `.jpg`/`.jpeg`, `.webp`) visually as `ChatImage` attachments (rejects `.svg`/HTML). | `2 MiB` file max, `8192x8192` px; max `6` images / `6 MiB` per run |
| `repo_grep` | Literal string search (`pattern` <= 200 chars, optional `path`). | Excludes secret files |
| `repo_git_log` | Commit log leading to pinned commit (`path`, `max_commits` 1..50). | Read-only |
| `repo_git_diff` | Unified diff from `base_ref` to pinned commit. | Secret blocks stripped |

During execution, `InAppSdkHarness` caps tool usage at `MAX_TURNS_LIMIT = 7` turns, `MAX_TOOL_CALLS_LIMIT = 28` calls, and `81,920` bytes (`80 KiB`) total text output, followed by a final verdict turn with tools disabled.

### Clean-Room Evidence Rules & Error vs. Veto Semantics
- **Placeholder Resolution:** `HARDENED_GATE_PREAMBLE` resolves placeholders like `<TICKET_ID>` or `<ISSUE_KEY>` directly to `transition.issue` (for example `docs/qa/<transition.issue>/`).
- **Clean-Room Isolation:** `_load_issue_comments` filters out prior `AGENT` / `SERVICE_PRINCIPAL` comments at the SQL query level (`IssueComment.author_id.not_in(...)`) so the reviewer judges the pinned code rather than old agent chatter.
- **Timeouts & Infrastructure Errors Never Burn Rework Strikes:**
  - `GATE_TIMEOUT` / `TIMED_OUT` records `decision="timed_out"`, `outcome_kind="timeout"`, `system_error=False`, fails closed with a `🛑🤖 Gate` timeout header, and **does not increment `rework_rejection_streak`**.
  - Harness/context errors (`HARNESS_ERROR`, `CONTEXT_BUILD_FAILED`, `ENTITY_LOAD_FAILED`, `HARNESS_UNAVAILABLE`) record `decision="error"`, `outcome_kind="system_error"`, `system_error=True`, post a `⚠️🤖 Gate` warning, fail closed, and **do not increment `rework_rejection_streak`**.
  - Genuine QA rejections (`decision="reject"`) post `🛑🤖 Gate` and increment `rework_rejection_streak` until `max_rework_attempts` (default `3`) pauses agent moves until human reset (`POST /api/v1/issues/{key}/reset-rework-breaker`).

---

## 4-Step Walkthrough: Wiring an AI "Done" Gate

Set up an automated clean-room QA gate over your Git repo in four steps:

1. **Step 1 - Connect an AI Provider (`/admin/ai`):** Register OpenAI, Google Gemini, or local Ollama, click **Probe Models**, and set a cutoff timeout (`1,000` to `600,000` ms; for Ollama, confirm `Context Window (num_ctx)` under Advanced Settings).
2. **Step 2 - Bind a Read-Only Git Mirror (`/projects/<KEY>/settings/workflows`):** Add your repository under **Git Repository Bindings** (`bare_git_tools` or `ro_vfs_mount`) and click **Refresh Mirror**.
3. **Step 3 - Register & Validate Your QA Agent (`/admin/agents`):** Create `@reality-checker` with `in_app_sdk`, select your probed model and `bare_git_tools`, pick read-only MCP tools (`search_tickets`, `read_ticket`, `search_knowledge`, `read_doc`), set `timeout_ms` (default `60,000` ms, up to `600,000` ms), and click **Test Validation**.
4. **Step 4 - Attach `* Any State -> Done` (`+ Workflow` on Done column):** Select `From State: * Any State`, `To State: Done`, `Hook Kind: agent_interceptor`, your `@reality-checker` agent, and `Failure Policy: Fail-Closed`.

![Edit @reality-checker Agent Definition with Probed Models](images/64-agent-qa-done-definition.png)

![Attach Workflow Helper Hook with Fail-Closed Policy and Timeout Presets](images/65-workflow-attach-qa-done-gate.png)

---

## In-Transition Gate Ideas Gallery

### Idea 1: Fast Edge Triage & Auto-Labeler (`Backlog -> Todo`)
Use a fast 2B/4B local model (`gemma4:e2b` or `granite3.3:2b`, `15000` ms timeout) with `allowed_mutable_fields: ["labels", "priority"]` to auto-tag incoming tickets and reject blank placeholders.

### Idea 2: Security Checklist Gate (`Todo -> In Progress`)
Attach a Tier A Wasm `sync_validator` or `agent_interceptor` on `Todo -> In Progress` to ensure auth, RBAC, or migration tickets include a threat checklist and zero pasted credentials before work starts.

### Idea 3: Automated Definition-of-Done QA Gate (`In Progress -> Done`)
Compare what happens on a real board when tickets try to enter **Done**:

- **Approved (`RCD-1`):** Checked acceptance criteria, passing unit tests, and verified coverage earn a persisted approval comment (`## ✅🤖 Workflow Transition Gate Approved`) and land cleanly in **Done**.

![Approved Ticket Landing in Done with Persisted QA Gate Rationale](images/66-qa-gate-positive-approved-done.png)

- **Vetoed (`RCD-2`):** A ticket missing tests or out of scope (such as `"Deploy Saturn Ice Cream Dispenser Microservice"`) is blocked fail-closed in **In Progress** with a clear `🛑🤖 Gate` rejection explaining what failed.

![Vetoed Saturn Ice Cream Ticket Blocked in In Progress](images/67-qa-gate-negative-saturn-ice-cream-vetoed.png)

---

<details>
<summary>Full 7-step walkthrough: Reality-Checker Done Gate with self-hosted Ollama (nemotron-3-super:latest)</summary>

1. **Probe Self-Hosted Ollama (`/admin/ai`):** Register your local or LAN Ollama host (such as `http://127.0.0.1:11434` or `http://ollama.internal:11434`), click **Probe Models**, allowlist `nemotron-3-super:latest`, and set a `60000` ms+ cutoff timeout.

![Step 1: Ollama Provider Probed with nemotron-3-super:latest](images/rc-ollama-01-provider-probe.png)

2. **Define `@reality-checker` (`/admin/agents`):** Select `in_app_sdk`, `ollama`, `nemotron-3-super:latest`, and `60000` ms+ timeout (supported up to `600,000` ms).

![Step 2: Reality-Checker Agent Definition](images/rc-ollama-02-agent-definition.png)

3. **Attach Fail-Closed Hook on `In Progress -> Done` (`/projects/<KEY>/settings/workflows`):** Attach `reality-checker-done-gate` with `Fail-Closed`.

![Step 3: Reality-Checker Hook Attached to In Progress to Done](images/rc-ollama-03-workflow-hook.png)

4. **Positive Run (`RCD-1` Approved to `Done`):** Moving a verified ticket returns HTTP 202, evaluates via `nemotron-3-super:latest`, posts the approval comment, and moves `RCD-1` to **Done**.

![Step 4a: Positive Transition Board View Landing RCD-1 in Done](images/rc-ollama-04-positive-done.png)

![Step 4b: Positive Transition Activity and Approval Comment on RCD-1](images/rc-ollama-05-positive-comment.png)

5. **Negative Run (`RCD-2` Vetoed in `In Progress`):** Moving an unverified ticket fails closed, keeping `RCD-2` in **In Progress** with a persisted rejection comment citing the missing tests and proof.

![Step 5a: Negative Transition Board View Keeping RCD-2 in In Progress](images/rc-ollama-06-negative-blocked.png)

![Step 5b: Negative Transition Rejection Comment on RCD-2](images/rc-ollama-07-negative-comment.png)

</details>
