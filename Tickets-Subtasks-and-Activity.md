# Tickets, Sub-Tasks, Collaborators, and Activity History

Capture new tasks from any screen with `C`, inspect full specs in a wide slide-over drawer without losing your spot on the board, assign people, teams, or AI agents, and keep human comments cleanly separated from audit logs and automated QA checks.

## Overview

In legacy trackers, opening a ticket often throws away your board scroll position or buries comments beneath dozens of automated field-change lines. 👍kanban keeps your board mounted behind a wide slide-over ticket preview, supports full-page distraction-free editing when you need it, and organizes conversations, edit history, and AI review gates into dedicated tabs.

---

## Quick-Create Work Item Modal (`C`)

Press `C` anywhere in 👍kanban (outside text fields) or click `+ New Issue` in the top bar to open the Quick-Create modal.

![Quick-Create Work Item Modal](images/08-quick-create-modal.png)

### How Quick-Create Works

- **Fast Capture:** Enter a **Summary**, optional **Description (Markdown)**, **State**, **Priority**, and any project-required custom fields.
- **Keep Work-in-Progress Drafts (`✍️ Keep work-in-progress`):** Check this box to save an unfinished ticket locally to **Drafts** (`/drafts`) instead of publishing it to the board. Your draft survives navigation and browser restarts until you are ready to publish it.
- **Progressive Advanced Properties:** Expand **Advanced Properties** inside the modal when you want to set a **Module**, **Due Date**, **Parent Issue** (such as `KAN-100`), or optional custom fields.
- **Stay in Flow After Creation:** Once saved, choose **View Issue** to open the new ticket immediately, **Create Another** to log the next item in a batch, or **Done** to return straight to what you were doing. Press `Escape` anytime to close the modal.

---

## Slide-Over Preview Drawer vs Fullscreen View

Clicking any card or list row opens the ticket in a wide slide-over drawer right over your board (`?peek=KAN-1`), while keeping the underlying board live and preserving your exact scroll position.

![Slide-Over Ticket Preview Drawer](images/09-ticket-peek-drawer.png)

```mermaid
flowchart TD
    subgraph PreviewDrawer["Slide-Over Ticket Drawer (?peek=KEY)"]
        Header["Header: Priority, State, Key/Link Copy, Access Badge, Subscribe, Links, Menu"]
        subgraph Body["Main Spec & Collaboration"]
            Spec["Markdown Editor: Live Mermaid Zoom & Inline AI Ghost Text (Tab)"]
            Sub["Sub-Issues & Linked Docs"]
            Feed["4-Tab Activity Feed: All, Comments, History, Gates"]
        end
        subgraph Rail["Right Properties Rail"]
            Core["State, Priority, Assignees (Users, Groups, Agents)"]
            Plan["Start/Due Dates, Modules, Cycle, Parent, Labels"]
            Custom["Custom & Computed Fields"]
        end
    end
    Header --> Body
    Body --- Rail
```

### The 960px Ticket Peek Drawer (`?peek=`)

- **Shareable URLs:** Opening a drawer updates the URL to `?peek=KAN-12`. Reloading the browser or pasting the link to a teammate reopens the exact same ticket on top of the board.
- **Zero-Wait Return:** Close the drawer with `Escape` or the `→` button and you land back on the exact card and scroll position you left.
- **One-Key Fullscreen Toggle (`Cmd+Shift+F` / `Ctrl+Shift+F`):** Need more space for long technical specs, wide tables, or code reviews? Press `Cmd+Shift+F` (`Ctrl+Shift+F` on Windows/Linux) or click the expand icon (`↗`) in the header to switch into the full-page view, and press it again (or `Escape`) to drop back to the slide-over drawer.

![Fullscreen Issue View showing the 4-Tab Activity Feed, Comment Composer, and Custom Fields Rail](images/39-fullscreen-issue-view.png)

### Inline Markdown, Mermaid, and AI Completion

- **Portable Markdown:** Descriptions and comments store standard UTF-8 Markdown. If you paste formatted text from a web page or doc, 👍kanban converts it to clean Markdown automatically while stripping hidden DOM clutter (`Cmd/Ctrl+Z` once reverts the paste to plain text).
- **Live Mermaid Diagrams:** Sequence diagrams and flowcharts render inline with interactive zoom (`-`, `100%`, `+`), theme toggle, copy, and expand controls.
- **Inline AI Ghost Text (`✨`):** Pause typing for a moment inside the editor and subtle ghost text suggests the next phrase. Press `Tab` or right-click to accept, or keep typing / press `Esc` to dismiss.

---

## Sub-Tasks, Blockers, and Linked Docs

Break large deliverables into trackable child tasks and map dependencies across tickets and project docs without leaving the header bar.

