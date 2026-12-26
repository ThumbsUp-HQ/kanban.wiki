# Kanban Boards, 5 Project Views, and Swimlanes

Move cards across columns with instant feedback, slice busy boards into horizontal swimlanes, and switch the exact same backlog across **Board**, **List**, **Table**, **Calendar**, and **Timeline** views in one click.

If you have used Jira, Linear, or Trello, you already know how frustrating it feels to wait for page reloads when switching views or dragging tasks between columns. In 👍kanban, every layout reads from the same live project backlog and updates immediately in your browser while syncing in the background.

---

## Board Tour: Light, Dark, and Tablet

The **Board** view gives your team a fast visual pipeline organized by workflow stage (`Backlog`, `Todo`, `In Progress`, `In Review`, `Done`, and `Cancelled`).

![Kanban Board View in Light Theme](images/06-board-view.png)

![Kanban Board View in Dark Theme](images/22-dark-theme-board.png)

### Working on the Board

- **Instant Drag-and-Drop:** Grab any card and drop it into a new column or rank position. The card moves immediately in the UI while 👍kanban validates the transition and syncs it to everyone else viewing the board.
- **Quick-Move and Touch Controls:** On tablets and phones (or when you prefer clicking over dragging), every card includes a `⇄ <State>` quick-move button and a touch reorder (`⇅`) popover so you can move cards between columns or jump to the top or bottom of a lane without dragging.
- **Keyboard Movement:** Focus any card and press `Enter` or `Space` to open its preview drawer (press `Enter` or `Space` again on the active card to close it), or use `Alt+ArrowUp`, `Alt+ArrowDown`, `Alt+ArrowLeft`, and `Alt+ArrowRight` to move the card across positions and columns.
- **Hover Status Badges:** Small emoji pills on each card stay compact while still giving full context when you hover or focus them:

| Badge | Meaning | What Hovering Reveals |
| :---: | :--- | :--- |
| `🔥` `⚡` `🔹` `🔽` | Priority | Priority tier (`Urgent`, `High`, `Medium`, `Low`), sort weight, and SLA target (press `P` to change) |
| `⏳🤖` | Gate Pending | Active workflow check or AI reviewer currently running, with live elapsed time |
| `✅🤖` | Gate Approved | Passing check or AI review, latency in ms, and verification hash |
| `🛑🤖` | Gate Vetoed | Rejected transition with reason preview and jump link to the Activity tab |
| `🛡️` | Access Scope | Summary of who can see the item (Users, Groups, Agents, and Deny rules) |
| `🧪` | Computed Field | Live custom field value and execution status |
| `🔒` | Restricted Access | Private visibility override or explicit deny rule |
| `🕸️⚠️` | Broken Link | Flagged dependency or severed cross-project reference |

### Tablet and Narrow-Screen Layout

On tablets and smaller laptop windows, the left sidebar tucks behind the menu button and the layout tabs (`Issues`, `Board`, `Table`, `Calendar`, `Timeline`) collapse into a single `Layout: Board` dropdown so your cards keep plenty of room.

![Responsive Tablet Kanban Board](images/30-responsive-tablet-layout.png)

---

## Filtering and 2D Horizontal Swimlanes

Busy sprint boards get noisy fast when bugs, features, and urgent escalations all sit in one tall stack. 👍kanban lets you filter down to what matters and split the board horizontally into **2D swimlanes**.

![Filter Bar and 2D Horizontal Swimlanes](images/29-filter-and-2d-swimlanes.png)

### Search, Basic vs Query Mode, and State Filters

- **Search Bar (`Basic` / `Query`):** Type keywords or issue keys (`KAN-4`) in `Basic` mode, or flip to `Query` mode for structured filter predicates.
- **States Dropdown (`States: Actionable (4)`):** By default, completed and cancelled items stay tucked out of sight so your active board stays focused. Open the `States` menu anytime to toggle individual stages or switch to `All`.
- **Facet Filter Menu (`Filter /`):** Press `/` anywhere on the board to filter by **State**, **Priority**, **Assignee**, **Label**, **Cycle**, **Module**, **Due Date**, or **Gate Status**. Active filters appear as removable chips (`Priority: 🔥 Urgent ×`) with a `Clear all` button.

