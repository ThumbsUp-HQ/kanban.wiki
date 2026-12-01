# [Informational] Enterprise Whitespace, Semantic Emojis, and Kanban Board

## Overview

High-performing engineering teams require interfaces that balance visual clarity with deep technical density. Cluttered, cramped dashboards create cognitive fatigue, while overly sparse designs hide crucial metadata. 👍kanban delivers a refined **Enterprise Whitespace Design System**, combining generous breathing room with dense information display, sub-16ms drag-and-drop responsiveness, and the intuitive `<EmojiHint>` hover elaboration system.

---

## The Breathable Whitespace Design System

The visual design is grounded in CSS design tokens (`kanban/web/src/styles/tokens.css`):
- **Predictable 4px / 8px Grid:** Consistent padding, gutter spacing, and card margins prevent visual clutter.
- **High-Contrast Typography:** Clear typographic hierarchy using Inter and system font stacks for rapid scanning.
- **Adaptive Light/Dark Modes:** Dark mode uses carefully calibrated slate and neutral backgrounds (`#0f172a`, `#1e293b`) with high contrast text (`#f8fafc`) to minimize eye strain.

---

## The `<EmojiHint>` Semantic Hover System

To keep cards concise without sacrificing context, 👍kanban utilizes a standardized palette of 21 semantic emojis paired with instant hover elaboration tooltips:

| Emoji Symbol | Semantic Meaning | Elaboration on Hover |
| :---: | :--- | :--- |
| `🏷️` | Issue Identifier | Human-readable issue key and ticket URL |
| `🔄` | Creator / Reporter | Author profile and ticket creation timestamp |
| `⚡` | Priority | Corporate priority tier (Urgent, High, Medium, Low, None) |
| `⏳` | Pending Transition | Active workflow transition helper or async gate |
| `🤖` | Autonomous Agent | Agent service principal assignment or execution |
| `🔒` | Parent Hierarchy | Parent issue or epic relationship |
| `🔗` | Linked Object | Bidirectional dependency or related entity |
| `🧪` | Custom Scripted Field | Sandboxed computed field with execution status |
| `🛡️` | Explicit Access | Access manifest and sharing permissions pill |
| `🔔` | Subscription | Notification watcher status |
| `✨` | Sparkle Completion | AI-assisted ghost text available |
| `🛑` | Gate Veto | Transition rejected by rule or agent |

Hovering over any semantic emoji renders an instant, non-blocking tooltip detailing the exact state, owner, or timestamp without requiring extra clicks.

---

## Kanban Board View and Sub-16ms Drag-and-Drop

The Kanban Board provides a real-time, interactive visual pipeline of work across project states.

![Kanban Board View](images/06-board-view.png)

![Dark Theme Enterprise Kanban Board](images/22-dark-theme-board.png)

### Board Architecture and Performance

```mermaid
sequenceDiagram
    autonumber
    actor User as Engineer / Operator
    participant UI as React 19 Kanban Board
    participant Store as Optimistic State Store
    participant API as FastAPI Backend
    participant WS as WebSocket Hub

    User->>UI: Drag card from "In Progress" to "Done"
    UI->>Store: Apply optimistic local mutation (<12ms)
    Store-->>UI: Instantly re-render card in "Done" column
    UI-->>User: Smooth 60 FPS visual feedback
    Store->>API: PATCH /api/v1/issues/{id} (state: "Done")
    alt Transition Accepted
        API-->>Store: 200 OK & Updated Version ETag
        API->>WS: Broadcast issue.updated event
        WS-->>UI: Real-time sync to all other connected peers
    else Transition Rejected / Gate Failed
        API-->>Store: 409 Conflict / 422 Unprocessable
        Store->>UI: Snap card back to "In Progress" with toast error
    end
```

- **Sub-16ms Drag-and-Drop & Touch Reorder:** Built on lightweight HTML5 drag primitives paired with optimistic local UI mutations. When an operator moves a card across state columns, the card instantly re-renders in the destination column within 12 milliseconds, while the background API sync completes asynchronously. On touch devices (tablets and mobile), each card exposes a `44x44px` touch card reorder pill button with a visually-hidden accessible label that opens the `TouchReorderPopover` for moving across states or top/bottom rank positions without relying on mouse drag events.
- **Card Flip & Reverse-Flip Peek Transitions:** Opening a card triggers an immediate forward flip (`board-card--flipping-forward`) into the peek drawer; clicking the active card again, or pressing `Enter`/`Space`, triggers a reverse flip back to the board while preserving keyboard focus.
- **Virtualized Card Rendering:** Virtual scrolling allows columns to display thousands of tickets smoothly without degrading browser frame rates.
- **State Columns & Custom Workflow State Emojis:** Default workflow stages (`Backlog`, `Todo`, `In Progress`, `Done`, `Canceled`) and custom stages support custom workflow state emojis (for example, `💡 Crazy_Ideas`) via the Single Emoji Picker, along with configurable soft/hard WIP (Work In Progress) thresholds and visual warning indicators.
- **2D Swimlane Grouping:** Operators can slice the board horizontally by Assignee, Priority, Module, or Sprint Cycle.

