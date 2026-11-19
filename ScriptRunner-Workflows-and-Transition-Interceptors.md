# ScriptRunner Workflows and Transition Interceptors

## Overview

In traditional project management tools, workflow rules are either simple notification triggers or inflexible webhooks that fire only *after* a change has occurred. If an issue is improperly moved to "Done" without meeting code coverage requirements or QA verification, the damage is already done.

👍kanban implements a **ScriptRunner-Style Workflow Engine** with **Pre-Transition Interceptors**. When an operator or agent attempts to move a work item between states (`from_state -> to_state`), the transition is intercepted and evaluated through an ordered pipeline of synchronous validators, field mutators, and asynchronous AI agent gates.

---

## The Transition Interceptor Pipeline

```mermaid
flowchart TD
    Drag["User / Agent moves card: In Progress -> Done"] --> Interceptor["Transition Interceptor Engine"]
    Interceptor --> Stage1["Stage 1: Synchronous Validator (Tier A Wasm)<br/>- Verify blockers resolved<br/>- Verify Definition of Done criteria & PR links"]
    Stage1 -->|PASS| Stage2["Stage 2: Synchronous Field Mutator (Tier A)<br/>- Auto-set closed_at timestamp<br/>- Update cycle velocity counters"]
    Stage1 -->|VETO| VetoInstant["Transition Rejected (422 Unprocessable)"]
    Stage2 --> Stage3["Stage 3: Asynchronous Gate Hold (Tier B Async Agent)<br/>- Card enters pending_agent_gate hold (⏳🤖)<br/>- Dispatches forensic audit to agent"]
    Stage3 -->|Approved| Approved["Gate Approved (✅🤖)<br/>Card lands cleanly in Done column"]
    Stage3 -->|Vetoed| VetoSnap["Gate Veto (🛑🤖)<br/>240ms spring snap-back to In Progress<br/>Itemized rejection posted to activity feed"]
```

---

## Admin Workflow Transition Studio

Project Administrators configure transition pipelines through the visual studio at `/projects/KAN/settings/workflows`.

![Workflow Transition Studio and Dry-Run Drawer](images/15-workflow-transition-studio.png)

### Studio Capabilities
- **State Transition Matrix:** Select any valid transition path (e.g. `In Progress -> In Review`, `In Review -> Done`).
- **Pipeline Reordering:** Drag to reorder validators and mutators in the execution chain.
- **Mutable Field Checkboxes:** Explicitly define which fields the interceptor is permitted to modify, enforcing least-privilege mutation boundaries.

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
    participant Engine as Interceptor Engine (Sandbox)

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

![Workflow Studio Dry-Run Drawer Simulation](images/50-workflow-studio-dry-run-drawer.png)

---

## Read-Only Bare Git Repository Bindings

Autonomous agents evaluating transition gates often require access to source code, diff trees, and commit histories. To satisfy this requirement securely without risking repository corruption:
- Administrators can bind local bare Git mirrors directly to a project through the **Git Repository Bindings** dialog.
- The volume mount is strictly enforced as read-only (`:ro bare mirror`).
- Agents can run `git diff`, `git log`, and code analysis against the mirror, but all write attempts fail at the OS kernel boundary.

![Git Repository Bindings Modal](images/51-workflow-bind-git-repo-modal.png)

---

## Asynchronous Agent Gate Lifecycle on the Board

When an issue transition requires complex verification (such as forensic QA certification or automated security audits), the transition operates asynchronously without blocking the user interface.

```mermaid
stateDiagram-v2
    [*] --> InProgress
    InProgress --> PendingGate: Move to Done (Trigger Interceptor)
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
