# Custom Fields, Formulas, and Computed Badges

Extend any project with manual attributes (dropdowns, dates, URLs, numbers) or self-updating calculated metrics (SLA countdowns, sub-task completion percentages, blocker flags, and CVSS severity pills) rendered directly on Kanban cards, ticket sidebars, and editable spreadsheet tables without third-party plugins.

---

## What Custom Fields Do and Where Values Appear

Custom Fields attach structured team metadata and live calculated badges to every ticket in a project. Once configured under **Project Settings -> Advanced -> Custom Fields**, values update automatically and appear everywhere your team works:

![Custom Fields on Ticket Properties Rail](images/36-rail-custom-fields.png)

- **Ticket Properties Rail:** Editable fields (`Release Train`, `Story Points`, dates, dropdowns) appear in the main right-hand sidebar, while admin-defined calculated badges appear under **Advanced Properties -> Custom Fields** with a one-click recalculate (`↻`) trigger.
- **Spreadsheet Table View:** Add custom fields as sortable columns in **Table** view to compare SLA statuses, story points, or risk levels across dozens of tickets at once, or edit values inline.
- **Kanban Board Cards:** Display compact badges, severity pills, or monospace tags directly on board cards for fast standup triage.
- **Search and Saved Filters:** Filter boards and tables by custom field values to isolate overdue SLAs or `CRITICAL` items in one click.

![Inline Editing Across Spreadsheet Table Columns](images/37-table-inline-editing.png)

---

## Manual Fields vs Auto-Calculated Formulas

Open **Project Settings -> Advanced -> Custom Fields** and click **+ New Field** (or pick one of the **1-Click Starter Presets**) to choose between manual data entry and live computation.

![Custom Fields Studio with Starter Presets and Flavor Selector](images/14-custom-fields-studio.png)

### Field Modes

Custom fields support two modes:
- **Editable Value:** Interactive per-ticket fields edited directly by project members on the ticket sidebar, spreadsheet table, and API.
- **Scripted / Computed:** Read-only calculated values computed automatically from a static scalar, a safe single-ticket formula, a compiled WebAssembly module, or an isolated container script.

### Editable Types

When you choose **Editable Value**, you can select from seven validated field types:
- `text`: Single-line strings with optional length caps, prefix, or monospace display.
- `url`: Validated hyperlinks restricted to allowed schemes (`https`) and optional host allowlists.
- `number`: Integers or decimals with precision controls and unit suffixes (such as `hrs`, `pts`, or `%`).
- `select` (`single_select`): Dropdown menu with color-coded option pills.
- `multi_select`: Tag-style multi-value selector with maximum selection limits.
- `date`: Standardized ISO calendar date picker.
- `boolean`: Toggle or checkbox with customizable true/false labels (such as `Yes` / `No`).

---

## Three Ready-to-Copy Formula Recipes

Click **+ New Field**, pick **Scripted / Computed**, set **Field Flavor** to **Formula**, and paste any of these verified expressions directly into **Script Source Code** (with or without a leading `formula:` prefix).

![Custom Field Editor Basic Configuration](images/slice5-custom-fields-editor-tier-a-desktop-1440x900-light.png)

### Recipe 1: Priority SLA Turnaround Days

Compute target SLA days directly from ticket priority:

- **Field Name:** `Priority SLA Days`
- **Identifier Slug:** `priority-sla-days`
- **Field Flavor:** `formula`
- **Output Format:** `number` (`{"maximum_fraction_digits": 0, "unit_suffix": "d", "min_value": 1, "max_value": 30}`)
- **Script Source:**
  ```python
  1 if priority == 'URGENT' else 3 if priority == 'HIGH' else 7 if priority == 'MEDIUM' else 14
  ```

### Recipe 2: Sub-Issue Progress Percentage

Show live child-task completion percentage on parent tickets and board cards:

- **Field Name:** `Sub-Issue Completion %`
- **Identifier Slug:** `sub-issue-completion`
- **Field Flavor:** `formula`
- **Output Format:** `number` (`{"maximum_fraction_digits": 1, "unit_suffix": "%", "min_value": 0.0, "max_value": 100.0}`)
- **Script Source:**
  ```python
  round((completed_sub_issue_count * 100.0) / sub_issue_count, 1) if sub_issue_count > 0 else (100.0 if state in ('DONE', 'Done') else 0.0)
  ```

### Recipe 3: SLA Breach and Risk Severity Pill

Highlight overdue or urgent tickets with a standardized color-coded risk pill:

- **Field Name:** `SLA Risk Pill`
- **Identifier Slug:** `sla-risk-pill`
- **Field Flavor:** `formula`
- **Output Format:** `severity_pill` (`{}`)
- **Script Source:**
  ```python
  {"level": "critical", "score": 9.5, "label": "SLA Breached"} if ((days_until_due is not None and days_until_due < 0) or priority == "URGENT") else ({"level": "high", "score": 7.5, "label": "Due Soon"} if ((days_until_due is not None and days_until_due <= 2) or priority == "HIGH") else {"level": "low", "score": 2.0, "label": "Within SLA"})
  ```