![Ticket Links Popover showing Outbound BLOCKS Dependencies, Copy URL, and Markdown Citation](images/19-link-graph-popover.png)

- **Parent and Sub-Tasks:** Attach a parent ticket from the right-hand **Parent** field (`+ Add Parent`) or create nested sub-issues (`🔒` badge on parent relationships). Circular parent links are automatically blocked.
- **Typed Relationships (`🔗`):** Click the link icon in the ticket header to view **Outbound Links** and **Inbound Links** (`BLOCKS`, `BLOCKED_BY`, `RELATES_TO`, `DUPLICATES`, and linked docs) or add a new link by typing a target key.
- **Quick Markdown Citation (`Cmd+Shift+C` / `Ctrl+Shift+C`):** Click `Copy [KEY](https://...) (Cmd+Shift+C)` inside the link popover, or press `Cmd/Ctrl+Shift+C` while viewing a ticket, to copy a ready-to-paste Markdown link straight to your clipboard.

---

## Assignees and "Who Can See This?" Access Inspector

👍kanban lets you assign **human teammates**, **user groups**, **autonomous AI agents** (`🤖`), or even **external free-text labels** (`🏷️`, such as a vendor name, which intentionally grants zero login access and sends zero notifications).

![Access Visibility Inspector Popover](images/17-access-visibility-inspector.png)

Click the **`🛡️` Access badge** in the ticket header (for example, `🛡️ Project` or `🛡️ Project + 2`) to open the **Effective Access** inspector and answer "Who can see this ticket?" in one glance:
- **Inherited Scope:** Shows which project and workspace the ticket inherits its baseline permissions from.
- **Users and Groups:** Lists everyone with `Admin`, `Edit`, `Comment`, or `View` rights, along with why they have access (`[Project Owner]`, `[Project Role]`, or `[Direct Share]`).
- **Agents and Workflow Runners (`🤖`):** Displays active AI agents with access to the ticket alongside an instant **`[Kill Switch]`** button to revoke an agent's access immediately if needed.
- **Restricted Overrides (`🔒`):** Highlights any explicit `DENY` overrides where someone's access was restricted below the project baseline.

---

## The Complete 17 Enterprise Ticket Features

Every work item in 👍kanban includes these 17 built-in capabilities out of the box:

| # | Feature | What It Does |
| :---: | :--- | :--- |
| **1** | **Title and Markdown Spec** | Clean UTF-8 Markdown editor with tables, task lists, Mermaid diagrams, and inline AI autocomplete. |
| **2** | **Workflow State Selector** | Transitions validated instantly by column rules and background QA gates. |
| **3** | **Priority Tiering** | Clear visual tiers (`Urgent`, `High`, `Medium`, `Low`, `None`) with custom project slugs and colors. |
| **4** | **Flexible Assignees** | Assign individuals, user groups, AI agents (`🤖`), or free-text external labels (`🏷️`). |
| **5** | **Created-By Audit Stamp** | Preserves the original reporter (`🔄` if reassigned by an admin) and creation timestamp. |
| **6** | **Start and Due Dates** | Date pickers with overdue highlights (automatically cleared once completed or cancelled) and calendar/timeline sync. |
| **7** | **Cycle (Sprint) Binding** | Assign tickets to active or upcoming sprints with automatic unfinished-work rollover. |
| **8** | **Module Grouping** | Tie work items to multi-sprint feature modules and launches. |
| **9** | **Parent Hierarchy (`🔒`)** | Nest child tasks under parent tickets with cycle detection. |
| **10** | **Sub-Issue Decomposition** | Track child sub-tasks and Markdown checklists with roll-up progress. |
| **11** | **Labels and Exclusive Groups** | Color-coded workspace and project tags, including mutually exclusive label categories. |
| **12** | **Watchers (`🔔`)** | Subscribe or unsubscribe to notifications on comments, edits, and gate verdicts. |
| **13** | **Deep Links (`🔗`)** | Copy canonical URLs, Markdown links (`Cmd/Ctrl+Shift+C`), or direct `#comment-...` links. |
| **14** | **Access Inspector (`🛡️`)** | Live breakdown of every user, group, agent, and deny rule that applies to the ticket. |
| **15** | **Custom and Computed Fields (`🧪`)** | Admin-defined dropdowns, dates, numbers, and auto-calculated formulas in the right rail. |
| **16** | **4-Tab Activity Stream** | Separate `All`, `Comments`, `History`, and `🤖 Gates` feeds so discussions never get buried. |
| **17** | **Safe Delete Impact Preview** | Shows affected sub-issues, links, comments, and attachments before moving an item to 30-day trash. |

---

## Noise-Free Activity Feed and Pending AI Gates

Scroll below the ticket description to follow discussions, field edits, and automated QA checks without digging through noisy logs.

![4-Tab Activity Stream and Comments](images/28-activity-stream-audit.png)