![Filter Bar and 2D Swimlanes](images/29-filter-and-2d-swimlanes.png)

---

## The 5 Native View Layouts

Different engineering disciplines need distinct perspectives on the same work graph. 👍kanban provides 5 native views with instant zero-reload switching via URL query parameters (`?layout=`):

![Multi-Layout Switching: List, Table, Calendar, Timeline](images/07-list-table-calendar-timeline.png)

```mermaid
flowchart TD
    Data["Universal Object Graph (Issues)"] --> Layouts["5 Native Layout Projections"]
    Layouts --> Board["Board (?layout=board)<br/>Sub-16ms DnD, 2D Swimlanes, WIP Limits"]
    Layouts --> List["List (?layout=list)<br/>3-Pane Master-Detail, Keyboard Navigation"]
    Layouts --> Table["Table (?layout=table)<br/>Spreadsheet Grid, Multi-Select Bulk Actions"]
    Layouts --> Calendar["Calendar (?layout=calendar)<br/>Monthly/Weekly Grid, Date Drag Scheduling"]
    Layouts --> Timeline["Timeline (?layout=timeline)<br/>Gantt Dependencies, Critical Path Analysis"]
```

![Global Command Palette for Rapid View Switching](images/23-command-palette.png)

### 1. Board View (`?layout=board`)
Interactive Kanban board with optimistic drag-and-drop, horizontal swimlanes, and live state columns.

### 2. List View (`?layout=list`)
A powerful three-pane split layout:
- Left pane: Hierarchical navigation and filter presets.
- Middle pane: High-density list with keyboard navigation (Up/Down arrows, Enter to view).
- Right pane: Instant live ticket preview drawer without navigating away.

### 3. Table View (`?layout=table`)
Spreadsheet-style tabular editing:
- In-place editing of titles, states, assignees, priorities, and dates.
- Column reordering, visibility toggling, and multi-row selection for bulk updates.
- Capability-gated cell editors: clicking a state or priority cell opens an active dropdown editor with instant optimistic UI feedback.

```mermaid
sequenceDiagram
    autonumber
    actor User as Engineer / PM
    participant Table as Table View Component
    participant Cache as React Query / Local State
    participant API as FastAPI Backend

    User->>Table: Click State cell (e.g. "Todo" -> "In Progress")
    Table->>Cache: Apply optimistic cell mutation (<10ms)
    Cache-->>Table: Render updated state badge and progress ring
    Table->>API: PATCH /api/v1/issues/{id} (state: "in_progress")
    alt State Update Accepted
        API-->>Cache: 200 OK with updated entity payload
    else Conflict or Validation Failure
        API-->>Cache: 422 Unprocessable / 409 Conflict
        Cache-->>Table: Roll back cell value and show error toast
    end
```

![Table View Inline Editing](images/37-table-inline-editing.png)

### 4. Calendar View (`?layout=calendar`)
Monthly and weekly scheduling grid:
- Visualizes start dates, target delivery dates, and cycle deadlines.
- Drag cards across dates to reschedule instantly.

### 5. Timeline (Gantt) View (`?layout=timeline`)
Interactive dependency and critical path visualization:
- Displays `BLOCKS` and `BLOCKED_BY` dependency arrows between work items using high-performance SVG Bezier curves.
- Shows dependency loops, schedule slippage, and critical path milestones.
- Unified "Today" anchor button to snap view to the current date, with Day, Week, and Quarter zoom levels.
- Toggle switch for "Show BLOCKS arrows" to declutter dense views on demand.

```mermaid
flowchart LR
    subgraph TimelineEngine["Timeline Dependency Engine"]
        IssueA["Issue KAN-221<br/>Start: 2026-11-15 | Due: 2026-11-20"]
        IssueB["Issue KAN-212<br/>Start: 2026-11-21 | Due: 2026-11-28"]
        Bezier["SVG Bezier Dependency Curve<br/>typed BLOCKS object_link"]
        IssueA -->|BLOCKS| Bezier
        Bezier -->|Target| IssueB
    end
```

![Timeline View with BLOCKS Dependency Arrows](images/38-timeline-blocks-arrows.png)

