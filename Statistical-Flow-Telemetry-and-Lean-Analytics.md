# [Informational] Statistical Flow Telemetry, Lead Time Percentiles, and Monte Carlo Forecasting Guide

Comprehensive user and mathematical reference for the native Statistical Flow Telemetry Studio, Cumulative Flow Diagrams, Lead Time and Cycle Time percentiles, Aging WIP telemetry, and Monte Carlo delivery forecasting.

---

## 1. Lean Flow Principles and Little's Law Foundation

Modern agile delivery frequently falters on arbitrary story-point estimation and velocity metrics that assume software tasks follow Gaussian (normal) distributions. In reality, software development cycle times exhibit heavy-tailed, skewed distributions where outliers dominate delivery timelines.

👍kanban replaces subjective story points with empirical, statistical flow telemetry grounded in Lean manufacturing principles and Little's Law:

$$\text{Work In Progress (WIP)} = \text{Throughput} \times \text{Lead Time}$$

$$L = \lambda W$$

Where:
- $L$ is the average number of active work items in the delivery system (WIP).
- $\lambda$ is the average departure rate (Throughput: items completed per unit of time).
- $W$ is the average time an item spends in the delivery system (Lead Time).

### The Four Operational Invariants of Little's Law
For Little's Law to hold and produce reliable forecasting:
1. **Conserved Flow:** Over the observation window, the average arrival rate must approximately equal the average departure rate ($\lambda_{\text{in}} \approx \lambda_{\text{out}}$).
2. **Bounded Capacity:** The system must enforce explicit Work In Progress (WIP) limits across workflow states.
3. **No Stagnant Inventory:** Items entering the system must progress toward completion; abandoned items must be explicitly cancelled.
4. **Consistent Units:** Time windows, item granularities, and state boundaries must remain consistent throughout measurement.

```mermaid
graph LR
    Backlog["Backlog / Unstarted"] -->|Arrival Rate λ_in| WIP["In Progress WIP (Bounded Capacity)"]
    WIP -->|Departure Rate λ_out| Done["Completed / Shipped"]
    WIP -.->|Little's Law: WIP = Throughput x Lead Time| Analytics["Statistical Telemetry & Percentiles"]
```

---

## 2. Cumulative Flow Diagram (CFD) Engine

The Cumulative Flow Diagram (CFD) is the primary diagnostic instrument for visualizing delivery stability, queue accumulation, and process bottlenecks over time.

### Historical Activity Ledger Replay

Rather than taking fragile, lossy daily database snapshots, the 👍kanban flow telemetry engine (`kanban/services/flow_metrics.py`) dynamically reconstructs historical state distributions by replaying the immutable `activity_events` ledger:
1. Queries all `ISSUE_CREATED` events within the specified analysis window ($1 \le \text{window\_days} \le 366$).
2. Traverses all chronological `ISSUE_STATE_CHANGED` transition events for those work items.
3. Reconstructs the exact end-of-day count for each workflow state group across every calendar date in the window.

### Standardized Workflow State Groups

To enable consistent cross-team comparisons, individual custom workflow states are mapped into five canonical state groups:
- **`backlog`:** Work items defined but not yet prioritized for near-term delivery.
- **`unstarted`:** Committed items ready for immediate execution by engineers or agents.
- **`started`:** Active Work In Progress (WIP) being implemented, reviewed, or tested.
- **`completed`:** Successfully shipped items meeting the Definition of Done.
- **`cancelled`:** Abandoned or closed items rejected prior to completion.

### Interpreting CFD Band Shapes

```mermaid
graph TD
    A["CFD Curve Shape Analysis"] --> B["Parallel Bands: Stable, predictable flow; arrival rate matches departure rate"]
    A --> C["Diverging Bands: In-progress WIP is growing; indicates an active bottleneck"]
    A --> D["Flat Horizontal Band: Work has stalled; zero throughput during that interval"]
    A --> E["Vertical Jump: Batch release or bulk transition; violates single-piece flow"]
```

