# [Guide] How to Use Custom Fields

Custom Fields extend your projects and issues with dynamic calculations, computed business metrics, compliance indicators, and metadata without modifying the core database schema or writing custom server plugins.

This comprehensive guide covers how Custom Fields work, where their values surface across the UI, how to choose the right execution tier for your deployment mode (Standalone vs Multi-Container Compose), step-by-step walkthroughs with copy-paste examples, and the required governance and dual-control approval workflows.

---

## 1. What Custom Fields Do and Where Values Appear

Custom Fields allow project administrators and server administrators to attach computed or scalar attributes to issues. Whenever an issue is viewed, edited, or evaluated in a workflow, Custom Fields are resolved and formatted according to their output specifications.

![Custom Fields Studio - Desktop Light](images/slice5-custom-fields-studio-desktop-1440x900-light.png)

Custom field values automatically surface across the following surfaces in the web interface:

- **Issue Properties Rail:** Located in the right sidebar of the issue detail screen. Displays the custom field label, current value (formatted as text, number, badge, severity pill, link, markdown snippet, or table), and cache status with an instant recalculate trigger.
- **Table View:** Embedded as sortable, custom columns in the project Table View. Allows rapid scanning and comparison of computed metrics (such as SLA deadlines or sub-issue progress percentages) across dozens of work items.
- **Board Cards:** Rendered as compact badges, severity pills, or monospace tags directly on Kanban board cards, providing immediate visual cues to team members during daily standups and cycle reviews.
- **Filters and Search:** Filter work items by custom field values, enabling targeted views such as finding all issues with a `CRITICAL` severity pill or projects with overdue SLA days.

---

## 2. Choosing Between Execution Tiers

👍kanban provides four distinct execution tiers for custom fields, balanced across performance, security isolation, and deployment modes:

![Custom Fields Editor Tier A](images/slice5-custom-fields-editor-tier-a-desktop-1440x900-light.png)

| Tier | Engine / Flavor | Latency Budget | Standalone Mode | Multi-Container Compose | Best Used For |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Scalar** | Static metadata | `<1ms` | Supported | Supported | Static tags, manual attributes, default strings, constant numbers |
| **Safe Formula** | In-process Python AST | `<5ms` | Supported | Supported | Math, date arithmetic, conditionals, sub-issue rollups, SLA days |
| **WebAssembly** | `wasmtime` runtime | `<25ms` | Supported | Supported | Compiled C, Rust, or AssemblyScript logic with strict memory sandboxing |
| **Isolated Sandbox** | `nsjail` Linux container | `<250ms` | **Gated (Unavailable)** | Supported | Complex Python/Rust scripts requiring full network egress allowlists or multi-entity queries |

### Standalone Mode vs Multi-Container Compose Gating

In **Standalone mode** (running via a single container or single process):
- `Scalar`, `Safe Formula`, and `WebAssembly (wasmtime)` run natively out of the box with zero external dependencies.
- `Isolated Sandbox (nsjail)` is **fail-closed and rejected**. Attempting to create or execute an `nsjail` custom field in Standalone mode returns an actionable HTTP `422 SANDBOX_UNAVAILABLE_IN_STANDALONE` error recommending `scalar`, `formula`, or `wasm`. In the web editor and preset gallery, `nsjail` options are disabled and badged with `Multi-Container Compose Required`.
- **Pre-existing nsjail fields:** If you import a workspace backup containing pre-existing `nsjail` fields into Standalone mode, definitions remain inspectable and editable, with an informational warning banner reminding you that multi-container compose is required for execution.
- **Promoting to Multi-Container:** To unlock `nsjail` container sandboxes, promote your installation to multi-container compose via the administrator portal at `/admin/standalone` or follow the Production Promotion and Backup Runbook.

---

## 3. Step-by-Step Walkthroughs and Copy-Paste Examples

### Example 1: Priority SLA Days (Safe Formula)

Compute the remaining service level agreement (SLA) target turnaround days based on the issue priority.

- **Name:** Priority SLA Days
- **Slug:** `priority-sla-days`
- **Flavor / Tier:** Safe Formula (`formula`)
- **Target Scope:** `PROJECT`
- **Formula Expression:**
  ```python
  1 if priority == 'URGENT' else 3 if priority == 'HIGH' else 7 if priority == 'MEDIUM' else 14
  ```
