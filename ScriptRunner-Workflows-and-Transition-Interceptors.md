# ScriptRunner Workflows and Transition Interceptors

## Overview

In traditional project management tools, workflow rules are either simple notification triggers or inflexible webhooks that fire only *after* a change has occurred. If an issue is improperly moved to "Done" without meeting code coverage requirements or QA verification, the damage is already done.

👍kanban implements a **ScriptRunner-Style Workflow Engine** with **Pre-Transition Interceptors**. When an operator or agent attempts to move a work item between states (`from_state -> to_state`), the transition is intercepted and evaluated through an ordered pipeline of synchronous validators, field mutators, and asynchronous AI agent gates.

---

## The Transition Interceptor Pipeline

```
[ User or Agent Drags Ticket: In Progress -> Done ]
                        |
                        v
+---------------------------------------------------------------+
|                 Transition Interceptor Engine                 |
+---------------------------------------------------------------+
                        |
                        v (Stage 1: Synchronous Validation)
+---------------------------------------------------------------+
|            Tier A Wasm / Script Validator Hook                |
| - Verifies blocking dependencies are resolved                 |
| - Verifies Definition of Done criteria and PR links           |
| - Decision: PASS or VETO                                      |
+---------------------------------------------------------------+
                        |
                        v (Stage 2: Synchronous Mutation)
+---------------------------------------------------------------+
|              Tier A Field Mutator Hook                        |
| - Automatically sets closed_at timestamp                      |
| - Increments cycle resolution velocity counters               |
+---------------------------------------------------------------+
                        |
                        v (Stage 3: Asynchronous Gate Hold)
+---------------------------------------------------------------+
|              Tier B Async AI Agent Gate                       |
| - Places card in 'pending_agent_gate' hold (⏳🤖)             |
| - Dispatches verification to agent (CLI pipe / runner)        |
| - Agent audits test logs, screenshots, and security gates     |
+---------------------------------------------------------------+
           |                                        |
           v (Vetoed)                               v (Approved)
+----------------------------------+     +----------------------------------+
|          Gate Veto (🛑🤖)        |     |       Gate Approved (✅🤖)       |
| - 240ms spring snap-back to source|     | - Card lands cleanly in Done     |
| - Rejection reason posted to feed|     | - Verified badge recorded        |
+----------------------------------+     +----------------------------------+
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
- Select an existing ticket fixture or enter test values.
- Execute the transition pipeline in a simulated sandbox.
- Inspect execution duration, step timings, and validator pass/fail decisions.
- Export copyable CLI validation snippets (`kanban-agent validate-transition`) for local terminal debugging.

---

## Asynchronous Agent Gate Lifecycle on the Board

When an issue transition requires complex verification (such as forensic QA certification or automated security audits), the transition operates asynchronously without blocking the user interface.

![Async Agent Gate Card States and Snap-Back Lifecycle](images/16-async-agent-gate-states.png)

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