- **Stable Flow (Parallel Bands):** The vertical distance between the `started` band and `completed` band remains constant. WIP is bounded, and lead times remain predictable.
- **Bottleneck Accumulation (Diverging Bands):** The vertical distance between `started` and `completed` expands. New work is being initiated faster than it is being finished, inflating delivery lead times.
- **Starvation or Stoppage (Flat Bands):** The `completed` line flattens out horizontally. Items are blocked or idling in queue, indicating external dependencies or environment outages.

---

## 3. Lead Time and Cycle Time Statistical Analysis

### Lead Time vs Cycle Time Definitions

- **Lead Time:** The total elapsed calendar duration from work item creation (`created_at`) to completion (`completed_at`). Represents the customer experience of delivery speed.
- **Cycle Time:** The elapsed duration from when active work commenced (transition into a `started` state group) until completion (`completed_at`). Represents pure engineering and verification execution time.

### Why Averages Are Misleading

In software engineering, cycle times do not follow a bell curve. They follow Weibull or log-normal distributions with long right-hand tails. When a distribution is skewed, the arithmetic mean (average) is pulled significantly to the right by a few severely delayed items. Relying on averages for commitments creates a situation where over 60% to 70% of all tasks miss their target delivery date!

### Non-Parametric Percentile Metrics

👍kanban computes exact non-parametric percentiles across completed issues within the observation window:

| Percentile Metric | Statistical Meaning | Operational SLA Application |
| :--- | :--- | :--- |
| **50th Percentile (p50 / Median)** | 50% of items finished in this time or faster | Internal baseline pacing; 1-in-2 chance of completion |
| **85th Percentile (p85)** | 85% of items finished in this time or faster | Standard commitment target for sprint planning and SLAs |
| **95th Percentile (p95)** | 95% of items finished in this time or faster | Conservative enterprise service contract or external release commitment |

```
Lead Time Distribution Curve (Long-Tail / Non-Gaussian):
Frequency
  ^
  |    *
  |   ***
  |  *****
  | *******     <- p50 (Median, e.g. 3.2 days)
  |*********
  |***********       <- p85 (Commitment Target, e.g. 7.5 days)
  |*************
  |*****************      <- p95 (Conservative Cap, e.g. 14.1 days)
  |*********************-------------------------------*** (Extreme Outliers)
  +---------------------------------------------------------> Elapsed Days
```

---

## 4. Aging WIP Telemetry

While Lead Time and Cycle Time percentiles measure historical performance on completed items, Aging WIP provides real-time proactive observability into tasks currently in progress.

### Proactive WIP Age Tracking

For every issue currently residing in a `started` workflow state group, the Aging WIP module calculates the active elapsed duration since work started:

$$\text{WIP Age} = \text{Current Timestamp} - \text{Work Commenced Timestamp}$$

### Percentile Risk Thresholds

The Flow Telemetry Studio overlays historical p50, p85, and p95 percentile lines onto the Aging WIP scatterplot:
- **Green (Age < p50):** Healthy pacing; within typical median delivery duration.
- **Amber (p50 <= Age < p85):** Maturing item; at risk of exceeding standard commitment SLAs unless prioritized.
- **Red (Age >= p85):** Aging outlier; actively violating the team's statistical SLA. Requires immediate unblocking, scope shedding, or mob debugging.

---

## 5. Monte Carlo Probabilistic Delivery Forecasting

Deterministic estimation ("this milestone will finish on March 15th") is inherently fragile. 👍kanban replaces deterministic dates with Monte Carlo simulation, answering two critical planning questions with calibrated probabilities:
1. **Scope Forecast:** How many calendar days are required to complete $N$ backlog items?
2. **Time Forecast:** How many backlog items can be completed within a fixed horizon of $D$ days?

### Empirical Bootstrap Resampling Algorithm

