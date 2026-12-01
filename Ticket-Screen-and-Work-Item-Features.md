# [Informational] Ticket Screen, Peek Drawer, and Work Item Architecture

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

## Fullscreen Issue View and Authoring Studio

When deep architectural work or comprehensive specification reading is required, operators can expand any ticket into the **Fullscreen Issue View** (`/projects/KAN/issues/{id}` or via the expand icon on the drawer header).

```mermaid
flowchart TD
    subgraph FullscreenView["Fullscreen Issue Studio Structure"]
        TopNav["Top Navigation Bar<br/>- Breadcrumb: Workspace / Project / Work Items<br/>- Key: KAN-142 | Copy ID | 🛡️ Access Inspector (Project + 2)<br/>- Subscribe Toggle (🔔) | Deep Link (🔗) | More Actions (...)"]
        
        subgraph EditorColumn["Primary Specification & Activity Area"]
            Title["Issue Title Header with Inline Edit"]
            Desc["Rich Markdown Specification Body<br/>- Canonical CommonMark renderer<br/>- Mermaid diagram inline preview<br/>- Sparkle 320ms FIM ghost-text completion"]
            Toolbar["Rich Markdown Authoring Toolbar<br/>- Bold (B), Italic (I), Code (</>), Link, Image, Table, Mermaid"]
            CommentEditor["Comment Editor Box with Markdown and Mention Support"]
            ActivityTabs["4-Tab Activity Stream<br/>- All | Comments (N) | History | 🤖 Gates (N)"]
        end
        
        subgraph SideRail["Right-Hand Metadata & Custom Fields Rail"]
            StandardFields["Standard Attributes<br/>- State, Priority, Assignees, Reporter<br/>- Start Date, Due Date, Module, Cycle"]
            CustomRail["Custom Fields Rail (Admin-Defined 🧪)<br/>- CVSS Score (Severity Pill e.g. 8.8 High)<br/>- Target Environment, Build Number<br/>- Dynamic reload buttons per field"]
        end
    end
    
    TopNav --> EditorColumn
    EditorColumn --- SideRail
```

![Fullscreen Issue View with Rich Markdown Toolbar and Access Inspector](images/39-fullscreen-issue-view.png)

### Key Fullscreen Features:
1. **Rich Markdown Authoring Toolbar:** One-click formatting tools for bold, italics, inline code, links, quotes, tables, and Mermaid architecture diagrams.
2. **Sparkle 320ms Fill-in-the-Middle (FIM):** Context-aware ghost text completions triggered as you write, dismissible with `Escape` and acceptable with `Tab` or right-click.
3. **Effective Access Inspector (`🛡️`):** Real-time badge computing combined project and issue-level permissions (`Project + 2`), showing inherited roles and explicit principal grants.
4. **4-Tab Activity Stream:** Dedicated tabs for `All`, `Comments`, `History`, and `🤖 Gates` for isolated inspection of human discourse versus autonomous agent evaluations.
5. **Custom Fields Rail:** Identical component and state rendering between peek drawer and fullscreen views, preserving field layout fidelity.

---

## The Complete 17 Enterprise Ticket Features

👍kanban implements the full suite of 17 enterprise work item features (`8a` through `8q`):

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
The activity feed separates human conversation from automated audit logs and AI agent gate reviews (`All`, `Comments`, `History`, `🤖 Gates`):
- **Gate Status Pills (`⏳🤖` / `✅🤖` / `🛑🤖`):** Pending gates display `⏳🤖` with a live countdown timer; approved gates display `✅🤖` with execution latency and a copyable verdict hash; vetoed gates display `🛑🤖`.
- **Gate Transaction Transcripts & Tool-Call Viewer:** Each gate activity row and status pill popover links to the `GateTranscriptModal` (`View transcript (N tools) ->`), which renders the scrubbed agent transcript in plain-text `<pre><code>`, expandable tool-call cards (including read-only repository inspections and `repo_view_image` visual screenshot checks), the `transcript_sha256` digest, and one-click Copy JSON / Copy Markdown actions.

![Activity Stream and Audit History](images/28-activity-stream-audit.png)

### Modules
Work items bind directly to sprint cycles and functional modules with real-time velocity roll-ups:

![Sprint Cycle Planning and Velocity Tracking](images/24-cycles-sprints.png)

![Functional Module Hierarchy and Progress Tracking](images/25-modules-milestones.png)

### Blast Radius Deletion Warning Modal
Two-stage deletion safety calculates the ripple impact across child issues, dependencies, and doc links:

![Delete Blast Radius Warning Modal](images/20-delete-blast-radius.png)

### Auto-Archive
Work items completed past the retention threshold are automatically moved to archive storage.

### Labels
Multi-colored semantic labels support both workspace-level and project-level scopes, with optional mutual exclusion groups enforcing single-selection among conflicting categories.

### CSV and Password-Protected ZIP (AES-256) Import and Export
👍kanban provides bulk data portability with cryptographic export protection and automated schema ingestion:
- **Standard CSV Default Export:** Fast, uncompressed tabular export of issues and metadata adhering to standard RFC 4180 CSV formatting, ideal for spreadsheets and external reporting.
- **AES-256 Password-Protected ZIP Archives:** Encrypted archive exports bundling issues, sub-tasks, and raw attachment files inside a password-protected ZIP container using industry-standard AES-256 encryption.
- **Attachment Bundling:** Complete asset inclusion retaining original filenames, content hashes, and MIME types in a dedicated `attachments/` folder within the encrypted archive.
- **CSV Import Column Mapping:** Interactive import wizard supporting automatic header detection and manual column mapping for titles, descriptions, priorities, states, assignees, and custom field values.

---

## PostgreSQL Issue Copy and Deep Subtree Duplication Procedure

Cloning work items, hierarchical sub-tasks, and attachments is governed by an atomic, security-definer PostgreSQL and service layer workflow (`kanban/services/issue_copy.py` and `p3_08_issue_copy.up.sql`):

1. **Authorization Gate:**
   - Requires `Capability.VIEW` (0x01) on the source issue and `Capability.EDIT` (0x04) on the target project. Missing permissions fail closed with 404 or 403.
2. **Subtree Traversal and Fail-Closed Pruning:**
   - Invokes `issues_get_copy_subtrees(p_root_id uuid)` (`SECURITY DEFINER`, `ltree` depth `<= 6`).
   - Evaluates caller capability on each descendant node (`app_has_object_capability(r.id, 1)`).
   - If an intermediate or leaf sub-issue lacks `VIEW` permission, the function prunes that node and its descendants fail-closed, aggregating pruned counts into `skipped.restricted_sub_issues` without leaking unauthorized metadata.
3. **Safety Caps:**
   - Enforces `MAX_READABLE_ISSUES_LIMIT = 200` to prevent unbounded memory allocation and database timeouts during tree replication.
4. **Agent-Safe Sequence Allocation:**
   - Calls `allocate_issue_sequences(p_project_id, p_count, false)` (`p4_24_agent_safe_sequences.up.sql`) to allocate contiguous sequence numbers atomically.
   - Any skipped sequences are recorded with an immutable `SEQUENCE_SKIPPED` ledger event.
5. **Atomic Savepoint Registration:**
   - Executes inside an atomic nested transaction (`session.begin_nested()`).
   - Cloned issues and sub-issues invoke `register_object(CAST('issue' AS object_kind), ...)` to bind spine records.
   - Copies attachments when requested (`include_attachments=true`), links relates-to edges (`link_as_relates_to=true`), and emits `ISSUE_CREATED` and `ISSUE_COPIED` activity records.
