# Ticket Screen, Peek Drawer, and Work Item Architecture

## Overview

The ticket screen is the central operating surface for software engineering teams. 👍kanban competes globally against Jira, Vibe Kanban, and legacy commercial trackers while eliminating context-switching friction through its high-performance **960px Ticket Peek Drawer** and keyboard-driven **Quick-Create Modal**.

---

## Quick-Create Work Item Modal (`C`)

Engineers can capture issues rapidly from any screen in the application by pressing the keyboard shortcut `C` or clicking `+ New Work Item`.

![Quick-Create Work Item Modal](images/08-quick-create-modal.png)

### Key Capabilities of Quick-Create

- **Keyboard Shortcut Driven:** Press `C` anywhere to open, `Escape` to dismiss, or `Ctrl+Enter` (`Cmd+Enter`) to submit.
- **Draft Persistence (`✍️ Keep work-in-progress`):** Enabling the draft toggle preserves partial ticket text across navigation and browser restarts using local storage, preventing work loss.
- **Inline Property Setting:** Assign status, priority, cycle, module, and assignees directly in the modal without secondary configuration.

---

## The 960px Ticket Peek Drawer (`?peek=`)

Clicking any card on the board or list opens the ticket in an expansive 960px side drawer while keeping the underlying board mounted and visible.

![Ticket Peek Drawer with 17 Features](images/09-ticket-peek-drawer.png)

```mermaid
flowchart TD
    subgraph DrawerLayout["960px Ticket Peek Drawer Structure"]
        Header["Header Bar<br/>- Identifier (🏷️) & Title<br/>- Subscribe (🔔), Copy Link (🔗)<br/>- Access Pill (🛡️), Fullscreen Toggle"]
        
        subgraph MainContent["Main Content Area"]
            Editor["ProseMirror Editor<br/>- Canonical UTF-8 Markdown<br/>- Sparkle FIM Completion (✨)<br/>- Live Mermaid & Media Rendering"]
            Subtasks["Sub-Issues & Checklists<br/>- Drag-and-drop reordering<br/>- Blocker resolution tracking"]
            Activity["4-Tab Activity Stream<br/>- All, Comments, History, 🤖 Gates"]
        end
        
        subgraph PropertiesRail["Right-Hand Properties Rail"]
            StateProp["State & Workflow Transitions"]
            PriorityProp["Priority Tiering (Urgent..None)"]
            AssigneeProp["Assignees (Users, Groups, Agents)"]
            CycleProp["Cycle (Sprint) & Module Binding"]
            DatesProp["Start & Due Date Pickers"]
            CustomFields["Custom Scripted Fields (🧪)"]
            BlastRadius["Destructive Action Controls"]
        end
    end
    
    Header --> MainContent
    MainContent --- PropertiesRail
```

### Zero-Remount Architecture

- **URL Synchronization:** Drawer state is synchronized with the URL (`/projects/KAN/issues?peek=KAN-12`). Refreshing or sharing the URL opens the exact drawer context.
- **Background Preservation:** The underlying board does not unmount or reload. Users can interact with the drawer and return to their exact scroll position with zero latency.
- **One-Click Fullscreen:** Operators can expand the drawer into a full-width page view for deep specification reading and back again seamlessly.

---

## The Complete 17 Enterprise Ticket Features

👍kanban implements the full suite of 17 enterprise work item features (`#8a` through `#8q`):

| # | Feature Identifier | Implementation Details |
| :--- | :--- | :--- |
| **1** | **Title & Canonical Description** | Rich Markdown editor supporting code blocks, tables, task lists, and Sparkle AI completion. |
| **2** | **State Transition Selector** | Workflow-aware selector with synchronous Wasm validation and async AI gate interception. |
| **3** | **Corporate Priority Tiering** | High-contrast visual badges: `Urgent` (red), `High` (orange), `Medium` (yellow), `Low` (blue), `None`. |
| **4** | **Hybrid Assignees (`🏷️`)** | Seamless assignment across individual human users, user groups, and autonomous agent service principals. |
| **5** | **Created-by Reporter Badge (`🔄`)** | Immutable audit stamp recording the original creator and creation timestamp. |
| **6** | **Dates & Scheduling** | Start date and Target delivery date pickers with automatic overdue highlighting and calendar sync. |
| **7** | **Cycle (Sprint) Binding** | Direct assignment to active, upcoming, or backlog sprint cycles with automatic rollover. |
| **8** | **Module Binding** | Grouping under functional modules with live roll-up progress bars and completion percentages. |
| **9** | **Parent Hierarchy (`🔒`)** | Parent-child relationship binding with automated circular dependency rejection. |
| **10** | **Sub-Issue Decomposition** | Nested sub-task checklist with drag reordering and progress tracking indicators. |
| **11** | **Labels & Tagging** | Multi-colored semantic labels with workspace-level and project-level scopes. |
| **12** | **Subscription Notifications (`🔔`)** | Watcher toggle delivering notifications on comments, state changes, and gate approvals. |
| **13** | **Copy Link & Deep Linking (`🔗`)** | Generates canonical deep links directly to ticket headers or individual comments. |
| **14** | **Explicit Sharing Pill (`🛡️`)** | Visual indicator displaying the Access Manifest (principals, roles, and effective ACL masks). |
| **15** | **Custom Scripted Fields (`🧪`)** | Dynamic fields computed by sandboxed Wasmtime/nsjail scripts with execution badges. |
| **16** | **4-Tab Activity Feed** | Tabbed stream: `All`, `Comments` (with Markdown & mentions), `History` (audit trail), `🤖 Gates` (agent reviews). |
| **17** | **Destructive Action Safety** | 2-stage blast-radius preview modal detailing affected children and links before archive or deletion. |

---

## Detailed Visual Inspection of Ticket Features

### 4-Tab Activity Feed and Audit History
The activity feed separates human conversation from automated audit logs and AI agent gate reviews:

![Activity Stream and Audit History](images/28-activity-stream-audit.png)

### Sprints, Cycles, and Functional Modules
Work items bind directly to sprint cycles and functional modules with real-time velocity roll-ups:

![Sprint Cycle Planning and Velocity Tracking](images/24-cycles-sprints.png)

![Functional Module Hierarchy and Progress Tracking](images/25-modules-milestones.png)

### Blast Radius Deletion Warning Modal
Two-stage deletion safety calculates the ripple impact across child issues, dependencies, and doc links:

![Delete Blast Radius Warning Modal](images/20-delete-blast-radius.png)