### 4-Tab Activity Feed and Audit History

- **`All`:** Combined chronological stream of comments, key edits, and gate verdicts.
- **`Comments`:** Human and agent discussion with `@mentions`, emoji reactions, threaded replies, Markdown formatting toolbar, and `Cmd+Enter` / `Ctrl+Enter` quick submit. Click `#` on any comment to copy or jump to its direct anchor.
- **`History`:** Tamper-evident record of state changes, assignee updates, priority edits, and label changes.
- **`🤖 Gates`:** Dedicated view of automated transition checks and AI code/QA reviews.

![Board Card with Pending AI Gate](images/35-board-pending-gate.png)

- **Gate Status Badges:** Pending checks show `⏳🤖` with a live timer (on both the ticket and the board card), approved gates show `✅🤖` with latency and verdict digest, and rejected transitions show `🛑🤖` and bounce the card back to its previous column.
- **Full Tool Transcript Viewer:** Click `View transcript (N tools) ->` on any gate row to inspect the scrubbed prompt, every read-only repository tool call or screenshot check the reviewer ran, and copy the JSON or Markdown report.

---

## Planning Fields, Auto-Archive, and Labels

### Modules

Group related tickets across multiple sprints under functional Modules (such as *Zero-Trust Identity* or *Mobile Offline Sync*). Projects can turn Modules on or off and set default modules for new tickets under **Project Settings -> Standard -> General**. See [Sprints (Cycles), Milestones (Modules), and Roadmaps](Cycles-Sprints-and-Modules) for the full guide.

### Auto-Archive

Keep active backlogs clean by configuring **Auto-Archive** in Project Settings: completed tickets past your chosen retention window automatically move to archive storage while remaining searchable. In the Bulk Action Bar, `Archive` is enabled specifically when every selected item is in a `Completed` or `Cancelled` state.

### Labels

Apply multiple color-coded labels from the right properties rail or bulk toolbar. Project admins can also group labels into **mutually exclusive groups** (for example, `size:S`, `size:M`, `size:L`) so applying one automatically replaces the others in that group.

---

## Cloning, Safe Delete, and Export

Open the `...` overflow menu in the ticket header to duplicate or delete a ticket, or use the `Display` menu on any project view for bulk CSV and encrypted ZIP import/export.

### PostgreSQL Issue Copy and Deep Subtree Duplication Procedure

Choose **Make a Copy** from the `...` overflow menu to clone a ticket cleanly:
- **Summary Preview:** New copies are prefixed with `[Copy] ` (truncated safely at 500 characters).
- **Granular Checkboxes (all off by default):** Choose whether to **Include sub-issues**, **Include attachments**, or **Link as RELATES_TO** back to the original ticket.
- **Permission-Safe Subtree Cloning:** If you include sub-issues, any child ticket you do not have permission to view is automatically skipped fail-closed (`N restricted sub-issue(s) skipped`) without leaking its title or contents. Up to 200 items can be cloned in one operation.
- **Agent-Safe Sequence Numbers:** When enabled on the project, newly allocated ticket numbers automatically skip distracting numbers (`13`, `69`, `88`, `404`, `420`, `666`, `1337`, `1488`) so coding agents never confuse a ticket number like `#404` with an HTTP error.

### Blast Radius Deletion Warning Modal

Deleting a ticket never catches your team off guard. Clicking **Delete** opens a two-step **Move `<KEY>` to Trash?** confirmation modal that computes the exact impact first:

![Delete Blast Radius Warning Modal](images/20-delete-blast-radius.png)

- **Impact Summary:** Displays exact counts of **sub-issues unparented**, **inbound links (`object_links`) flagged**, **outbound links**, **comments**, and **attachments**.
- **Stale-Preview Protection:** If another teammate adds a comment or links a sub-issue while the modal is open (`BLAST_RADIUS_CHANGED`), 👍kanban blocks the delete and refreshes the updated counts for you to review before confirming.
- **30-Day Soft Trash:** Deleted items move to **Project Settings -> Advanced -> Trash & Retention** (default 30 days) where admins can restore them in one click before permanent purge.

### CSV and Password-Protected ZIP (AES-256) Import and Export

Click **Display** on any project view to export or bulk-import work items:
- **CSV (`.csv`):** Fast RFC 4180 spreadsheet export reflecting your current search query and active filters (or selected issues).
- **Password-Protected ZIP (AES-256):** Bundles exported ticket CSV data together with original attachments in an `attachments/` folder inside an encrypted AES-256 ZIP archive (enforces a minimum 12-character password).
- **Dry-Run CSV / ZIP Import:** Download a ready-to-fill CSV template, drop your file (and password if encrypted), inspect the **Dry-Run preview diff table** showing every create, update, and validation error by row number, and commit atomically once clean.
