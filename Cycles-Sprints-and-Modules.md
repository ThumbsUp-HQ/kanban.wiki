# Sprints (Cycles), Milestones (Modules), and Roadmaps

Run predictable time-boxed sprints (**Cycles**) that roll unfinished work forward cleanly, while grouping multi-sprint features and launches into **Modules** you can track across your **Timeline**.

If you are coming from Jira or Linear, **Cycles** work like Sprints, and **Modules** work like Epics or Initiatives. Because a ticket in 👍kanban can belong to both a Cycle and a Module at the same time, your team gets short-term sprint focus without losing sight of the bigger release.

---

## Cycles vs Modules in 30 Seconds

| Question | Cycles (Sprints) | Modules (Milestones) |
| :--- | :--- | :--- |
| **Best for** | Fixed 1-week or 2-week delivery cadences | Cross-sprint features, launches, or workstreams |
| **Time model** | Time-boxed (`Upcoming`, `Active`, `Completed`) | Lifecycle status (`Planned`, `Backlog`, `In Progress`, `Paused`, `Completed`, `Cancelled`) |
| **When work finishes** | Complete the Cycle and roll unfinished items to the next Cycle or Backlog | Mark the Module `Completed` when the entire deliverable ships |
| **Progress view** | Built-in daily **Burndown** chart and remaining scope badges | Cross-sprint ticket filtering, board swimlanes, and Timeline milestones |
| **Tickets per item** | One active Cycle per ticket | One or more Modules per ticket (with optional Project Default Modules) |

---

## Running Time-Boxed Sprints with Automatic Rollover

Open **Cycles** in the project sidebar (`/projects/{key}/cycles`) to plan upcoming sprints, inspect daily burndown, and close out completed iterations.

![Cycles and Sprint Planning View](images/24-cycles-sprints.png)

### Creating and Editing Cycles

1. In **Create New Cycle**, enter a **Cycle Name** (for example, `Cycle 15: Federation & Telemetry`) and optional **Start Date** and **End Date** (`End date cannot be earlier than start date`).
2. Click `+ Create Cycle`. Each Cycle displays its status pill (`Upcoming`, `Active`, `Completed`) and date range.
3. Click **Filter work items ->** on any Cycle row to jump straight to the project board or list filtered to that sprint, or click **Burndown** to expand the daily scope vs ideal linear burndown chart right below the row (with a toggleable daily breakdown table).

### Completing a Cycle and Rolling Over Unfinished Tickets

When a sprint ends, you do not have to move leftover cards manually:
1. Click **Complete** on the Cycle row to open the **Complete Cycle** dialog.
2. In **Rollover Unfinished Issues To**, pick the next `Upcoming` or `Active` Cycle, or choose **No rollover (Send to Backlog)** to clear the Cycle from open items.
3. Click **Complete Cycle**. Finished tickets stay recorded in the completed Cycle for historical burndown and analytics, while incomplete tickets move cleanly to your chosen target.

---

## Grouping Cross-Sprint Features and Launches in Modules

Some initiatives take three or four sprints to ship. Open **Modules** in the project sidebar (`/projects/{key}/modules`) to organize tickets around customer-facing capabilities instead of calendar weeks.

![Modules and Feature Milestones View](images/25-modules-milestones.png)

### Organizing Work with Modules

- **Create a Module:** Enter a **Module Name**, pick a **Status** (`Planned (Default)`, `Backlog`, `In Progress`, `Paused`, `Completed`, or `Cancelled`), and expand **Optional Dates & Description** to add a **Start Date**, **Target Date**, and Markdown **Description**.
- **Slice Boards by Module:** On your project Board (`?layout=board`), set **Group** or **Sub-group** to `Module` to see every column split by feature track, or press `M` on any focused ticket to assign a Module in one keystroke.
- **Filter Everything to One Launch:** Click **View module work items ->** on any Module card to open the filtered Board, Table, Calendar, or Timeline for just that initiative.

---

## Viewing Target Dates and Dependencies on the Timeline

Once tickets inside your Cycles and Modules have start and due dates, switch to **Timeline** (`?layout=timeline`) to turn those dates into a visual release roadmap.

![Timeline View with Dependency Arrows](images/38-timeline-blocks-arrows.png)

- **Zoom Out to Quarter or In to Day:** Switch between **Day**, **Week**, and **Quarter** scales and click **Today** to stay oriented during release reviews.
- **Spot Blockers Early:** Enable **Show BLOCKS arrows** to trace upstream dependencies across teams and modules before a slipped task stalls a launch.
- **Adjust Dates Directly:** Drag schedule bars or resize handles (`Start` / `Due`) right on the timeline canvas, or press `ArrowLeft`/`ArrowRight` (and `Shift+ArrowLeft`/`Shift+ArrowRight`) on any focused bar.

---

## Default Modules and Toggling Cycles/Modules per Project

Not every project needs both sprints and milestones. A fast-moving ops queue might use only a Kanban board, while a product team uses both Cycles and Modules.

![Project Settings General Tab showing Project Icon, Name, and Metadata Controls](images/54-project-settings-studio.png)

### Turning Cycles or Modules On and Off

1. Open **Project Settings -> Standard -> Features**.
2. Set **Cycles** and **Modules** independently to `Inherit (On/Off)`, `Enabled`, or `Disabled`.
3. Disabling a feature hides it cleanly from the sidebar, Command Palette, filter bar, and quick-create modal without deleting any existing sprint or module data.

### Auto-Attaching Default Modules to New Tickets

1. Open **Project Settings -> Standard -> General**.
2. Ensure **Enable Modules for this project** is checked.
3. Under **Default Modules**, check any modules that should be automatically attached to newly created work items in that project (for example, routing all intake tickets in an infrastructure project into a `Platform Triage` module).