### Slicing Columns with `Group` and `Sub-group`

1. Use **Group** to pick what forms your vertical columns (defaults to `State`; also supports `Priority`, `Assignee`, `Cycle`, `Module`, `Label`, or `None`).
2. Use **Sub-group** to split those columns into collapsible horizontal swimlanes (for example, `Group: State` + `Sub-group: Priority` or `Sub-group: Assignee`).
3. Collapse any swimlane row (`▼ Urgent 🔥 3`) to focus on the tier you are triaging right now.

---

## 5 Built-In Project Views

Click the layout tabs in the top bar (`Issues`, `Board`, `Table`, `Calendar`, `Timeline`) or press `Cmd+K` / `Ctrl+K` to flip the exact same filtered set of tickets across five views without losing your place. Each layout updates the `?layout=` URL parameter so you can bookmark or share any view directly.

```mermaid
flowchart TD
    Backlog["Project Backlog & Active Filters"] --> Views["5 Project Views (?layout=)"]
    Views --> Board["Board (?layout=board): Drag-and-drop columns & 2D swimlanes"]
    Views --> List["List (?layout=list): 2-pane split with live ticket preview"]
    Views --> Table["Table (?layout=table): Spreadsheet grid & inline cell editing"]
    Views --> Calendar["Calendar (?layout=calendar): 2-week schedule grid & date drag"]
    Views --> Timeline["Timeline (?layout=timeline): Gantt bars, milestones & BLOCKS arrows"]
```

### Board View (`?layout=board`)

Interactive Kanban columns with instant drag-and-drop, Soft/Hard WIP limit indicators (`(WIP 6)`), 2D swimlanes, and quick-create footers (`+ New work item`) at the bottom of each column.

### List View (`?layout=list`)

Built for fast backlog grooming and daily triage:
- **Left Master Rail:** Compact two-line ticket rows with `Order by` sorting (`Updated`, `Created`, `Priority`, `State`, `Key`, `Due Date`, or `Rank`), refresh button, and a draggable split-pane divider.
- **Right Live Detail Pane:** Selecting any row (`J`/`K` or `ArrowUp`/`ArrowDown` or click) loads the full ticket immediately on the right without leaving the list.

### Table View (`?layout=table`)