### Safe Formula Variables and Built-In Functions

Formulas accept both Python expressions (`a if cond else b`) and JavaScript ternaries (`cond ? a : b`, `===`, `!==`), and can reference ticket properties as either `issue.<field>` or `<field>` directly:

| Variable | Type | Description |
| :--- | :--- | :--- |
| `id` | `str` | Ticket UUID |
| `key` | `str` | Human-readable key (for example `KAN-32`) |
| `summary` | `str` | Ticket title |
| `description_markdown` | `str` | Raw Markdown body |
| `state` | `str` | Current workflow column name (for example `In Progress`) |
| `state_group` | `str` | Workflow stage category (`backlog`, `unstarted`, `started`, `completed`, `cancelled`) |
| `priority` | `str` | Uppercase priority (`URGENT`, `HIGH`, `MEDIUM`, `LOW`, `NONE`) |
| `priority_slug` | `str` | Lowercase priority slug (`urgent`, `high`, `medium`, `low`, `none`) |
| `priority_label` | `str` | Display priority label (`Urgent`, `High`, etc.) |
| `start_date` | `str` or `None` | ISO start date |
| `due_date` | `str` or `None` | ISO due date |
| `days_until_due` | `int` or `None` | Days remaining until due date (negative when overdue) |
| `blocker_count` | `int` | Count of active `BLOCKED_BY` links on the ticket |
| `sub_issue_count` | `int` | Total child sub-issues |
| `completed_sub_issue_count` | `int` | Child sub-issues in `completed` stage |
| `labels` | `list[str]` | Assigned label names |

**Allowed Functions:** `round`, `int`, `float`, `min`, `max`, `len`, `abs`, `str`. Imports, filesystem access, dunder attribute lookups, and network calls are blocked at the AST layer (`<= 64` AST nodes, depth `<= 8`).

### Choosing Between Execution Tiers

For **Scripted / Computed** fields, click **Compare Flavors** to pick the lightest execution model that fits your metric:

| Tier / Flavor | Latency Budget | Single-Container Standalone | Multi-Container Compose | Best Used For |
| :--- | :--- | :--- | :--- | :--- |
| **Scalar (`scalar`)** | `<1ms` | Supported | Supported | Static environment pins, constant labels, default release tags |
| **Formula (`formula`)** | `<5ms` | Supported | Supported | Math, SLA countdowns, conditionals, blocker flags, sub-task completion % |
| **WebAssembly (`wasm`)** | `<25ms` | Supported | Supported | Deterministic compiled C, Rust, or AssemblyScript scoring (such as CVSS 3.1/4.0) |
| **Isolated Sandbox (`nsjail`)** | `<=3,000ms` | **Gated (Unavailable)** | Supported | Cross-issue project rollups or external Git/PR lookups requiring allowlisted network egress |

**Standalone vs Multi-Container Gating:** In Single-Container Standalone mode, `scalar`, `formula`, and `wasm` run natively out of the box. Attempting to create or run an `nsjail` field in Standalone mode fails closed with HTTP `422 SANDBOX_UNAVAILABLE_IN_STANDALONE`, and the UI badges `nsjail` options with **Multi-Container Compose Required**. Imported backups keep pre-existing `nsjail` definitions inspectable until you promote to Multi-Container Compose.

---

## All Seven Supported Output Formats and Schemas

Every computed custom field validates and renders its result through one of seven built-in display styles:

![Custom Fields Structured Format Configuration](images/slice5-custom-fields-structured-format-desktop-1440x900-light.png)

### 1. `text`
Single-line string with optional prefix, max length, and monospace typography.
```json
{
  "format": "text",
  "max_length": 128,
  "prefix": "REF-",
  "monospace": true
}
```

### 2. `number`
Integer or floating-point metric with decimal precision, unit suffix, and min/max bounds.
```json
{
  "format": "number",
  "maximum_fraction_digits": 2,
  "unit_suffix": " hrs",
  "min_value": 0.0,
  "max_value": 1000.0
}
```

### 3. `badge`
Status pill with semantic color token (`neutral`, `info`, `success`, `warning`, `danger`, `accent`) and an explicit allowlist of valid labels.
```json
{
  "format": "badge",
  "color_token": "warning",
  "allowed_labels": ["LOW", "ELEVATED", "CRITICAL"]
}
```

### 4. `severity_pill`
Risk and vulnerability pill expecting `"level"` (`"low"`, `"medium"`, `"high"`, `"critical"`), optional numeric `"score"` (`0.0` to `10.0`), and optional plain-text `"label"` (up to `32` characters, zero HTML).
```json
{
  "format": "severity_pill"
}
```

