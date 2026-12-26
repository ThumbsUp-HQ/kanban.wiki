# Delivery Analytics, Bottlenecks, and Release Forecasting

Stop guessing delivery dates with subjective story points or misleading "average velocity" spreadsheets. 👍kanban gives engineering leads and product managers built-in **Flow Analytics** (`/projects/<PROJECT_KEY>/analytics`) that pinpoint backed-up columns in 10 seconds, spotlight aging tickets before SLAs slip, and forecast realistic 50%, 85%, and 95% release dates from your team's actual daily throughput.

---

## Why Story Points and Simple Averages Miss 70% of Deadlines

Most delivery tools encourage teams to commit to dates using average cycle time or average sprint points. Both break down on real engineering teams because software delivery times do not follow a neat bell curve:

- **Blocked Outliers Skew Averages:** A handful of tickets waiting on external reviews or environment fixes pull the arithmetic average upward, hiding how fast typical work moves.
- **50/50 Coin-Flip Commitments:** When teams treat an average or median as a target deadline, roughly 60% to 70% of tasks miss their promised date when variation hits.

👍kanban replaces guesswork with **empirical percentiles** computed straight from your project's completed work:

| Benchmark | What It Means | Best Used For |
| :--- | :--- | :--- |
| **50th Percentile (`p50` / Median)** | Half of completed tickets finished in this time or faster | Internal pacing check (coin-flip confidence) |
| **85th Percentile (`p85`)** | 85% of completed tickets finished in this time or faster | Standard sprint commitments and team SLAs |
| **95th Percentile (`p95`)** | 95% of completed tickets finished in this time or faster | High-assurance external release dates and customer contracts |

```
Delivery Time Distribution (Skewed Long Tail):
Frequency
  ^
  |    *
  |   ***
  |  *****
  | *******     <- p50 (Median, e.g. 3.2 days)
  |*********
  |***********       <- p85 (Recommended Commitment Target, e.g. 7.5 days)
  |*************
  |*****************      <- p95 (High-Assurance Cap, e.g. 14.1 days)
  |*********************-------------------------------*** (Blocked Outliers)
  +---------------------------------------------------------> Elapsed Days
```

---

## Spot Column Backups in 10 Seconds

Open `/projects/<PROJECT_KEY>/analytics` to inspect your **Cumulative Flow Diagram (CFD)**, then pair it with column Work-In-Progress (WIP) limits under **Project Settings -> Workflow States** to stop queues from piling up.

![Project Workflow States and Soft/Hard WIP Limits](images/55-project-workflow-states-wip.png)

### Reading Chart Band Shapes at a Glance

```mermaid
graph TD
    CFD["Cumulative Flow Chart"] --> Parallel["Parallel Bands (Healthy steady flow)"]
    CFD --> Widening["Widening In-Progress Band (Active bottleneck - enforce WIP limits)"]
    CFD --> Flat["Flat Completed Band (Stalled delivery or blocked queue)"]
    CFD --> Jump["Sudden Vertical Step (Batch release instead of continuous flow)"]
```

- **Parallel Bands:** Work is finishing at the same pace it starts. Lead times stay predictable.
- **Widening `Started` Band:** New tickets are pulled into progress faster than `In Review` or `Testing` can clear them. Lower your **Soft** and **Hard WIP Limits** on that column (`In Progress` Soft `4` / Hard `6` shown above, reflected directly on the board header).
- **Flat `Completed` Band:** Zero tickets crossed into `Done` over that span; check blockers or broken CI immediately.

![Kanban Board Showing Column WIP Limits](images/06-board-view.png)

### Cumulative Flow Diagram (CFD) Engine

Unlike trackers that rely on fragile nightly cron snapshots, 👍kanban (`kanban/services/flow_metrics.py`) reconstructs exact daily counts across any `1` to `366` day window by replaying immutable `ISSUE_CREATED` and `ISSUE_STATE_CHANGED` records from `activity_records`. Custom project columns map cleanly into five canonical stage groups:
- **`backlog`:** Captured ideas not yet scheduled.
- **`unstarted`:** Prioritized and ready to pick up.
- **`started`:** Active Work In Progress (WIP) across coding, review, and QA columns.
- **`completed`:** Shipped work meeting Definition of Done.
- **`cancelled`:** Explicitly closed or abandoned scope.

