# Keyboard Shortcuts and Command Palette

Navigate projects, switch between Board, Table, Calendar, and Timeline views, triage tickets, and accept inline AI completions without lifting your hands from the keyboard.

Every single-letter shortcut in 👍kanban automatically pauses when your cursor is inside an input box, dropdown, or Markdown editor (or during IME text composition), so you never trigger accidental actions while typing.

---

## Jump Anywhere with `Cmd+K` / `Ctrl+K`

Press **`Cmd+K`** (macOS/iOS) or **`Ctrl+K`** (Windows/Linux) from anywhere in the app, even while typing in a form or editor, to open the **Command Palette**.

![Global Command Palette](images/23-command-palette.png)

### What You Can Do in the Command Palette

- **Hybrid Search Across Everything:** Start typing a ticket key (`KAN-42`), keyword, or concept to search live across **Issues**, **Docs**, **Pages**, and **Stickies** simultaneously.
- **Instant View Switching:** Type `board`, `table`, `calendar`, `timeline`, `cycles`, `modules`, `analytics`, or `settings` to jump straight there without touching the sidebar.
- **Quick Actions & Theme:** Trigger `Create work item`, `New Sticky`, `New Doc`, `Toggle sidebar`, `Keyboard Shortcuts Cheat Sheet`, or switch between `Theme: Light`, `Theme: Dark`, and `Theme: System`.
- **Palette Controls:** Press `↑` / `↓` to highlight an entry, `Enter` to run it, or `Esc` to dismiss.

---

## Global Navigation and Quick Actions

Press **`?`** anytime outside text inputs to pull up the built-in **Keyboard Shortcuts** cheat sheet modal inside 👍kanban.

| Key | Action | Works Inside Inputs? |
| :--- | :--- | :---: |
| **`Cmd+K`** / **`Ctrl+K`** | Open or close the **Command Palette** and hybrid search | Yes |
| **`Shift+W`** | Open the **Workspace switcher** | No |
| **`Shift+P`** | Open the **Project switcher** | No |
| **`[`** | Collapse or expand the left sidebar navigation rail | No |
| **`C`** | Open the **Quick-Create Work Item** modal | No |
| **`/`** | Focus the work items **Filter** search bar | No |
| **`?`** | Open the **Keyboard Shortcuts** cheat sheet modal | No |
| **`Esc`** | Close the top open dialog, drawer, popover, or palette (or clear bulk selection when none is open) | Yes (closes active modal/drawer) |

![Quick-Create Work Item Modal](images/08-quick-create-modal.png)

---

## Zero-Mouse Board, List, Calendar, and Timeline Triage

When browsing tickets in **Board**, **List**, **Table**, **Calendar**, or **Timeline** views, use Vim-style navigation keys and single-letter field shortcuts to triage work in seconds.

### Focus, Preview, and Multi-Select

| Key | Action | Applies To |
| :--- | :--- | :--- |
| **`J`** or **`ArrowDown`** | Move focus down to the next work item (and auto-preview in List view) | All 5 views |
| **`K`** or **`ArrowUp`** | Move focus up to the previous work item (and auto-preview in List view) | All 5 views |
| **`H`** / **`L`** | Move focus left or right across board cards and columns | Board view |
| **`Enter`** or **`Space`** | Open the slide-over preview drawer for the focused work item (or toggle it closed on a focused board card) | All 5 views |
| **`X`** | Toggle selection on the focused work item for bulk actions (up to 100 items) | All 5 views |
| **`Shift+X`** | Select a contiguous range from your last anchor item to the focused item | All 5 views |
| **`Esc`** | Clear active bulk selection (when no modal or popover is open) | All 5 views |

### Single-Key Property Triage

With any work item focused, press one key to open its quick-edit popover right at the card or row:

| Key | Action | Notes |
| :--- | :--- | :--- |
| **`S`** | Change **State** (workflow column) | Opens the quick State popover |
| **`P`** | Change **Priority** | `P` without `Shift` (`Shift+P` switches projects) |
| **`A`** | Change **Assignees** | Opens the Assignee picker |
| **`L`** | Edit **Labels** | Active in List, Table, Calendar, and Timeline views (`L` navigates cards on Board) |
| **`M`** | Assign **Module** | Active when Modules are enabled for the project |
| **`D`** | Set **Due Date** | Opens the quick Due Date picker |
| **`I`** | Assign or unassign **yourself** | Toggles your own assignment immediately |

### Card Reordering, Schedule Shifting, and Ticket Drawer

| Context | Key | Action |
| :--- | :--- | :--- |
| **Board Card** | **`Alt+ArrowUp`** / **`Alt+ArrowDown`** | Reorder the focused card up or down within its column |
| **Board Card** | **`Alt+ArrowLeft`** / **`Alt+ArrowRight`** | Move the focused card to the previous or next workflow column |
| **Calendar Pill** | **`Alt+ArrowLeft`** / **`Alt+ArrowRight`** | Shift the ticket's schedule 1 day earlier or later |
| **Calendar Pill** | **`Alt+ArrowUp`** / **`Alt+ArrowDown`** | Shift the ticket's schedule 7 days earlier or later |
| **Timeline Bar** | **`ArrowLeft`** / **`ArrowRight`** | Shift both start and due dates by 1 day |
| **Timeline Bar** | **`Shift+ArrowLeft`** / **`Shift+ArrowRight`** | Shrink or extend the due date by 1 day |
| **Unscheduled Track** | **`Enter`** or **`Space`** | Schedule the unscheduled Timeline row for today |
| **Ticket Drawer / Fullscreen** | **`Cmd+Shift+F`** / **`Ctrl+Shift+F`** | Toggle between the slide-over preview drawer and Fullscreen Issue View (works inside inputs) |
| **Ticket Drawer / Fullscreen** | **`Cmd+Shift+C`** / **`Ctrl+Shift+C`** | Copy Markdown link `[KEY](https://...)` for the open ticket |
| **Fullscreen Issue View** | **`Esc`** | Return to the slide-over preview drawer |

---

## Markdown Editor, Comments, and Inline AI Autocomplete

Inside ticket descriptions, Project Docs, Stickies, and comment boxes, standard Markdown formatting keys work alongside live AI ghost-text completion.

| Context | Key | Action |
| :--- | :--- | :--- |
| **Markdown Editor** | **`Cmd+B`** / **`Ctrl+B`** | Toggle **Bold** |
| **Markdown Editor** | **`Cmd+I`** / **`Ctrl+I`** | Toggle *Italic* |
| **Markdown Editor** | **`Cmd+\``** / **`Ctrl+\``** | Toggle `Inline Code` |
| **Markdown Editor** | **`Cmd+Shift+M`** / **`Ctrl+Shift+M`** | Toggle between WYSIWYG and Raw Markdown source view |
| **Markdown Editor** | **`Cmd+Z`** / **`Ctrl+Z`** | Undo (after pasting rich HTML, press once to revert to plain text; press twice to undo the paste) |
| **Markdown Editor** | **`Cmd+Y`** or **`Cmd+Shift+Z`** (`Ctrl+Y` / `Ctrl+Shift+Z`) | Redo |
| **Lists & Checklists** | **`Cmd+[`** / **`Cmd+]`** (`Ctrl+[` / `Ctrl+]`) | Outdent or indent list and tasklist items |
| **Code Blocks** | **`Shift+Enter`** | Exit a fenced code block |
| **Markdown Tables** | **`Tab`** / **`Shift+Tab`** | Jump to the next or previous table cell |
| **Comment Box** | **`Cmd+Enter`** / **`Ctrl+Enter`** | Submit comment |
| **Docs Editor** | **`Cmd+S`** / **`Ctrl+S`** | Save current doc page |
| **AI Ghost Text (`✨`)** | **`Tab`** (or **Right-Click** / click `✨` badge) | Accept inline AI completion (`Shift+Right-Click` opens the native browser menu) |
| **AI Ghost Text (`✨`)** | **`Esc`** (or move cursor) | Dismiss inline AI completion |