### 5. `url`
Sanitized external link validated against allowed URI schemes and host suffixes.
```json
{
  "format": "url",
  "allowed_schemes": ["https"],
  "allowed_host_suffixes": ["github.com", "gitlab.com"]
}
```

### 6. `markdown_snippet`
Sanitized inline Markdown snippet rendered safely up to `2,000` characters.
```json
{
  "format": "markdown_snippet",
  "max_chars": 2000
}
```

### 7. `json_table`
Structured multi-row table rendered directly on the ticket view.
```json
{
  "format": "json_table",
  "columns": [
    {"key": "metric", "label": "Metric"},
    {"key": "value", "label": "Score"}
  ],
  "max_rows": 25
}
```

---

## Safe Dry-Run Testing with Test Execute

Never save an untested formula onto live boards. Enter any existing ticket key (such as `KAN-1`) in **Test With Issue Key** and click **Test Execute** to run your draft in memory, inspect execution latency, preview the rendered output pill, and read execution logs without writing to the database or audit ledger.

![Custom Fields Dry-Run Test Execute Results](images/53-custom-fields-test-execute.png)

You can also run dry-runs programmatically via REST:
```http
POST /api/v1/projects/{project_ref}/custom-fields/test-execute
```

---

## Advanced Scripts and Two-Admin MFA Sign-Off

When simple formulas are not enough, administrators in Multi-Container Compose deployments can compile deterministic **WebAssembly (`wasm`)** modules or run **Linux container (`nsjail`)** scripts for cross-project rollups or external API metadata.

```python
# Tier B nsjail container Python script (isolated Linux namespaces)
import json
import sys

def main():
    try:
        data = json.loads(sys.stdin.read())
        issue = data.get("issue", {})
        print(json.dumps(len(issue.get("summary", ""))))
    except Exception as e:
        print(json.dumps({"error": str(e)}))

if __name__ == "__main__":
    main()
```

### Dual-Control Escalation Approval

By default, custom fields stay strictly inside a single **PROJECT** using the **INVOKING_USER** permissions. If a field needs to read across a **WORKSPACE** or **SERVER**, or execute with elevated service-principal authority (**PROJECT_ADMIN_SP** or **SERVER_ADMIN_SP**), 👍kanban enforces two-person cryptographic sign-off:

![Custom Fields Escalation and Security Approvals Panel](images/52-custom-fields-dual-control.png)

1. Configure your field in **Custom Fields Studio** (`/projects/<PROJECT_KEY>/settings/custom-fields`) and switch **Target Scope** to `WORKSPACE` or `SERVER` (or **Credential Mode** to `PROJECT_ADMIN_SP` / `SERVER_ADMIN_SP`).
2. Test your script with **Test Execute**, then save to submit an escalation approval request (`Pending approval`).
3. A second administrator at the required target tier (`WORKSPACE_ADMIN` or `SERVER_ADMIN`) inspects the script hash (`SHA256`), scope, and amber blast-radius warning, checks the acknowledgment box, clicks **Approve Escalation**, and completes fresh multi-factor verification (**AAL2** Passkey or TOTP) before the field activates.

---

## Custom Field Editor Controls Reference

### Display Name
Human-readable label shown on ticket sidebars, Kanban cards, and Table View column headers.

### Slug
Unique ASCII identifier (`a-z`, `0-9`, `-`) used in API payloads, query filters, and URL references.

### Flavors
Calculation engine for scripted fields: `scalar` (`<1ms`), `formula` (`<5ms`), `wasm` (`<25ms`), or `nsjail` (`<=3,000ms`, Multi-Container Compose only).

### Output Formats
Validated display schema applied to calculated output: `text`, `number`, `badge`, `severity_pill`, `url`, `markdown_snippet`, or `json_table`.

### Format Metadata
JSON configuration controlling precision, unit suffixes, badge color tokens, allowed labels, URL host allowlists, and table columns.

### Script Source
Formula expression, Base64/built-in WebAssembly reference, or sandboxed Python script evaluated on the server (never executed in the browser).

### Sandbox Tier
Selects between in-process WebAssembly (`wasm` / Tier A) and isolated Linux container namespaces (`nsjail` / Tier B).

### Target Scope
Tenant boundary accessible during computation: `PROJECT`, `WORKSPACE`, or `SERVER`.

### Credential Mode
Execution identity used during evaluation: `INVOKING_USER` (default least privilege), `PROJECT_ADMIN_SP`, or `SERVER_ADMIN_SP`.

### Egress Allowlist
Explicit allowlist of outbound hosts permitted for `nsjail` Tier B scripts. Network access is disabled by default.

### AAL2 Stepup
Administrative field edits, scope escalations, and approvals require fresh multi-factor authentication (Passkey or TOTP verified within `900` seconds).

### Approvals
Cryptographic dual-control sign-off workflow tracking pending, approved, and tamper-revoked escalations across `WORKSPACE` and `SERVER` boundaries.