---

## Cycle Time, Lead Time, and Stuck-Work Radar (Aging WIP)

- **Lead Time:** Total elapsed calendar time from ticket creation (`created_at`) to completion (`completed_at`), measuring what stakeholders experience.
- **Cycle Time:** Active execution time from the first transition into a `started` state to `completed_at`, measuring engineering and review speed.

### Proactive Stuck-Work Radar (Aging WIP)

Completed percentiles tell you how fast you shipped yesterday; **Aging WIP** catches today's tickets before they blow past your SLA. For every active ticket currently in a `started` column, 👍kanban compares its current time in column (`age_in_current_state_hours`) against that column's historical `p50_hours`, `p85_hours`, and `p95_hours` dashed threshold lines:

- **Green (`Age < p50`):** Healthy pacing inside median column time.
- **Amber (`p50 <= Age < p85`):** Maturing work; keep an eye on it at standup so it does not stall.
- **Red (`Age >= p85`):** Highlighted in red and flagged with **`⏱️ Exceeds p85`** in the chart and accessibility table; unblock dependencies, pair up, or split scope today.

---

## Monte Carlo Probabilistic Delivery Forecasting

Replace brittle single-date promises with a **10,000-run simulation** (`<30ms` server execution) that resamples your team's real historical daily throughput to answer both planning questions with calibrated probabilities:

1. **Scope Forecast ("When will N items complete?"):** Set **Target Batch** (`target_items`, default `20`, up to `10,000`) to see `p50`, `p85`, and `p95` day counts and exact calendar dates.
2. **Capacity Forecast ("How many items can we ship in N days?"):** Set **Horizon** (`horizon_days`, default `14`, up to `366`) to see `p50`, `p85`, and `p95` item counts for your next sprint or release window.

![Sprint Cycles and Flow Analytics Navigation](images/24-cycles-sprints.png)

```mermaid
graph TD
    History["Historical Daily Throughput (past window)"] --> Resample["10,000 Random Daily Resamples"]
    Resample --> Trials["Simulated Outcomes (10,000 independent trials)"]
    Trials --> P50["50% Confidence (p50 Median)"]
    Trials --> P85["85% Confidence (p85 Recommended Forecast)"]
    Trials --> P95["95% Confidence (p95 High-Assurance Target)"]
```

- **Reproducible Simulations:** Pass an optional integer `seed` to the API when you need identical repeatable forecast outputs across audit reports.
- **Sprint Cycle Burndown:** Switch directly between active or completed Cycles on the Flow Analytics screen to compare linear burndown trajectory against actual remaining scope.

---

## Flow Telemetry Studio UI Walkthrough

Open `/projects/<PROJECT_KEY>/analytics` (or click **View Flow Analytics Studio ->** from the **Cycles** page) to explore your live metrics:

1. **Adjust Controls at the Top:** Pick a **Historical Window** (`30`, `60`, `90`, `180`, or `365` days), set **Horizon** (`14d` default), and set **Target Batch** (`20` items default).
2. **Scan Headline KPI Cards:** Review **Throughput** (`issues/day` and total completed), **Cycle Time (P50 / P85)** alongside Lead Time, and **Active WIP Count**.
3. **Inspect CFD and Sprint Cycle Burndown:** Toggle **Show Table (A11y)** on any chart for keyboard-navigable tabular numbers.
4. **Expand Advanced Statistical Parameters & Simulation:** Open the collapsible section to inspect the **Cycle & Lead Time Scatterplot**, **Aging Work In Progress (WIP)** chart, and **Monte Carlo Forecasting** cards (`How Many Issues in N Days?` and `When Will N Issues Complete?`).

---

## CSV, Encrypted ZIP, and Jinja2 Report Exports

Share data with finance, leadership, or external compliance auditors without buying spreadsheet plugins:

- **CSV & Password-Protected ZIP Exports:** Export project or workspace issues via `POST /api/v1/projects/{project_ref}/issues/export` or `POST /api/v1/workspaces/{workspace_ref}/issues/export` (`format: "csv"` or `"zip_csv"` with AES-256 encryption).
- **Custom Jinja2 Multi-Format Reports:** Generate formatted `PDF`, `XLSX`, `CSV`, `DOCX`, `ODT`, `HTML`, or `MD` reports from sandboxed templates via `POST /api/v1/projects/{project_ref}/reports/generate` and `POST /api/v1/workspaces/{workspace_ref}/reports/generate`.

---

## REST API Reference

Query flow analytics and 10,000-trial forecasts directly from CI pipelines or internal dashboards:

`GET /api/v1/projects/{project_ref}/analytics/flow`

### Query Parameters

| Parameter | Type | Default | Constraints | Description |
| :--- | :--- | :--- | :--- | :--- |
| `window_days` | `integer` | `90` | `1` to `366` | Historical lookback window in calendar days |
| `horizon_days` | `integer` | `14` | `1` to `366` | Future horizon for "How Many?" Monte Carlo simulation |
| `target_items` | `integer` | `20` | `1` to `10000` | Target item count for "When?" Monte Carlo simulation |
| `trials` | `integer` | `10000` | `10` to `50000` | Number of simulation trials |
| `seed` | `integer` or `null` | `null` | Optional | Deterministic random seed for reproducible forecasts |

### Response Schema (`ProjectFlowMetricsResponse`)

```json
{
  "project_id": "018f92b7-c4d1-73e2-8349-923fbc01e842",
  "project_key": "KAN",
  "window_days": 90,
  "cfd": {
    "points": [
      {
        "date": "2026-11-01",
        "backlog": 10,
        "unstarted": 5,
        "started": 8,
        "completed": 20,
        "cancelled": 2,
        "total": 45,
        "counts_by_state": {}
      }
    ],
    "states": [],
    "state_groups": ["backlog", "unstarted", "started", "completed", "cancelled"]
  },
  "cycle_lead_time": {
    "points": [],
    "cycle_time_percentiles": { "p50": 3.2, "p85": 7.5, "p95": 14.1 },
    "lead_time_percentiles": { "p50": 4.1, "p85": 9.2, "p95": 16.8 },
    "total_completed_in_window": 42
  },
  "aging_wip": {
    "active_issues": [],
    "column_thresholds": {},
    "total_active_wip": 12
  },
  "monte_carlo": {
    "trials": 10000,
    "historical_daily_throughput": [1, 2, 0, 3],
    "average_daily_throughput": 1.4,
    "how_many": {
      "horizon_days": 14,
      "p50": 19,
      "p85": 14,
      "p95": 11,
      "distribution": {}
    },
    "when": {
      "target_items": 20,
      "p50_days": 15,
      "p85_days": 21,
      "p95_days": 26,
      "p50_date": "2026-12-10",
      "p85_date": "2026-12-16",
      "p95_date": "2026-12-21",
      "distribution": {}
    }
  }
}
```

---

## Lean Flow Principles and Little's Law Foundation

For engineering leaders and operations analysts validating the math underneath the dashboard, 👍kanban's metrics build directly on Little's Law:

$$\text{Work In Progress (WIP)} = \text{Throughput} \times \text{Lead Time}$$

$$L = \lambda W$$

Where $L$ is the average active WIP count, $\lambda$ is average departure rate (completed items per day), and $W$ is average Lead Time. To keep forecasts reliable:
1. **Keep Flow Conserved:** Arrival rate should roughly match completion rate over the window rather than dumping unbounded scope into `started`.
2. **Enforce WIP Limits:** Bounded active columns keep cycle times stable and prevent context-switching overload.
3. **Close Abandoned Work:** Move dropped tasks to `cancelled` instead of leaving zombie tickets aging in `started`.
4. **Measure Consistently:** Keep workflow state-group mappings consistent across sprints so historical throughput stays comparable.

```mermaid
graph LR
    Backlog["Backlog and Unstarted"] -->|"Arrival Rate"| WIP["In Progress WIP (Bounded Capacity)"]
    WIP -->|"Departure Rate"| Done["Completed / Shipped"]
    WIP -.->|"Little's Law: WIP = Throughput x Lead Time"| Analytics["Percentiles and Forecasts"]
```