A high-density spreadsheet grid for bulk editing, sorting, and scanning dozens of fields side by side. See [Inline Spreadsheet Editing in Table View](#inline-spreadsheet-editing-in-table-view) below for column customization and inline dropdowns.

#### Table View and Column Customization

Click the `Columns` button (showing `Columns (9/13)` by default, `8/13` when customized as shown below, or `8/12` when Modules are turned off) in the top-right corner of the Table view to show, hide, or reorder columns per project. `Key` and `Summary` stay pinned at the left so you never lose track of which ticket you are editing; optional columns include `State`, `Priority`, `Assignees`, `Labels`, `Cycle`, `Modules`, `Start date`, `Due date`, `Updated`, `Created by`, and `Access`.

### Calendar View (`?layout=calendar`)

A clean two-week scheduling grid anchored to `Today`, with `Prev` and `Next` navigation and an `Unscheduled` tray for tickets missing a due date.

![Calendar View Two-Week Schedule Grid](images/07-list-table-calendar-timeline.png)

- **Drag to Reschedule:** Drag any ticket pill onto a new day cell to update its due date (if the item also has a start date, the duration shifts with it).
- **Keyboard Rescheduling:** Focus a ticket pill on the Calendar and press `Alt+ArrowLeft` / `Alt+ArrowRight` to shift by 1 day, or `Alt+ArrowUp` / `Alt+ArrowDown` to shift by 7 days.

### Timeline View (`?layout=timeline`)

A Gantt-style schedule canvas with zoom scales, clickable empty tracks, and live dependency arrows. See [Timeline View and Blocker Dependency Arrows](#timeline-view-and-blocker-dependency-arrows) below.

---

## Inline Spreadsheet Editing in Table View

When you need to update ten tickets before standup, clicking into each card one by one is slow. **Table View** turns your backlog into an editable spreadsheet.

![Table View Inline Cell Editing](images/37-table-inline-editing.png)

- **Edit Cells in Place:** Click any **State**, **Priority**, **Cycle**, **Start date**, or **Due date** cell to change it immediately with an inline dropdown or picker. If a workflow rule or WIP limit rejects a state change, the cell rolls back cleanly and displays an error toast.
- **Multi-Row Selection and Bulk Actions:** Use row checkboxes, or navigate with `J`/`K` and press `X` (or `Shift+X` for a range, up to 100 items) to open the bottom **Bulk Action Bar** for batch updates to `State`, `Priority`, `Assignees`, `Labels`, `Cycle`, `Module`, `Archive`, or `Delete`.
- **Sortable Column Headers:** Sort by `Key`, `Summary`, `State`, `Priority`, `Start date`, `Due date`, `Updated`, or `Created by` with one click.

---

## Timeline View and Blocker Dependency Arrows

Switch to **Timeline** (`?layout=timeline`) to spot schedule overlaps, single-day milestones, and upstream blockers across your release window.

![Timeline View with BLOCKS Dependency Arrows](images/38-timeline-blocks-arrows.png)

- **Zoom and Navigation:** Switch between **Day**, **Week**, and **Quarter** scales, jump with `Prev` / `Next`, or click **Today** to center the timeline on the current date.
- **Drag and Resize Bars:** Drag a bar horizontally to shift both start and due dates, or drag its left or right handle to adjust start or due dates independently. Focus a bar and press `ArrowLeft`/`ArrowRight` to shift dates by 1 day, or `Shift+ArrowLeft`/`Shift+ArrowRight` to resize the due date.
- **Schedule Unscheduled Tickets:** Empty tracks display `Click track to schedule`. Click anywhere on the track (or focus it and press `Enter` / `Space`) to assign an initial date.
- **Blocker Dependency Arrows (`Show BLOCKS arrows`):** Toggle the `Show BLOCKS arrows` checkbox to draw curved dependency connectors between blocking and blocked tickets. Uncheck it anytime to declutter dense roadmaps.

---

## Saved Views and Custom Presets

Once you dial in the right combination of layout, filters, search query, and 2D swimlanes, save it so you or your whole team can reopen it in one click.

- **Save Any Viewport (`Display -> Save as view`):** Open the `Display` menu in the filter bar and choose **Save as view**. Every saved view preserves your active layout (`board`, `list`, `table`, `calendar`, or `timeline`), facet filters, search query, `Group` / `Sub-group` swimlane axes, and sort order.
- **Private vs Shared Scope:** Save a view as **Private** (visible only to you) or **Workspace-Shared** (available to everyone in the project).
- **Quick-Switch Strip (`VIEWS:`):** Saved views appear as quick chips right below the filter bar (`Active Sprint Security`, `Select view...`) and inside the **Views** tab in the sidebar, where you can duplicate, rename, set a default view, or remove old presets.
- **CSV and Encrypted ZIP Export (`Display` menu):** From the same `Display` menu, export the currently filtered view to standard **CSV (`.csv`)**, **Password-Protected ZIP (AES-256)**, or formatted **Report Template...**, or open **Import Issues (CSV / ZIP)** to bring tickets in.

---

## Project Settings Studio (3 Groups, 14 Tabs) and Governance

Project admins configure board columns, WIP thresholds, priorities, labels, permissions, workflows, and retention inside **Project Settings** (`/projects/{project_key}/settings`), organized into three clear groups:

### Group 1: Standard (5 Tabs)
1. **General:** Project name, project icon (letters, emoji, or uploaded image), Markdown description, module toggle and default modules, Agent-Safe issue numbering, auto-archive days, and default gate timeout.
2. **Features:** Non-destructive per-project overrides (`Inherit (On/Off)`, `Enabled`, `Disabled`) for **Project Layouts** (`Board`, `Table`, `Calendar`, `Timeline`) and **Project Planning & Knowledge** (`Cycles`, `Modules`, `Project Stickies`, `Project Docs`, `Analytics`, `Saved Views`). **Work Items (Issues)** always remains active.
3. **States & WIP:** Workflow columns mapped to lifecycle stages (`Backlog`, `Unstarted`, `Started`, `Completed`, `Cancelled`), sort order, custom column emojis, colors, default state, and Soft/Hard WIP limits.
4. **Priorities:** Custom priorities with lowercase slugs, emojis, colors, sort order, and default priority.
5. **Labels:** Color-coded labels and mutually exclusive label groups.

### Group 2: Security (4 Tabs)
6. **Members & Access:** Add Users, Groups, or AI Agents (`MEMBER`, `PROJECT_ADMIN`, `VIEWER`) and open the `🛡️` Effective Access inspector.
7. **Roles & Permissions:** Project-level capability rules across Workspace, Issue, and Field permissions.
8. **MCP Keys:** Scoped Model Context Protocol API keys for coding agents connected to this project.
9. **Public Share:** Optional read-only share links with per-view controls, field visibility switches, and instant revoke buttons.

### Group 3: Advanced (5 Tabs)
10. **Workflow Automation:** Default gate timeout, ordered transition validators, async AI review gates, dry-run testing, and read-only Git repository bindings.
11. **Custom Fields:** Structured fields (Text, URL, Number, Select, Multi-Select, Date, Checkbox) and calculated/scripted fields with admin approval controls.
12. **AI & Agents:** Project-level AI provider overrides, custom agent roles, and repository onboarding snippets.
13. **Trash & Retention:** Soft-deleted tickets, cycles, modules, stickies, and docs with remaining retention days and one-click restore.
14. **Danger Zone:** Two-stage project deletion (`Move Project to Trash`) and server-admin `Permanent Purge`.

---

### Workflow States and WIP Limits

Open **Project Settings -> Standard -> States & WIP** to tailor columns to how your team actually ships work.

![Project Workflow States and WIP Limits](images/55-project-workflow-states-wip.png)

- **Custom Column Emojis and Lifecycle Stages:** Map any column name (such as `In Review`, `QA`, or `💡 Crazy_Ideas`) to one of the five lifecycle stages (`Backlog`, `Unstarted`, `Started`, `Completed`, `Cancelled`) so cycle burndowns, actionable filters, and analytics stay accurate.
- **Soft WIP Limit:** Shows a clear visual warning on the board lane when active work exceeds your target threshold, nudging the team to finish in-flight tickets before pulling new ones.
- **Hard WIP Limit (`hard >= soft`):** Blocks moves into an over-capacity column (`HARD_WIP_LIMIT_EXCEEDED`). Authorized admins can still override a hard limit in an emergency through the **Hard WIP Limit Exceeded** modal by entering an audited justification (at least 10 characters).

### Custom Priorities

Open **Project Settings -> Standard -> Priorities** to customize priority names, emojis, colors, and sort ordering.

![Project Priorities Settings](images/slice5-project-settings-priorities-desktop-1440x900-light.png)

---

## Color Presets and Contrast Standards

Every state column, priority badge, and label uses a curated 12-color palette calibrated for WCAG AA contrast (at least 4.5:1) in both Light and Dark themes.

### Curated 12-Color Preset Palette

| Preset Name | Hex Code | Recommended Use |
| :--- | :--- | :--- |
| Slate | `#64748b` | Neutral states, backlog items, archived tags |
| Indigo | `#4f46e5` | Default color when no preset is chosen |
| Blue | `#2563eb` | Active workflows, started tasks, primary badges |
| Cyan | `#0891b2` | Informational tags, technical debt, infrastructure |
| Teal | `#0d9488` | Verification stages, documentation, secondary labels |
| Emerald | `#059669` | Completed milestones, passing checks, approved states |
| Amber | `#d97706` | Pending review, warning stages, triage queues |
| Orange | `#ea580c` | Medium priority, fast-track queues |
| Rose | `#e11d48` | High priority tags, security advisories |
| Red | `#dc2626` | Urgent blockers, cancelled states, critical defects |
| Purple | `#7c3aed` | Feature epics, release milestones, architecture work |
| Pink | `#db2777` | UX and design work, customer feedback |

### Custom Hex Codes

- **Default Fallback:** Creating a state, label, or priority without picking a color defaults to `#4f46e5` (Indigo).
- **Custom Branding:** Enter any valid `#RRGGBB` hex code in the color picker when your team needs brand-specific badges. Keep foreground and surface contrast legible across both Light and Dark modes.