- **Output Format:** `number`
- **Format Metadata JSON:**
  ```json
  {
    "format": "number",
    "maximum_fraction_digits": 0,
    "unit_suffix": "d",
    "min_value": 1,
    "max_value": 30
  }
  ```

### Example 2: Sub-Issue Progress Percentage (Safe Formula)

Calculate the completion percentage of sub-issues for epic or parent issue tracking.

- **Name:** Sub-Issue Progress %
- **Slug:** `sub-issue-progress`
- **Flavor / Tier:** Safe Formula (`formula`)
- **Target Scope:** `PROJECT`
- **Formula Expression:**
  ```python
  round((completed_sub_issue_count * 100.0) / sub_issue_count, 1) if sub_issue_count > 0 else 100.0
  ```
- **Output Format:** `number`
- **Format Metadata JSON:**
  ```json
  {
    "format": "number",
    "maximum_fraction_digits": 1,
    "unit_suffix": "%",
    "min_value": 0.0,
    "max_value": 100.0
  }
  ```

### Example 3: CVSS Severity Pill (Safe Formula / Dynamic Severity)

Map issue priority and due date urgency to a standardized security vulnerability pill.

- **Name:** Incident Severity Pill
- **Slug:** `incident-severity-pill`
- **Flavor / Tier:** Safe Formula (`formula`)
- **Target Scope:** `PROJECT`
- **Formula Expression:**
  ```python
  {"level": "critical", "score": 9.5, "label": "Critical"} if priority == "URGENT" else ({"level": "high", "score": 8.0, "label": "High"} if priority == "HIGH" else ({"level": "medium", "score": 5.0, "label": "Medium"} if priority == "MEDIUM" else {"level": "low", "score": 2.0, "label": "Low"}))
  ```
- **Output Format:** `severity_pill`
- **Format Metadata JSON:**
  ```json
  {
    "format": "severity_pill"
  }
  ```

### Example 4: Total Project Issues Rollup (WebAssembly or Multi-Container nsjail)

Roll up total project issues and blockers using WebAssembly or Multi-Container nsjail.

- **Name:** Total Project Issues
- **Slug:** `total-project-issues`
- **Flavor / Tier:** WebAssembly (`wasm`) or Isolated Sandbox (`nsjail` in Multi-Container Compose)
- **Target Scope:** `PROJECT` (or `WORKSPACE` with AAL2 dual control)
- **Execution Script / Module:**
  ```python
  # Tier B nsjail container Python script (isolated Linux namespaces)
  import json
  import sys

  def main():
      try:
          data = json.loads(sys.stdin.read())
          issue = data.get("issue", {})
          print(json.dumps(1))
      except Exception as e:
          print(json.dumps({"error": str(e)}))

  if __name__ == "__main__":
      main()
  ```
- **Output Format:** `number`
- **Format Metadata JSON:**
  ```json
  {
    "format": "number",
    "maximum_fraction_digits": 0,
    "unit_suffix": " issues"
  }
  ```

---

## 4. All Seven Supported Output Formats and Schemas

Every custom field produces output formatted according to one of seven canonical schemas:

![Custom Fields Structured Format](images/slice5-custom-fields-structured-format-desktop-1440x900-light.png)

### 1. `text`
Single-line formatted string with optional prefix and monospace font.
```json
{
  "format": "text",
  "max_length": 128,
  "prefix": "REF-",
  "monospace": true
}
```

### 2. `number`
Floating point or integer numeric value with precision limits, suffix, and range bounds.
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
Visual status badge with color token and strict label allowlist. Supported color tokens: `neutral`, `info`, `success`, `warning`, `danger`, `accent`.
```json
{
  "format": "badge",
  "color_token": "success",
  "allowed_labels": ["Passed", "Failed", "In Progress", "Pending"]
}
```

### 4. `severity_pill`
Standardized vulnerability and risk assessment pill. Accepts a dictionary with a required `"level"` (`"low"`, `"medium"`, `"high"`, `"critical"`), and optional numeric `"score"` (finite float between `0.0` and `10.0`) and optional `"label"` (string of at most 32 characters without HTML markup).
```json
{
  "format": "severity_pill"
}
```