### Saved Views and Custom Presets
Saved views allow engineers and leads to persist, share, and rapidly recall customized viewport configurations across all 5 native layouts:
- **Private vs Workspace-Shared Scope:** Views can be saved as private (accessible only to the creator) or workspace-shared (visible and selectable by all workspace members).
- **Configuration Persistence:** A saved view captures active filter predicates, text search queries, state selections, 2D swimlane grouping criteria, sort ordering, and layout mode (`board`, `list`, `table`, `calendar`, `timeline`).
- **Preset Management:** Users can update existing presets, duplicate views with modified parameters, set a default intake view, and rename or archive obsolete presets without mutating underlying issue records.

---

## Project Settings Studio (10 Tabs) and Governance

Project administrators configure project-level metadata, workflow states, custom emojis, access policies, AI agents, and retention through the overhauled 10-tab **Project Settings Studio** (`/projects/{project_key}/settings/`):

1. **General (`general`):** Project name, custom project icon (emoji or uploaded image), description Markdown, module toggles, default modules, and auto-archive days.
2. **Workflow States (`states`):** Lifecycle stages (`backlog`, `unstarted`, `started`, `completed`, `cancelled`), sort order, custom workflow state emojis (e.g. `💡 Crazy_Ideas`), and soft/hard WIP limits.
3. **Priorities (`priorities`):** Custom priorities with semantic emojis, preset or custom hex colors, and ranking.
4. **Labels (`labels`):** Color-coded labels and mutual-exclusion groups.
5. **Members & Access (`members`):** Searchable principal picker (Users, Groups, Agents), role bindings, and `🛡️` Access Inspector.
6. **Roles & RBAC (`roles`):** Custom role labels and capability policy builder.
7. **Integrations & Automation (`integrations`):** Workflow transition rules, git repo bindings, custom fields, and Project MCP keys.
8. **AI & Agents (`ai-agents`):** Project-scoped AI provider overrides, agent studio, and 1-click agent onboarding prompt.
9. **Trash & Retention (`trash`):** Soft-deleted issues, cycles, modules, stickies, and docs with remaining retention days and 1-click restore.
10. **Danger Zone (`danger`):** 2-stage project deletion with blast-radius computation and `SERVER_ADMIN`-only permanent purge.

### General Settings and Default Modules
Configure project display name, identifier key prefix, lead owner, and default module attachments for incoming work items:

![Project General Settings and Default Modules](images/54-project-settings-studio.png)

### Workflow States and WIP Limits
Customize the state machine columns, sequence ordering, color badges, and column WIP (Work In Progress) thresholds:

![Project Workflow States and WIP Limits](images/55-project-workflow-states-wip.png)

### Project Members and Access ACL Management
Manage project collaborators across human users, groups, and autonomous agent service principals with granular capability masks:

![Project Members and Access ACL Management](images/56-project-members-access-acl.png)


---

## Color Presets and Contrast Standards

To preserve visual accessibility across dense boards, table rows, and state badges, 👍kanban standardizes on a curated palette of 12 WCAG AA compliant preset colors. Every color is calibrated to maintain a contrast ratio of at least 4.5:1 against light and dark background surfaces.

### Curated 12-Color Preset Palette

| Preset Name | Hex Code | Semantic Role / Recommendation |
| :--- | :--- | :--- |
| Slate | `#64748b` | Neutral states, archived workflows, backlog items |
| Indigo | `#4f46e5` | System default fallback color for states, labels, and priorities |
| Blue | `#2563eb` | Active workflows, started tasks, primary badges |
| Cyan | `#0891b2` | Informational tags, technical debt, infrastructure |
| Teal | `#0d9488` | Verification stages, documentation, secondary labels |
| Emerald | `#059669` | Completed milestones, green builds, approved states |
| Amber | `#d97706` | Warning stages, pending review, triage queues |
| Orange | `#ea580c` | Medium priority items, fast-track workflows |
| Rose | `#e11d48` | High priority tags, security advisories |
| Red | `#dc2626` | Urgent blockers, canceled states, defect reports |
| Purple | `#7c3aed` | Feature epics, release milestones, architecture tracks |
| Pink | `#db2777` | UX and design initiatives, customer feedback |

### Default Value and Custom Hex Input

- **Default Fallback:** When a state, label, or priority is created without an explicit color selection, the system applies the default fallback `#4f46e5` (Indigo).
- **Custom Hex Codes:** Teams requiring custom branding can input any valid 7-character `#RRGGBB` hexadecimal code via the advanced color picker or direct text input. Values are automatically normalized and validated.
- **Contrast Guidance:** When entering custom colors, administrators should verify that text or badge foregrounds meet the WCAG AA minimum contrast ratio of 4.5:1 (or 3:1 for large badges) against surrounding surface containers in both Light and Dark themes.