The simulation engine avoids synthetic distributions by performing non-parametric bootstrap resampling directly from historical team performance:
1. **Sampling Base:** Extracts daily completion throughput ($T_1, T_2, \dots, T_k$) across all working days in the analysis window (excluding configured non-working days).
2. **Simulation Iterations:** Executes 10,000 independent trial iterations:
   - For each iteration, the engine randomly samples daily throughput values with replacement until the target backlog count is satisfied.
   - Records the total simulated calendar days required for that iteration.
3. **Probability Curve Generation:** Ranks the 10,000 resulting durations to produce an empirical cumulative distribution function (CDF):
   - **50% Confidence:** 5,000 trials completed by this date.
   - **85% Confidence:** 8,500 trials completed by this date (recommended delivery forecast).
   - **95% Confidence:** 9,500 trials completed by this date (high-assurance release target).

```mermaid
graph TD
    History["Historical Daily Throughput Samples (k days)"] --> Resample["Bootstrap Resampling (10,000 Iterations)"]
    Resample --> Sim1["Iteration 1: 18 days"]
    Resample --> Sim2["Iteration 2: 24 days"]
    Resample --> Sim10k["Iteration 10,000: 21 days"]
    Sim1 & Sim2 & Sim10k --> Distribution["Empirical Probability Curve"]
    Distribution --> P50["50% Probability: 19 days"]
    Distribution --> P85["85% Probability: 25 days (SLA Target)"]
    Distribution --> P95["95% Probability: 31 days (High-Assurance)"]
```

---

## 6. REST API Reference

Flow telemetry and Monte Carlo simulations are accessible via the native analytics API:

### Endpoint Specification

`GET /api/v1/projects/{project_ref}/analytics/flow`

### Query Parameters

| Parameter | Type | Default | Constraints | Description |
| :--- | :--- | :--- | :--- | :--- |
| `window_days` | `integer` | `30` | $1 \le \text{window\_days} \le 366$ | Historical lookback window for throughput and cycle times |
| `target_items` | `integer` | `50` | $1 \le \text{target\_items} \le 10000$ | Backlog size for Monte Carlo scope forecasting |
| `horizon_days` | `integer` | `30` | $1 \le \text{horizon\_days} \le 366$ | Target calendar duration for Monte Carlo capacity forecasting |

### Response Schema Structure

```json
{
  "project_id": "018f92b7-c4d1-73e2-8349-923fbc01e842",
  "project_key": "KAN",
  "window_days": 30,
  "summary": {
    "total_created": 48,
    "total_completed": 42,
    "current_wip": 12,
    "average_daily_throughput": 1.4
  },
  "cycle_time_percentiles_days": {
    "p50": 3.2,
    "p85": 7.5,
    "p95": 14.1
  },
  "lead_time_percentiles_days": {
    "p50": 4.1,
    "p85": 9.2,
    "p95": 16.8
  },
  "cfd_series": [
    {
      "date": "2026-11-01",
      "backlog": 10,
      "unstarted": 5,
      "started": 8,
      "completed": 20,
      "cancelled": 2
    }
  ],
  "monte_carlo_forecast": {
    "target_items": 50,
    "simulation_runs": 10000,
    "days_to_complete": {
      "p50": 34,
      "p85": 42,
      "p95": 51
    }
  }
}
```

---

## 7. Flow Telemetry Studio UI Walkthrough

Mounted at `/projects/{key}/flow`, the Flow Telemetry Studio offers an interactive, responsive analytics workspace:
- **Interactive Time-Window Slider:** Dynamically adjust analysis windows between 7, 14, 30, 90, or 365 days with instant recomputation.
- **CFD Layer Toggles:** Toggle individual workflow state bands on or off to isolate specific process queues.
- **Aging WIP Scatterplot:** Inspect individual in-progress issues, view assignee avatars, and jump directly to overdue work items.
- **Monte Carlo Target Simulator:** Interactively adjust backlog item counts and observe shifting delivery date confidence bands in real time.

![Project Workflow States and WIP Configuration](images/55-project-workflow-states-wip.png)

![Board View and Flow Pacing](images/06-board-view.png)