### 5. `url`
Sanitized hyperlink validated against allowed schemes and host suffixes.
```json
{
  "format": "url",
  "allowed_schemes": ["https"],
  "allowed_host_suffixes": ["github.com", "gitlab.com"]
}
```

### 6. `markdown_snippet`
Sanitized canonical Markdown snippet rendered inline up to 2000 characters.
```json
{
  "format": "markdown_snippet",
  "max_chars": 2000
}
```

### 7. `json_table`
Structured 2-dimensional tabular data rendered directly in the issue details view.
```json
{
  "format": "json_table",
  "columns": [
    {"key": "test_name", "label": "Test Suite"},
    {"key": "duration_ms", "label": "Duration (ms)"},
    {"key": "status", "label": "Status"}
  ],
  "max_rows": 25
}
```

---

## 5. Safe Formula Context Reference

When writing Safe Formulas, expressions have access to the active issue attributes without executing arbitrary code:

| Variable | Type | Description |
| :--- | :--- | :--- |
| `id` | `str` | Issue unique identifier (UUID) |
| `key` | `str` | Human-readable issue key (e.g. `KAN-32`) |
| `summary` | `str` | Issue title / summary |
| `description_markdown` | `str` | Raw Markdown body of the issue |
| `state` | `str` | Name of current workflow state (e.g. `In Progress`) |
| `state_group` | `str` | Workflow state category (`backlog`, `unstarted`, `started`, `completed`, `cancelled`) |
| `priority` | `str` | Normalized uppercase priority (`URGENT`, `HIGH`, `MEDIUM`, `LOW`, `NONE`) |
| `priority_slug` | `str` | Lowercase priority slug (`urgent`, `high`, `medium`, `low`, `none`) |
| `priority_label` | `str` | Display label of priority (`Urgent`, `High`, etc.) |
| `start_date` | `str` or `None` | ISO-formatted start date |
| `due_date` | `str` or `None` | ISO-formatted due date |
| `days_until_due` | `int` or `None` | Days until due date (negative values indicate overdue) |
| `blocker_count` | `int` | Number of active blocking dependencies on this issue |
| `sub_issue_count` | `int` | Total count of child sub-issues |
| `completed_sub_issue_count`| `int` | Count of sub-issues in `completed` state group |
| `labels` | `list[str]` | List of tag names assigned to the issue |

### Safe Built-in Functions
Safe formulas allow standard deterministic operations: `round`, `int`, `float`, `min`, `max`, `len`, `abs`, `str`. Arbitrary imports, file system access, and network sockets are strictly prohibited at the Python AST parser layer.

---

## 6. Testing, Dry-Running, and Scope Escalation

### Dry-Running with Test Execute
Before saving any custom field definition, use the **Test Execute** button in the Custom Field Definition Editor or send a POST request to:
```http
POST /api/v1/projects/{project_ref}/custom-fields/test-execute
```
This evaluates your formula or script against a mock issue payload or existing issue key in memory without persisting values or polluting the audit ledger. In Standalone mode, Test Execute verifies that your script does not request unavailable sandbox tiers.

### Scope Escalation and AAL2 Dual-Control Approval
Custom fields can be scoped at three tiers:
- **`PROJECT` Scope:** Can only read and affect issues within the parent project. Requires Project Administrator privileges.
- **`WORKSPACE` Scope:** Can read issues across all projects in the workspace.
- **`SERVER` Scope:** Global fields available across all workspaces.

![Custom Fields Dual Control Escalation](images/slice5-custom-fields-escalation-dual-control-desktop-1440x900-light.png)

**Dual-Control Governance:** Escalating a custom field definition from `PROJECT` to `WORKSPACE` or `SERVER` scope (or running with elevated Service Account credentials rather than `INVOKING_USER`) requires cryptographic approval by an administrator of that target tier with active Authenticator Assurance Level 2 (AAL2 / WebAuthn / TOTP) session elevation.

### Step-by-Step Guide: Authoring & Requesting Dual-Control Custom Scripted Fields

1. **Navigate to Custom Fields Studio:** Open `/projects/<PROJECT_KEY>/settings/custom-fields` and click **`New Custom Field`**.
2. **Configure Baseline Attributes:**
   - Set **Display Name** (e.g. `Cross-Project Security Compliance Score`).
   - Define **Field Slug** (`cross-proj-sec-score`).
   - Select **Flavor / Tier** (e.g. `formula` or `wasm`).
   - Set **Output Format** to `severity_pill` or `number`.
3. **Select Elevated Scope / Service Account:**
   - In the **Target Scope Tier** dropdown, select `WORKSPACE` or `SERVER`.
   - Optionally toggle **Credential Mode** to `SERVICE_ACCOUNT` if the script must run under service authority.
   - The UI immediately renders an amber unmissable **Dual-Control Escalation Banner** warning of the expanded tenant blast radius.
4. **Draft and Test Execute:**
   - Author your formula expression or compiled module.
   - Click **`Test Execute`** to verify execution in memory against sample payloads.
5. **Submit Escalation Request:**
   - Click **`Save & Request Escalation`**.
   - An escalation proposal is created and dispatched to the approval queue with pending status.
6. **Independent Admin Review & Cryptographic Approval:**
   - A distinct Workspace or Server Administrator opens `/projects/<PROJECT_KEY>/settings/custom-fields` (or the Escalation Approvals panel).
   - The reviewer inspects script source, requested scope, credential mode, and blast radius.
   - The reviewer clicks **`Approve Escalation`** and provides fresh Authenticator Assurance Level 2 (AAL2) credentials (biometric Passkey, hardware FIDO2 key, or 6-digit TOTP code).
   - Upon AAL2 verification, the approval is cryptographically sealed, logged in the activity ledger, and the escalated custom field activates immediately.

---

## Custom Field Configuration Attributes and Controls

<a id="display-name"></a>
### Display Name (`#display-name`)
The human-readable title of the custom field shown on ticket property rails, board cards, and table columns.

<a id="slug"></a>
### Field Slug (`#slug`)
The unique, URL-safe ASCII identifier used in formulas, API payloads, and query filters.

<a id="flavors"></a>
### Field Flavors (`#flavors`)
Determines the underlying calculation mechanism: `scalar`, `formula`, `wasm`, or `nsjail`.

<a id="sandbox-tier"></a>
### Execution Sandbox Tier (`#sandbox-tier`)
Selects between in-process WebAssembly (`wasmtime` Tier A) and containerized Linux namespaces (`nsjail` Tier B). In Standalone mode, `nsjail` is gated.

<a id="credential-mode"></a>
### Ephemeral Credential Mode (`#credential-mode`)
Specifies whether the field executes with `INVOKING_USER` permissions or elevated `SERVICE_ACCOUNT` credentials.

<a id="target-scope"></a>
### Target Scope Tier (`#target-scope`)
Controls the tenant boundary accessible to the custom field: `PROJECT`, `WORKSPACE`, or `SERVER`.

<a id="output-formats"></a>
### Output Formats (`#output-formats`)
Canonical schema used to format and validate the output: `text`, `number`, `badge`, `severity_pill`, `url`, `markdown_snippet`, or `json_table`.

<a id="format-metadata"></a>
### Format Metadata Configuration (`#format-metadata`)
JSON metadata configuring format-specific options such as decimal precision, color tokens, and table column schemas.

<a id="script-source"></a>
### Custom Script Source (`#script-source`)
The Python AST expression, compiled WebAssembly module, or sandboxed script implementing the field calculation.

<a id="egress-allowlist"></a>
### Network Egress Allowlist (`#egress-allowlist`)
Explicit list of destination hosts accessible to `nsjail` tier scripts. Network access is disabled by default via `CLONE_NEWNET`.

<a id="aal2-stepup"></a>
### Mandatory AAL2 Step-Up (`#aal2-stepup`)
Administrative modifications and scope escalations require recent multi-factor authentication (AAL2 verified within 900 seconds).

<a id="approvals"></a>
### Dual-Control Cryptographic Approvals (`#approvals`)
Escalating a field to workspace or server scope requires explicit cryptographic signing and approval by an administrator of that target tier.
