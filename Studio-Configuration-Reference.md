# [Informational] Studio Configuration Reference

Authoritative technical reference specification for all configuration attributes, execution tiers, and administrative controls across all 14 👍kanban Studios.

---

## 1. Workspace Studio
The Workspace Studio (`/workspaces/:ws/settings` or `/admin/workspace-settings`) manages top-level tenant policies, display metadata, session lifetimes, trash retention, export permissions, and air-gap network boundaries under strict AAL2 authentication.

![Workspace Settings General - Desktop Light](images/slice5-workspace-settings-general-desktop-1440x900-light.png)
![Workspace Settings General - Desktop Dark](images/slice5-workspace-settings-general-desktop-1440x900-dark.png)
![Workspace Settings General - Tablet Landscape](images/slice5-workspace-settings-general-tablet-landscape-1024x768.png)
![Workspace Settings General - Tablet Portrait](images/slice5-workspace-settings-general-tablet-portrait-768x1024.png)
![Workspace Settings General - Mobile Portrait](images/slice5-workspace-settings-general-mobile-portrait-390x844.png)
![Workspace Settings Nested Groups](images/slice5-workspace-settings-groups-nested-desktop-1440x900-light.png)
![Workspace Settings Trash Retention](images/slice5-workspace-settings-trash-retention-desktop-1440x900-light.png)

### Workspace Studio Configuration Table

| Field Name | What It Controls | Allowed Values / Format | Default | Security / Operational Impact |
| :--- | :--- | :--- | :--- | :--- |
| `name` | Canonical internal name of the workspace | UTF-8 String (1 to 200 characters) | Required at provisioning | Tenant root identifier in PostgreSQL RLS context |
| `slug` | URL-safe workspace slug used in REST routing and browser paths | Lowercase alphanumeric ASCII with hyphens (2 to 63 chars) | Derived from name | Immutable tenant boundary in database session context |
| `display_name` | Human-readable workspace title displayed in navigation header | UTF-8 String (1 to 80 characters) | `"Workspace"` | Visible across topbar, breadcrumbs, and notification emails |
| `default_project_visibility` | Baseline privacy level assigned to newly initialized projects | `"private"`, `"workspace"` | `"private"` | Prevents accidental cross-project disclosure in multi-team workspaces |
| `session_idle_timeout_min` | Inactivity window before user session transitions to stale | Integer between 5 and 720 minutes | 60 | Enforces local re-authentication after inactivity period |
| `session_absolute_timeout_min` | Maximum lifetime of an authentication session cookie | Integer between 60 and 10080 minutes | 720 (12h) | Requires full re-login upon absolute expiration |
| `trash_retention_days` | Duration soft-deleted items remain in Trash before permanent purge | Integer between 7 and 365 days | 30 | Governs compliance data retention and recovery windows |
| `mcp_key_max_ttl_days` | Maximum validity period permitted for minted MCP API keys | Integer between 1 and 365 days | 90 | Caps autonomous agent credential lifetimes |
| `air_gap_mode` | Strict isolation mode blocking external cloud AI and external egress | Boolean (`true` / `false`) | `false` | When active, restricts AI execution strictly to local Ollama and on-prem runners |
| `default_skip_loaded_sequence_numbers` | Agent-Safe Sequence Numbering policy toggle | Boolean (`true` / `false`) | `false` | Skips culturally and technically loaded sequence numbers (`13`, `69`, `88`, `404`, `420`, `666`, `1337`, `1488`) during issue sequence allocation |
| `issue_export_enabled` | Allows exporting work items to JSON or CSV archives | Boolean (`true` / `false`) | `true` | Controlled data exfiltration prevention |
| `issue_export_allowed_roles` | Explicit RBAC roles permitted to export work item data | List of role strings (`"workspace_admin"`, `"project_admin"`, `"member"`, `"guest"`) | `["workspace_admin", "project_admin", "member"]` | Restricts bulk export capability to authorized team members |
| `issue_import_enabled` | Allows lossless ingestion from external trackers | Boolean (`true` / `false`) | `true` | Gates administrative bulk ingestion workflows |
| `report_export_enabled` | Allows exporting statistical flow reports and audit logs | Boolean (`true` / `false`) | `true` | Governs access to compliance and telemetry exports |
| `report_export_allowed_roles` | Roles allowed to download statistical flow telemetry | List of role strings (`"ADMIN"`, `"MEMBER"`) | Both roles | Prevents unauthorized aggregation of engineering velocity data |

### Setting-by-Setting Technical Paragraphs (Workspace Settings)

- **name:** Internal database name representing the workspace tenant in PostgreSQL. Required during bootstrap and immutable across standard operation, binding the tenant scope for Row-Level Security policies.
- **slug:** URL-safe ASCII slug identifying the tenant in REST API endpoints (`/api/v1/workspaces/{slug}`) and browser URL routes (`/{slug}/projects`). Must be between 2 and 63 alphanumeric characters and hyphens.
- **display_name:** The human-facing label rendered on topbars, page document titles, mobile shells, and notification cards. Supports UTF-8 strings up to 80 characters with full internationalization.
- **default_project_visibility:** Sets the default privacy tier assigned when users create new projects. Options are `"private"` (accessible strictly to explicitly invited members and project administrators, default) or `"workspace"` (visible to all authenticated workspace members).
- **session_idle_timeout_min:** Controls how long an idle user session remains active before requiring step-up authentication or PIN challenge. Configurable from 5 minutes to 720 minutes (12 hours), with a standard enterprise default of 60 minutes.
- **session_absolute_timeout_min:** Hard maximum duration for any active session cookie regardless of user activity. Configurable between 60 minutes (1 hour) and 10080 minutes (7 days), defaulting to 720 minutes (12 hours).
- **trash_retention_days:** Defines how many days soft-deleted work items, docs, stickies, and cycles reside in the Trash Studio (`/trash`) before being permanently purged by the background vacuum worker. Values range from 7 to 365 days (default 30 days).
- **mcp_key_max_ttl_days:** Upper boundary enforced when administrators or developers mint Model Context Protocol (MCP) scoped tokens. The backend rejects any key creation request specifying a TTL exceeding this configured cap (1 to 365 days, default 90 days).
- **air_gap_mode:** When set to `true`, 👍kanban activates zero-external-egress enforcement. All outbound requests to cloud AI providers (OpenAI, Gemini) and remote webhooks are fail-closed blocked at the transport layer, restricting agent pipelines exclusively to LAN Ollama servers and local CLI runners.
- **default_skip_loaded_sequence_numbers:** An Agent-Safe Sequence Numbering policy flag. When enabled, the sequence allocator automatically skips culturally and technically loaded issue sequence numbers (`13`, `69`, `88`, `404`, `420`, `666`, `1337`, `1488`) during work item creation (DB/API default `false`).
- **issue_export_enabled:** Master toggle for work item data extraction. Disabling this flag blocks `/api/v1/projects/{project}/issues/export` across both the REST API and the web interface to prevent bulk data exfiltration.
- **issue_export_allowed_roles:** Role allowlist determining who can trigger issue exports. Configurable with combinations of `"workspace_admin"`, `"project_admin"`, `"member"`, and `"guest"`, defaulting to `["workspace_admin", "project_admin", "member"]` (3 roles, excluding guest accounts).
- **issue_import_enabled:** Administrative toggle governing data ingestion from external platforms (Plane, Jira, GitHub, Linear). Disabling this blocks `/api/v1/admin/imports` to preserve data integrity during audit periods.
- **report_export_enabled:** Controls whether statistical flow telemetry, Monte Carlo lead-time forecasts, and velocity percentiles can be downloaded as CSV or JSON payloads.
- **report_export_allowed_roles:** Specifies the minimum permission tier required to export engineering flow reports (options include `"ADMIN"` and `"MEMBER"`).

### Step-by-Step Guide: Configuring Workspace Policies and Trash Retention

1. **Access Workspace Settings:** Click your avatar or the settings cog in the top navigation bar and select **Workspace Settings** (or navigate directly to `/workspaces/<slug>/settings`).
2. **Review General Policies:** In the General tab, update your Display Name, verify the Workspace Slug, and select the Default Project Visibility (`Private` or `Workspace`).
3. **Configure Session Security:** Under Session Lifetimes, configure Session Idle Timeout (e.g. 60 minutes) to force re-authentication for unattended terminals, and set Session Absolute Timeout (e.g. 720 minutes / 12 hours) to mandate periodic credential rotation.
4. **Tune Compliance & Trash Retention:** In the Data Lifecycle & Trash card, adjust Trash Retention Days between 7 and 365 days (default 30 days). Soft-deleted work items remain recoverable in Trash for this duration before automated irreversible purging.
5. **Manage Air-Gap and Export Restrictions:** If operating in a sovereign or disconnected environment, toggle Air-Gap Mode to ON to restrict agent and runner execution to LAN hosts. Review Allowed Export Roles to govern bulk data extraction.
6. **Save Changes:** Click **Save Settings** to persist the configuration to the database and audit ledger. Changes take effect across the workspace immediately.

---

## 2. Project Studio & Personal Settings
The Project Studio (`/projects/:proj/settings`) configures project workflows, custom status states, WIP limits, priority emojis, labels, and two-stage project deletion. Personal Settings (`/settings` or `/profile`) manages user profiles, canonical timezones, custom avatars, password rotation, Passkeys, TOTP 2FA, recovery codes, and external identity linking.

![Project Settings Priorities - Desktop Light](images/slice5-project-settings-priorities-desktop-1440x900-light.png)
![Project Settings Priorities - Desktop Dark](images/slice5-project-settings-priorities-desktop-1440x900-dark.png)
![Project Settings Priorities - Tablet Landscape](images/slice5-project-settings-priorities-tablet-landscape-1024x768.png)
![Project Settings Priorities - Tablet Portrait](images/slice5-project-settings-priorities-tablet-portrait-768x1024.png)
![Project Settings Priorities - Mobile Portrait](images/slice5-project-settings-priorities-mobile-portrait-390x844.png)
![Project Settings WIP Limits - Desktop Light](images/slice5-project-settings-wip-limits-desktop-1440x900-light.png)
![Project Settings WIP Limits - Desktop Dark](images/slice5-project-settings-wip-limits-desktop-1440x900-dark.png)
![Project Settings WIP Limits - Tablet Landscape](images/slice5-project-settings-wip-limits-tablet-landscape-1024x768.png)
![Project Settings WIP Limits - Tablet Portrait](images/slice5-project-settings-wip-limits-tablet-portrait-768x1024.png)
![Project Settings WIP Limits - Mobile Portrait](images/slice5-project-settings-wip-limits-mobile-portrait-390x844.png)
![Project Settings Danger Zone - Desktop Light](images/slice5-project-settings-danger-zone-desktop-1440x900-light.png)
![Project Settings Danger Zone - Desktop Dark](images/slice5-project-settings-danger-zone-desktop-1440x900-dark.png)
![Project Settings Danger Zone - Tablet Landscape](images/slice5-project-settings-danger-zone-tablet-landscape-1024x768.png)
![Project Settings Danger Zone - Tablet Portrait](images/slice5-project-settings-danger-zone-tablet-portrait-768x1024.png)
![Project Settings Danger Zone - Mobile Portrait](images/slice5-project-settings-danger-zone-mobile-portrait-390x844.png)

### Project Studio Configuration Table

| Field Name | What It Controls | Allowed Values / Format | Default | Security / Operational Impact |
| :--- | :--- | :--- | :--- | :--- |
| `name` | Human-readable project display name | UTF-8 String (1 to 120 characters) | Required at creation | Scoped to workspace; surfaced in topbars and command palette |
| `key` | Issue identifier prefix (e.g. `KAN`, `CORE`) | Uppercase ASCII alphanumeric `^[A-Z][A-Z0-9]{1,9}$` (2 to 10 chars) | Required at creation | Immutable; generates unique issue keys across all surfaces |
| `state_name` | Name of workflow state (e.g. `In Progress`) | UTF-8 String (1 to 64 characters) | Required | Displayed on board columns, list groupings, and peek drawers |
| `group` | Lifecycle category mapping | `"backlog"`, `"unstarted"`, `"started"`, `"completed"`, `"cancelled"` | Required | Drives cycle velocity metrics, burn-downs, and SLA calculations |
| `color_hex` | Hexadecimal color accent for state badge | 7-character hex code (`^#[0-9A-Fa-f]{6}$`) | `#3B82F6` | Provides distinct visual identification across board and table views |
| `sort_order` | Execution ordering of states across the board | Integer (0 to 1000) | `0` | Controls horizontal board lane arrangement and transition flow |
| `is_default` | Default state assigned to newly created issues | Boolean (`true` / `false`) | `false` | Exactly one state per project can be designated default |
| `wip_soft_limit` | Warning threshold for work-in-progress cards | Integer between 1 and 999 (or `null`) | `null` (None) | Renders subtle amber capacity warnings when column count is exceeded |
| `wip_hard_limit` | Strict blocking limit for work-in-progress cards | Integer between 1 and 999 (or `null`) | `null` (None) | Disallows moving or creating cards into lane when limit is reached |
| `priority_slug` | Normalized priority key (e.g. `urgent`, `high`) | Lowercase regex `^[a-z][a-z0-9_-]{0,31}$` | Required | Standardized priority value used in query filters and formula AST |
| `priority_label` | Human-readable priority label with emoji | UTF-8 String (1 to 64 characters) | Required | Displayed on card badges, priority dropdowns, and peek rails |
| `exclusive_group` | Mutual exclusion category for label grouping | Lowercase regex `^[a-z0-9][a-z0-9_-]{0,31}$` | `null` (Optional) | Enforces single-selection among conflicting tags (e.g. `env:prod`) |

### Setting-by-Setting Technical Paragraphs (Project Settings)

- **name:** The project name displayed across navigation breadcrumbs, issue peek drawers, and workspace summary cards. Scoped strictly to the active workspace (max 120 characters).
- **key:** The immutable uppercase prefix key identifying work items within this project (e.g. `KAN` generates `KAN-1`, `KAN-2`). Validated against `^[A-Z][A-Z0-9]{1,9}$` (between 2 and 10 alphanumeric characters).
- **state_name:** The human-facing title of a workflow state (e.g. `Backlog`, `In Progress`, `Code Review`, `Done`). Renaming a state immediately reflects across all active cards without modifying historical audit events.
- **group:** The canonical lifecycle category to which the state belongs (`backlog`, `unstarted`, `started`, `completed`, `cancelled`). Group mapping is fundamental: cycle burndowns, cumulative flow diagrams, and throughput percentiles aggregate work based on group identity.
- **color_hex:** A 7-character hexadecimal color string (`#RRGGBB`) applied to column lane headers, state pills, and board drop zones to ensure high contrast and immediate readability.
- **sort_order:** An integer specifying the left-to-right presentation order of board columns and workflow dropdowns. Lower numbers appear earlier in the delivery lifecycle.
- **is_default:** Designates the initial workflow state automatically assigned when a contributor quick-creates an issue without specifying a state. Exactly one state per project can be default.
- **wip_soft_limit:** An advisory Work-In-Progress limit for Kanban columns (1 to 999). When the active card count exceeds this number, the column header displays an amber count badge (`5/4 WIP`) without preventing drops.
- **wip_hard_limit:** A strict Work-In-Progress enforcement threshold (1 to 999). When reached, further card drops or status changes targeting this column are rejected at the API boundary (`422 WIP_LIMIT_EXCEEDED`). Must be greater than or equal to `wip_soft_limit`.
- **priority_slug:** Machine-readable identifier for priority tiers (`urgent`, `high`, `medium`, `low`, `none`). Used in Safe Formula evaluations, MCP tool queries, and REST search filters.
- **priority_label:** The user-facing priority string, typically combining an expressive semantic emoji and clear text (e.g. `🔴 Urgent`, `🟠 High`, `🟡 Medium`, `🔵 Low`).
- **exclusive_group:** An optional label category constraint. When applied to tags (e.g. `tier:free`, `tier:pro`), applying one tag from the group automatically removes any previously attached tags in that same exclusive group.

### Step-by-Step Guide: Setting Project WIP Limits and Workflow States

1. **Navigate to Project Settings:** Open your target project (e.g. `/projects/KAN`) and click **Settings** in the project sidebar.
2. **Open Workflow States Studio:** Select the **States** tab to view all currently configured workflow states grouped by lifecycle phase.
3. **Add or Edit a State:** Click **+ Add State** or click the edit icon on an existing state row. Specify the State Name (e.g. `In Review`), assign the Lifecycle Group (`started` for active work, `completed` for resolved work), choose an Accent Color, and check Make Default if newly created tickets should land in this column.
4. **Configure WIP Limits:** Enter a Soft WIP Limit (e.g. `4`) to flag column congestion, and enter a Hard WIP Limit (e.g. `6`) if your team enforces strict pull-based flow and prohibits card overloading (`wip_soft_limit <= wip_hard_limit`).
5. **Reorder Board Columns:** Drag states up and down using the grip handle to adjust their execution sort order from left to right.
6. **Save Changes:** Click **Save States** to persist the configuration. Board columns update immediately across all connected WebSockets.

---

### Personal Settings
The Personal Settings Studio (`/settings` or `/profile`) provides comprehensive user identity self-service, including canonical timezone localization, avatar upload with automatic sanitization and cropping, password rotation with server-admin entropy rules, WebAuthn Passkeys, TOTP two-factor authentication, one-time emergency recovery codes, and external OIDC/LDAP identity account linking.

![Personal Settings - Desktop Light](images/slice5-personal-settings-desktop-1440x900-light.png)
![Personal Settings - Desktop Dark](images/slice5-personal-settings-desktop-1440x900-dark.png)
![Personal Settings - Tablet Landscape](images/slice5-personal-settings-tablet-landscape-1024x768.png)
![Personal Settings - Tablet Portrait](images/slice5-personal-settings-tablet-portrait-768x1024.png)
![Personal Settings - Mobile Portrait](images/slice5-personal-settings-mobile-portrait-390x844.png)

### Personal Settings Configuration Table

| Field Name | What It Controls | Allowed Values / Format | Default | Security / Operational Impact |
| :--- | :--- | :--- | :--- | :--- |
| `display_name` | Public user profile name displayed to colleagues | UTF-8 String (1 to 120 characters) | User's full name | Sanitized against invisible Unicode characters and control codes |
| `timezone` | Canonical IANA timezone used for date formatting | 15 canonical timezones (e.g. `America/New_York`, `UTC`) | `UTC` | Localizes ticket creation, audit timestamps, and SLA due date displays |
| `avatar` | User profile photograph or custom avatar | PNG, JPEG, or WebP image file (<= 2 MiB) | Default letter icon | Re-encoded server-side via Pillow; SVG uploads rejected fail-closed |
| `current_password` | Verification of existing credentials before password update | String matching current password | Required on change | Prevents unauthorized password changes on unattended sessions |
| `new_password` | Updated local authentication password | Min 12 chars (Min 14 for Server Admins) | User-supplied | Salted and hashed via Argon2id with server-side pepper |
| `passkeys` | FIDO2 / WebAuthn biometric security keys | Platform (Touch ID/Hello) or Cross-Platform (YubiKey) | None enrolled | Hardware-bound cryptographic public key authentication |
| `totp_enabled` | Time-based one-time password (RFC 6238) 2FA | 6-digit verification code from authenticator app | Disabled | Requires AAL2 step-up challenge to disable once activated |
| `recovery_codes` | Single-use emergency account recovery backup codes | 10 alphanumeric single-use codes | Generated on 2FA setup | Stored hashed in PostgreSQL; invalidated upon individual consumption |
| `linked_identities` | External OIDC, Google, GitHub, or LDAP accounts | Verified external provider identity claims | Primary login card | Enables single-sign-on without password storage; unlinking requires AAL2 |

### Setting-by-Setting Technical Paragraphs (Personal Settings)

- **display_name:** The user's public identity rendered across comments, avatar badges, activity feeds, and assignment menus. Cleaned server-side using Unicode guards to strip zero-width spaces and spoofing homoglyphs.
- **timezone:** The user's localized timezone selection, chosen from 15 canonical IANA timezones (such as `America/New_York`, `Europe/London`, `Asia/Tokyo`, `UTC`). All timestamps remain stored canonically as UTC in PostgreSQL and are formatted to the user's local offset on the client.
- **avatar:** Profile picture uploaded via `PUT /api/v1/auth/me/avatar`. The backend enforces a strict 2 MiB size cap and validates the raster payload via content-sniffing. Dangerous vector formats (SVG) are rejected fail-closed to eliminate XSS risks, and images are re-encoded to sanitized PNG format.
- **current_password:** Required whenever a user modifies their local password via `POST /api/v1/auth/me/password`. Guards against session hijacking by requiring proof of current knowledge before modifying credentials.
- **new_password:** The updated password. The platform enforces strict entropy requirements: standard users must supply at least 12 characters, while users possessing the `SERVER_ADMIN` role must supply at least 14 characters.
- **passkeys:** WebAuthn credentials registered via `POST /api/v1/auth/webauthn/register:start` and `:finish`. Passkeys support both platform biometrics (Touch ID, Face ID, Windows Hello) and cross-platform hardware tokens (YubiKey). Each enrolled key displays nickname, enrolled date, and a non-intrusive **Test Passkey** verification button.
- **totp_enabled:** Activates Time-Based One-Time Password verification for authenticator applications (Aegis, Google Authenticator, 1Password). Enrolled via QR code and verified with a 6-digit challenge code. Disabling TOTP requires mandatory AAL2 step-up verification.
- **recovery_codes:** A set of 10 single-use emergency recovery codes generated when two-factor authentication is configured. Each code can be used exactly once to regain account access if hardware tokens or authenticator apps are lost.
- **linked_identities:** Manages connected third-party enterprise identity cards (Google Workspace, GitHub, GitLab, Okta, Active Directory LDAP). Users can link multiple external accounts to a single local identity or unlink secondary providers after completing AAL2 step-up verification.

---

## 3. Workflow Transition Studio & Git Repo Bindings
The Workflow Transition Studio (`/projects/:proj/settings/workflows`) coordinates lifecycle rules, pre-transition validators, field mutators, asynchronous AI agent gates, and read-only bare Git repository mirror bindings.

![Workflow Transition Studio - Desktop Dark](images/slice5-workflow-studio-desktop-1440x900-dark.png)
![Workflow Transition Studio - Tablet Landscape](images/slice5-workflow-studio-tablet-landscape-1024x768.png)
![Workflow Transition Studio - Tablet Portrait](images/slice5-workflow-studio-tablet-portrait-768x1024.png)
![Workflow Transition Studio - Mobile Portrait](images/slice5-workflow-studio-mobile-portrait-390x844.png)

### Workflow Transition Studio Configuration Table

| Field Name | What It Controls | Allowed Values / Format | Default | Security / Operational Impact |
| :--- | :--- | :--- | :--- | :--- |
| `name` | Descriptive label for transition helper hook | UTF-8 String (1 to 120 characters) | Required | Displayed in pipeline lists, dry-run logs, and error explanations |
| `from_state` | Origin workflow state of the transition rule | Valid state name or `null` (Any state) | `null` (Wildcard) | Restricts hook evaluation to specific card movements |
| `to_state` | Destination workflow state of the transition | Valid project state name | Required | The target column being protected by the transition helper |
| `hook_kind` | Execution engine and evaluation timing | `"sync_validator"`, `"sync_mutator"`, `"agent_interceptor"` | `"sync_validator"` | Governs execution latency and synchronous vs asynchronous processing |
| `failure_policy` | Action taken if helper times out or rejects | `"fail_closed"`, `"fail_open_warn"` | `"fail_closed"` | Fail-closed guarantees invalid transitions never commit |
| `wasm_module_sha256` | SHA-256 digest of sandboxed Wasm module | 64-character lowercase hex string | Required for Wasm | Verifies bytecode authenticity before in-process execution |
| `agent` | Identifier of registered autonomous agent | Valid agent slug (e.g. `reality-checker`) | Required for Agent | Binds asynchronous gate to configured LLM or CLI runner harness |
| `timeout_ms` | Maximum allowed execution time in milliseconds | Integer between 1 and 300000 ms | 60000 for Agent | Protects transition queues from hanging subprocesses |
| `allowed_mutable_fields` | Explicit field allowlist for mutator hooks | List of field names (`labels`, `priority`, `assignees`, `start_date`, `due_date`, `cycle`, `custom_fields.<slug>`) | `[]` (Empty) | Enforces least-privilege mutation; `state` and `description` are forbidden |
| `repo_slug` | Identifier for project bare Git mirror | Regex `^[a-z0-9][a-z0-9-]{1,62}$` | Required | Names local bare mirror directory under `/var/lib/kanban/repos/` |
| `remote_url` | Upstream Git repository clone URL | HTTPS or SSH Git URL | Required | Validated against SSRF policy before initiating background fetch |
| `default_ref` | Primary branch or ref used for agent diff inspections | Valid Git ref name (e.g. `main`, `master`) | `"main"` | Baseline target branch used by reality-checker audits |
| `access_mode` | Storage access mode for repository mirror | `"ro_vfs_mount"`, `"bare_git_tools"` | `"ro_vfs_mount"` | Enforces read-only filesystem or git tool execution |
| `credential` | Optional credential reference for private repository authentication | `null`, `"workspace-pat"`, `"ssh-key"` | `null` | Secure token reference stored in credentials vault |

### Setting-by-Setting Technical Paragraphs (Workflow Transition Studio & Repo Bindings)

- **name:** The user-defined identifier assigned to the workflow hook (such as `qa-done-gate` or `enforce-pr-link`, 1 to 120 characters). Appears on pipeline transition cards, dry-run evaluation outputs, and timeline rejection entries.
- **from_state:** The initial state of the card before transition (e.g. `In Progress`). Selecting `null` creates a wildcard rule matching transitions originating from any state into `to_state`.
- **to_state:** The protected destination state (e.g. `Done`). The card cannot land in this state until all attached synchronous validators pass and all asynchronous agent gates approve.
- **hook_kind:** Defines the execution engine: `"sync_validator"` runs fast in-process WebAssembly checks (<25ms); `"sync_mutator"` applies deterministic property updates; `"agent_interceptor"` dispatches an asynchronous background gate to an AI model or test runner.
- **failure_policy:** The error handling invariant. `"fail_closed"` (default) blocks the transition immediately if the helper fails, times out, or errors. `"fail_open_warn"` logs an administrative warning to the activity ledger and allows the card transition to complete.
- **wasm_module_sha256:** The cryptographic hash of the compiled WebAssembly bytecode module executed by the `wasmtime` engine. Prevents execution of unverified or tampered binaries.
- **agent:** The slug of the registered autonomous agent (`@reality-checker`, `@security-auditor`) assigned to evaluate asynchronous gate transitions. The attach dialog groups available agents by execution harness (`cli_pipe`, `in_app_sdk`, `remote_runner`).
- **timeout_ms:** The maximum wall-clock execution deadline allocated to the helper (validating between 1 and 300,000 ms, defaulting to 60,000 ms for agent interceptors).
- **allowed_mutable_fields:** A strict security allowlist restricting which issue properties a `sync_mutator` hook can modify (`labels`, `priority`, `assignees`, `start_date`, `due_date`, `cycle`, and `custom_fields.<slug>`). Project invariants strictly forbid modifying `state` or `description_markdown` to prevent recursive transition loops and content tampering.
- **repo_slug:** The local filesystem folder name allocated to the bare Git mirror. Must be a clean lowercase alphanumeric string with hyphens.
- **remote_url:** The external Git repository URL (e.g. `https://github.com/org/repo.git`). The server validates the URL against an anti-SSRF policy (blocking RFC 1918 private IP addresses unless explicitly allowlisted) before establishing outbound connections.
- **default_ref:** The primary branch or ref name against which code inspection scripts, PR validation checks, and diff analyses are evaluated (default `"main"`).
- **access_mode:** Defines how agents access repository contents: `"ro_vfs_mount"` mounts a read-only filesystem tree, while `"bare_git_tools"` allows executing read-only Git query commands.
- **credential:** Optional secret identifier (`"workspace-pat"` or `"ssh-key"`) used to authenticate against private upstream repositories without exposing cleartext credentials to agents.

### Step-by-Step Guide: Attaching Workflow Transition Hooks with Dry-Run

1. **Navigate to Workflow Studio:** Open `/projects/<PROJECT_KEY>/settings/workflows`.
2. **Select Transition Rule:** Locate the transition rule card for your target state movement (e.g. `In Progress -> Done`).
3. **Click Attach Hook:** Click the **+ Attach Hook** button to open the Attach Workflow Hook Dialog.
4. **Define Hook Parameters:** Specify a unique Hook Name (e.g. `reality-checker-done-gate`), select the Hook Kind (`sync_validator`, `sync_mutator`, or `agent_interceptor`), and choose the Failure Policy (`fail_closed` to block unverified tickets, or `fail_open_warn` to log warnings while allowing progress).
5. **Select Engine or Agent:** For Wasm, choose an approved module (e.g. `check-blockers-resolved`). For Agent Interceptors, select the target Agent Definition from the dropdown; the system automatically populates the agent's real timeout (between 1 and 300,000 ms, e.g. `60000ms`). For mutators, select permitted mutable fields (`labels`, `priority`, `assignees`, `start_date`, `due_date`, `cycle`, or `custom_fields.<slug>`).
6. **Save Hook:** Click **Attach Hook** to commit the hook to the project's transition pipeline.
7. **Simulate in Dry-Run Drawer:** Click the **Dry-Run** button on the rule card, choose a sample ticket fixture or enter a live issue key, click **Run Dry-Run** to execute the pipeline in a simulated, non-mutating sandbox, and inspect the execution timings (e.g. `1.2ms`, `3.4ms`), returned logs, and allowed/vetoed verdicts before deploying to production.

### Step-by-Step Guide: Binding Git Repositories

1. **Access Repository Bindings:** Navigate to `/projects/<PROJECT_KEY>/settings/workflows` and scroll down to the Git Repository Bindings section.
2. **Click Bind Repository:** Click **+ Bind Git Repository** to open the repository configuration drawer.
3. **Configure Repository Details:** Enter the Repository Slug (e.g. `kanban-core`), remote repository URL (`remote_url`), default tracking branch or ref (`default_ref`, e.g. `main`), access mode (`ro_vfs_mount` or `bare_git_tools`), and optional credential binding (`workspace-pat` or `ssh-key`).
4. **Enforce Read-Only Mirror Invariant:** The system creates a local bare Git mirror with strict read-only permissions (`:ro`). Autonomous agents can query commit trees and run `git diff` during gate reviews, but write access is impossible.
5. **Trigger Immediate Mirror Refresh:** Click **Refresh Mirror** to perform an initial fetch and verify that commit SHAs and branch references synchronize successfully.

---

## 4. Custom Fields Studio & Dual-Control Escalation
The Custom Fields Studio (`/projects/:proj/settings/custom-fields`) manages dynamic attributes, safe mathematical formulas, WebAssembly modules, and dual-control tenant scope escalations under AAL2 cryptographic verification.

![Custom Fields Studio - Desktop Dark](images/slice5-custom-fields-studio-desktop-1440x900-dark.png)
![Custom Fields Studio - Tablet Landscape](images/slice5-custom-fields-studio-tablet-landscape-1024x768.png)
![Custom Fields Studio - Tablet Portrait](images/slice5-custom-fields-studio-tablet-portrait-768x1024.png)
![Custom Fields Studio - Mobile Portrait](images/slice5-custom-fields-studio-mobile-portrait-390x844.png)
![Custom Fields Editor Tier A](images/slice5-custom-fields-editor-tier-a-desktop-1440x900-light.png)
![Custom Fields Structured Format](images/slice5-custom-fields-structured-format-desktop-1440x900-light.png)
![Custom Fields Dual Control Escalation](images/slice5-custom-fields-escalation-dual-control-desktop-1440x900-light.png)

### Custom Fields Studio Configuration Table

| Field Name | What It Controls | Allowed Values / Format | Default | Security / Operational Impact |
| :--- | :--- | :--- | :--- | :--- |
| `name` | Human-readable custom field title | String (1 to 80 characters) | Required | Displayed on ticket rails, table columns, and board badges |
| `slug` | Unique identifier used in formulas and API queries | Lowercase alphanumeric ASCII with hyphens | Derived from name | Used in formula expressions and API JSON properties |
| `flavor` | Execution tier and underlying calculation engine | `"scalar"`, `"formula"`, `"wasm"`, `"nsjail"` | `"scalar"` | Determines execution latency and Standalone mode compatibility |
| `sandbox_tier` | Multi-tier sandbox engine used for execution | `"scalar"`, `"wasm"` (Tier A), `"nsjail"` (Tier B) | `"wasm"` | `nsjail` requires multi-container compose; fail-closed in standalone |
| `credential_mode` | Identity token provided during script execution | `"INVOKING_USER"`, `"PROJECT_ADMIN_SP"`, `"SERVER_ADMIN_SP"` | `"INVOKING_USER"` | Elevated service principal modes require dual-control cryptographic approval |
| `target_scope` | Maximum tenant visibility boundary of the field | `"PROJECT"`, `"WORKSPACE"`, `"SERVER"` | `"PROJECT"` | Escalation beyond `PROJECT` requires AAL2 administrative step-up |
| `output_format` | Canonical schema used to format and render output | `"text"`, `"number"`, `"badge"`, `"severity_pill"`, `"url"`, `"markdown_snippet"`, `"json_table"` | `"text"` | Enforces strict Pydantic validation before persisting to JSONB |
| `format_metadata` | Configuration options tailored to chosen format | JSON object matching format schema | `{}` | Governs decimal precision, color tokens, allowlists, or table headers |
| `script_source` | Raw source code for formula or script evaluation | Python AST expression, Rust Wasm, or script | Required | Signed with SHA-256 digest upon commit; immutable against database tampering |
| `egress_allowlist` | Allowed destination hostnames for nsjail tier | Line-delimited (`\n`) domain list | Empty (Zero egress) | Network disabled by default via Linux kernel `CLONE_NEWNET` |
| `approval_status` | Current dual-control escalation state | `"PENDING"`, `"PENDING_SECOND_APPROVER"`, `"APPROVED"`, `"REVOKED"` | `"APPROVED"` (Project) | Gated at `PENDING` when requesting Workspace or Server scope |
| `aal2_freshness` | Maximum age of AAL2 verification for approval | Integer (Max 900 seconds / 15 minutes) | 900s | Enforces fresh multi-factor authentication on administrative step-up |

### Setting-by-Setting Technical Paragraphs (Custom Fields Studio & Dual-Control Escalation)

- **name:** The human-facing label displayed on ticket property rails, table view columns, and board card badges (1 to 80 characters). Rendered alongside a subtle test tube icon (`🧪`) for computed fields.
- **slug:** The immutable ASCII identifier representing the custom field in JSON payloads, query filters, and Safe Formula references. Derived automatically from the field name upon creation.
- **flavor:** The computation tier. UI defaults to `"scalar"` (`CustomFieldDefinitionEditor.tsx` line 245; stores static values); `"formula"` executes deterministic Python AST math in-process (<5ms); `"wasm"` runs compiled WebAssembly modules via `wasmtime` (<25ms; API tier default); `"nsjail"` executes Linux container scripts (<250ms).
- **sandbox_tier:** Selects between in-process WebAssembly (`wasm` Tier A) and containerized namespace isolation (`nsjail` Tier B). In Standalone mode, `nsjail` is fail-closed disabled with `SANDBOX_UNAVAILABLE_IN_STANDALONE`.
- **credential_mode:** Determines which identity credentials are provided to the script during execution. `"INVOKING_USER"` executes strictly within the permissions of the calling user. `"PROJECT_ADMIN_SP"` executes with Project Admin service principal authority. `"SERVER_ADMIN_SP"` executes with Server Admin service principal authority and mandates dual-control approval.
- **target_scope:** Controls the data visibility boundary of the field. `"PROJECT"` scope can only read issues within the active project. Escalating to `"WORKSPACE"` (reading across all workspace projects) or `"SERVER"` (global) requires dual-control cryptographic sign-off.
- **output_format:** The strict Pydantic schema used to validate and render the field's computed output. Supports 7 canonical formats: `text`, `number`, `badge`, `severity_pill`, `url`, `markdown_snippet`, and `json_table`.
- **format_metadata:** A JSON configuration dictionary customizing the chosen output format (such as specifying `unit_suffix: "%"`, `maximum_fraction_digits: 1`, or table column definitions).
- **script_source:** The executable source code (Python formula expression, Wasm bytecode, or shell script). Hashed with SHA-256 upon save; if the hash in PostgreSQL fails verification at runtime, execution is halted immediately.
- **egress_allowlist:** A line-delimited (`\n`) list of permitted network hosts accessible to `nsjail` scripts. By default, network egress is completely disabled via kernel `CLONE_NEWNET`.
- **approval_status:** Tracks the dual-control lifecycle (`PENDING`, `PENDING_SECOND_APPROVER`, `APPROVED`, `REVOKED`). Fields requesting `WORKSPACE` or `SERVER` scope enter `PENDING` status and cannot execute until approved by an administrator holding target tier authority.
- **aal2_freshness:** The security policy requiring that the approving administrator must have performed multi-factor authentication (biometric Passkey, hardware key, or TOTP) within the preceding 900 seconds (15 minutes).

### Step-by-Step Guide: Authoring and Requesting Dual-Control Custom Scripted Fields

1. **Open Custom Fields Studio:** Navigate to `/projects/<PROJECT_KEY>/settings/custom-fields` and click **+ New Custom Field**.
2. **Define Field Metadata:** Enter a Name (e.g. `Cross-Project Security Compliance Score`), confirm the automatically generated Slug (`cross-proj-sec-score`), select the Flavor (`formula` or `wasm`), and choose the Output Format (`severity_pill` or `number`).
3. **Request Elevated Scope:** Set Target Scope to `WORKSPACE` or `SERVER`. Optionally select Credential Mode as `PROJECT_ADMIN_SP` or `SERVER_ADMIN_SP` if elevated service authority is required. The UI immediately surfaces an amber Dual-Control Escalation Banner warning of the expanded data access boundary.
4. **Draft and Test Execute:** Author your formula expression or script logic, then click **Test Execute** to simulate evaluation in memory against sample payloads.
5. **Submit for Approval:** Click **Save & Request Escalation**. The field enters `pending` approval status.
6. **Independent AAL2 Review & Approval:** A distinct Workspace or Server Administrator opens the Custom Fields Studio, inspects the script source, requested scope, and blast radius, clicks **Approve Escalation**, and provides fresh Authenticator Assurance Level 2 (AAL2) credentials (Passkey, security key, or TOTP). Once verified, the field is activated and logged in the immutable audit ledger.

---

## 5. Authentication Studio
The Multi-Card Authentication Studio (`/admin/auth`) configures enterprise identity providers, WebAuthn Passkeys, LDAP trees, and break-glass recovery.


### Authentication Studio Configuration Table

| Field Name | What It Controls | Allowed Values / Format | Default | Security / Operational Impact |
| :--- | :--- | :--- | :--- | :--- |
| `provider_type` | Underlying identity protocol card | `LOCAL_ADMIN`, `OAUTH2`, `OIDC`, `LDAP`, `WEBAUTHN`, `TOTP` | Required | Determines credential validation handshake and token exchange |
| `card_enabled` | Master active toggle for the authentication card | Boolean (`true` / `false`) | `true` | Disabled cards reject authentication attempts immediately |
| `sort_rank` | Order in which login cards appear on `/login` screen | Non-negative integer (lower ranks appear first) | 10 | Allows organizations to prioritize SSO while preserving local admin cards |
| `rp_name` | WebAuthn Relying Party display name | String (Always canonical `👍kanban`) | `👍kanban` | Displayed by browser and hardware security keys during passkey prompts |
| `rp_id` | WebAuthn Relying Party domain identifier | Strict ASCII FQDN without protocol or port | Hostname of deployment | Must match browser origin to prevent credential theft or spoofing |
| `issuer_url` | OIDC discovery endpoint URL | Valid HTTPS URL | None | Fetches `/.well-known/openid-configuration` and cryptographic keys |
| `client_id` | OAuth/OIDC application client identifier | ASCII string | None | Public identifier registered with enterprise identity provider |
| `client_secret` | OAuth/OIDC client secret credential | Encrypted string (write-only custody) | None | Stored encrypted in PostgreSQL; never exposed over REST API |
| `ldap_host` | LDAPS directory hostname or IP address | Hostname or IP | None | LDAPS on port 636 or StartTLS required; plaintext LDAP rejected |
| `ldap_bind_dn` | Distinguished Name used for directory lookup | LDAP DN string (e.g. `cn=admin,dc=corp,dc=com`) | None | Service account with read-only search permissions across user tree |
| `break_glass_active` | Emergency lockout prevention bypass trigger | Boolean (`true` / `false`) | `false` | Allows emergency local admin access when SSO is offline |

---

## 6. MCP Access Studio
The MCP Access Studio (`/settings/mcp` or `/admin/mcp`) manages Model Context Protocol API tokens, Level of Detail (LOD) defaults, and rate limits.


### MCP Access Studio Configuration Table

| Field Name | What It Controls | Allowed Values / Format | Default | Security / Operational Impact |
| :--- | :--- | :--- | :--- | :--- |
| `surface_type` | Target isolated streamable endpoint | `/mcp/agent`, `/mcp/docs`, `/mcp/admin` | `/mcp/agent` | Determines tool catalog and token budget ceiling (<= 1,850 tokens for agent) |
| `key_name` | Descriptive name of the API token or client tool | String (1 to 64 characters) | Required | Surfaced in audit logs and active session inspector |
| `token_prefix` | Standardized key prefix identifying privilege level | `kb_agt_*`, `kb_doc_*`, `kb_adm_*` | Auto-assigned | Cryptographically identifies target surface before database lookup |
| `lod_tier` | Default Level of Detail returned in tool responses | `summary`, `standard`, `full` | `standard` | Controls response verbosity; `summary` minimizes agent context consumption |
| `rate_limit_rpm` | Maximum allowed tool invocations per minute | Integer between 10 and 600 | 120 | Protects database connection pool from runaway autonomous agent loops |
| `expires_at` | Expiration timestamp for the API key | ISO-8601 Timestamp or `None` | 90 days from creation | Expired keys reject calls with `401 UNAUTHORIZED` |
| `destructive_gate` | Enables two-stage confirmation for destructive operations | Boolean (`true` / `false`) | `true` | Requires short-lived confirmation token before permanent deletions |
| `capability_mask` | Operational capability bitmask ceiling | Integer bitmask (1=View, 3=Comment, 31=Member, 255=Admin) | 255 (Full) | Monotonic `CredentialBoundary` ceiling; mask 1 restricts scopes to `${surface}:read` |
| `allowed_cidrs` | Subnet IP allowlist for incoming MCP invocations | Comma or whitespace separated IPv4/IPv6 CIDRs | None (Allow all) | Rejects calls originating outside specified subnets with `403 FORBIDDEN_CIDR` |

---

## 7. OAuth 2.1 Governance Studio
The OAuth 2.1 Governance Studio (`/admin/oauth`) registers client applications, enforces PKCE code challenges, and configures token lifetimes.


### OAuth 2.1 Governance Studio Configuration Table

| Field Name | What It Controls | Allowed Values / Format | Default | Security / Operational Impact |
| :--- | :--- | :--- | :--- | :--- |
| `client_name` | Name of the integrating client application | String (1 to 128 characters) | Required | Displayed on user authorization consent screens |
| `client_id` | Unique OAuth client identifier | String prefixed with `kb_client_` | Auto-generated | Public application key used during authorization code flow |
| `redirect_uris` | Allowed callback URLs for authorization codes | List of strict HTTPS URLs (localhost allowed for dev) | Required | Exact string matching enforced; wildcards strictly forbidden |
| `pkce_enforced` | Proof Key for Code Exchange requirement | Mandatory `S256` challenge | `S256` | Rejects plaintext code challenges; mitigates authorization code interception |
| `allowed_scopes` | List of privilege scopes client can request | `agent`, `docs`, `admin`, `read:issues`, `write:issues` | `agent` | Token capability bitmask cannot exceed granted scopes |
| `access_token_ttl` | Lifetime of minted access tokens | Integer seconds (300 to 86400) | 3600 (1 hour) | Ephemeral lifetime limiting blast radius of token leakage |
| `refresh_token_ttl` | Lifetime of rotating refresh tokens | Integer seconds (86400 to 2592000) | 2592000 (30 days) | Refresh tokens rotate upon use; reused tokens revoke family |

---

## 8. AI Providers Studio
The AI Providers Studio (`/admin/ai`) registers model providers, configures write-only API keys, and sets monthly token consumption caps.


### AI Providers Studio Configuration Table

| Field Name | What It Controls | Allowed Values / Format | Default | Security / Operational Impact |
| :--- | :--- | :--- | :--- | :--- |
| `provider_key` | Underlying AI provider implementation | `openai`, `gemini`, `ollama`, `custom` | `gemini` | Selects prompt serializer, tool calling dialect, and streaming pipeline |
| `priority` | Fallback dispatch order when multiple providers are active | Integer (1 to 100, higher runs first) | 10 | Primary provider attempted first; falls back on rate limit or 5xx |
| `api_endpoint` | Base URL for API communications | Valid HTTP/HTTPS URL | Official cloud endpoint | Local Ollama uses `http://localhost:11434`; cloud requires HTTPS |
| `api_key` | Cryptographic API secret for provider access | String (Write-only custody) | None | Stored encrypted in PostgreSQL; never sent back to browser client |
| `monthly_token_cap` | Monthly token consumption budget ceiling | Non-negative integer (0 = unlimited) | 1,000,000 | Blocks cloud invocations once budget is reached to prevent cost overruns |
| `default_model` | Model identifier used for sparkle and transition gates | String (e.g. `gemini-2.5-flash`, `gpt-4o`) | Provider default | Balances reasoning capability against response latency |
| `temperature` | Randomness parameter for model generations | Float between 0.0 and 1.0 | 0.2 | Low temperatures ensure deterministic responses for code and QA gates |

---

## 9. Agent Definitions Studio
The Agent Definitions Studio (`/admin/agents`) authors system personas, binds autonomous agents to service accounts, and configures execution harnesses.


### Agent Definitions Studio Configuration Table

| Field Name | What It Controls | Allowed Values / Format | Default | Security / Operational Impact |
| :--- | :--- | :--- | :--- | :--- |
| `agent_name` | Unique name and identifier for the autonomous agent | String (1 to 64 characters) | Required | Used in ticket mentions, activity streams, and assignment cards |
| `system_prompt` | Core instructions, persona guidelines, and security boundaries | UTF-8 Markdown text | Required | Directs model reasoning; stripped of dangerous injection sequences |
| `execution_harness` | Runtime environment executing agent invocations | `api_direct`, `cli_pipe`, `remote_runner` | `api_direct` | `cli_pipe` uses zero-shell `agy -p` or `codex -p` in Linux jail |
| `cli_pipe_binary` | Binary path used for zero-shell CLI pipe harness | Pre-approved binary name (`agy`, `codex`) | `agy` | Executes without shell or bash; communicates strictly over STDIN/STDOUT |
| `service_principal_id` | Bound service account identity for database RLS | Valid UUID of service principal | Auto-provisioned | Binds database permissions to caller identity via `SET LOCAL` |
| `repository_access` | Git repository access mode granted to the agent | `none`, `ro_mount`, `ephemeral_clone` | `none` | `ro_mount` mounts repository strictly read-only for forensic QA |

---

## 10. Remote Runners Studio
The Remote Runners Studio (`/admin/agent-runners`) configures distributed build nodes, mints enrollment tokens, and monitors mTLS heartbeats over dedicated port `:8444`.


### Remote Runners Studio Configuration Table

| Field Name | What It Controls | Allowed Values / Format | Default | Security / Operational Impact |
| :--- | :--- | :--- | :--- | :--- |
| `runner_name` | Unique hostname or identifier of the runner node | String (1 to 64 characters) | Required | Displayed in runner health dashboard and active job telemetry |
| `enrollment_token` | Single-use cryptographic token for runner registration | Base64-encoded HMAC string | Minted on demand | Expires after 15 minutes (900 seconds max); grants certificate signing request (CSR) |
| `mtls_cert_fingerprint`| SHA-256 fingerprint of validated client certificate | Hexadecimal SHA-256 hash | Registered upon enroll | Hardware-bound identity verifying mutual TLS WebSocket connection over port :8444 |
| `runner_cli_command` | Standard enrollment invocation command | Shell command string | Generated on mint | Syntax: `echo "$TOKEN" \| uv run kanban-agent-runner enroll --server-url <origin> --token-stdin --pool <pool>` |
| `max_concurrent_jobs` | Maximum simultaneous task executions allowed on runner | Integer between 1 and 16 | 2 | Throttles runner workload to prevent resource exhaustion |
| `heartbeat_timeout_s` | Maximum allowable duration without ping before offline | Integer between 10 and 120 seconds | 30 | Dead runners are marked offline and active jobs rescheduled |
| `allowed_repo_remotes` | Whitelist of Git repository URLs runner can clone | Comma-separated list of repository URLs | Empty (All authorized) | Prevents runner exploitation for arbitrary network exfiltration |

> [!NOTE]
> **Runner Certificate Rotation Lifecycle:** Runner client certificates are hardware-bound and cannot be silently renewed. To rotate a certificate, revoke the runner in `/admin/agent-runners` (AAL2 challenge confirmed), mint a fresh enrollment token (15-minute TTL), and re-enroll the runner daemon.

---

## 11. Standalone & Promotion Studio
The Standalone & Promotion Studio (`/admin/standalone`) inspects deployment topologies, triggers promotion to multi-container compose, and exports encrypted backups.

![Standalone Status Studio - Desktop Light](images/slice4-standalone-1440x900-light.png)


### Standalone & Promotion Studio Configuration Table

| Field Name | What It Controls | Allowed Values / Format | Default | Security / Operational Impact |
| :--- | :--- | :--- | :--- | :--- |
| `deployment_mode` | Current platform runtime environment | `standalone_embedded_pg`, `production_multi_container` | Detected at boot | Gates availability of nsjail container sandboxes and Redis hubs |
| `passphrase` | Secret passphrase used to derive AES-256 backup key | String (Minimum 16 characters) | User-supplied | Encrypts archive into streaming KBKP or snapshot KBBAK1 format |
| `auto_backup_enabled` | Recurring automated background snapshot toggle | Boolean (`true` / `false`) | `false` | Instructs .kb_ops.sock daemon to create automated snapshots |
| `backup_interval_hours`| Frequency of automated snapshot execution | Integer between 1 and 168 hours | `24` | Governs Recovery Point Objective (RPO) and background IO scheduling |
| `snapshot_retention_count` | Number of historical snapshot archives retained on server disk | Integer between 1 and 90 | `7` | Purges older snapshots automatically while keeping latest N snapshots |
| `confirm_overwrite` | Confirmation phrase required for destructive restore | Exact string `"RESTORE"` | None | Prevents accidental database erasure during snapshot restoration |
| `backup_storage_path` | Local filesystem path where backups are stored | Directory path (`/var/lib/kanban/data/backups`) | `/var/lib/kanban/data/backups` | Isolated storage managed by `/run/postgresql/.kb_ops.sock` daemon |
| `compose_networks` | Network isolation topology for exported compose bundle | 5 networks (`edge_net`, `app_net`, `data_net`, `sandbox_net`, `egress_llm_net`) | 5 networks | Eliminates single-network lateral movement across services |

![Standalone Backups and Snapshot History](images/slice4-standalone-backups-snapshot-history.png)

### Setting-by-Setting Technical Paragraphs

- **`deployment_mode`:** Detects whether 👍kanban is executing inside a single standalone container (`standalone_embedded_pg`, typically launched via `docker run -p 8080:8080 thumbs-up-kanban:latest` with internal PostgreSQL 16) or within a compartmentalized production cluster (`production_multi_container`). In standalone mode, external Redis is optional and background tasks run in-process, whereas multi-container mode unlocks dedicated worker containers and nsjail container isolation.
- **`passphrase`:** The client-supplied cryptographic passphrase submitted during manual streaming backup download (`POST /api/v1/admin/standalone/backup`) and database restoration (`POST /api/v1/admin/standalone/restore`). Must be at least 16 characters in length. The server derives an AES-256-GCM symmetric key via PBKDF2-HMAC-SHA256 across 600,000 iterations for KBKP streaming downloads, or Argon2id for KBBAK1 archives.
- **`auto_backup_enabled`:** Toggles automated recurring background snapshots executed by the root-privileged `/run/postgresql/.kb_ops.sock` daemon. When enabled, the daemon captures full PostgreSQL state and object graph assets into `/var/lib/kanban/data/backups` using the timestamped `KBBAK1` format without interrupting active HTTP or WebSocket connections.
- **`backup_interval_hours`:** Configures the interval between automated snapshot runs. The backend permits values between 1 and 168 hours (default 24 hours). This setting determines how frequently the `/run/postgresql/.kb_ops.sock` daemon wakes to execute scheduled pg_dump snapshot routines.
- **`snapshot_retention_count`:** Defines the maximum number of automated snapshot `.kbbak` archives preserved within `/var/lib/kanban/data/backups` (configurable from 1 to 90, default 7). When a newly generated snapshot exceeds this threshold, the snapshot manager unlinks the oldest archives while verifying that at least the configured retention count remains accessible.
- **`confirm_overwrite`:** The mandatory safety gate required by the destructive database restore endpoint (`POST /api/v1/admin/standalone/restore`). The payload must contain the exact uppercase string `"RESTORE"`. Any request containing mismatched, lowercase, or omitted confirmation tokens is immediately rejected with HTTP 422 before any database sequence is touched or tables are dropped.
- **`backup_storage_path`:** The server-side directory where automated `.kbbak` archives reside (`/var/lib/kanban/data/backups`). This path is protected with restrictive permissions and managed exclusively by the fixed-operation socket daemon.
- **`compose_networks`:** The 5-network topology exported by `GET /api/v1/admin/standalone/compose-export`. Separates traffic across `edge_net` (Caddy TLS ingress), `app_net` (FastAPI backend), `data_net` (PostgreSQL 16 and Redis), `sandbox_net` (untrusted Wasm and runner execution), and `egress_llm_net` (outbound AI provider traffic). Accompanied by a secret-scrubbed `.env.example` file.

---

## 12. Migration Import Studio
The Migration Import Studio (`/admin/imports`) provides lossless data ingestion from Plane, Jira, GitHub Issues, Linear, and canonical portable workspace bundles.

![Migration Import Studio Multi-Source Tabs](images/slice4-imports-multi-source-tabs.png)


### Migration Import Studio Configuration Table

| Field Name | What It Controls | Allowed Values / Format | Default | Security / Operational Impact |
| :--- | :--- | :--- | :--- | :--- |
| `workspace_slug` | Destination workspace tenant identifier | Lowercase alphanumeric ASCII with hyphens | Active workspace | Attaches imported entities to specified tenant under PostgreSQL RLS |
| `project_key` | Destination project prefix key (e.g. `KAN`, `JIRA`) | Uppercase ASCII alphanumeric (2 to 10 chars) | Bundle default | Re-keys issues sequentially while preserving historical keys as aliases |
| `dry_run` | Non-destructive simulation toggle | Boolean (`true` / `false`) | `false` | Calculates entity diffs inside a database savepoint without persisting |
| `user_map` | Mapping dictionary from source users to canonical users | JSON dictionary of strings | `{}` | Binds historical authors, assignees, and commenters to active principals |
| `export_workspace_slug` | Target workspace for generating portable bundles | Existing workspace slug | Current | Exports canonical `.tar.gz` archive containing entities, docs, and links |
| `export_scrub` | Redacts sensitive secrets and tokens during export | Boolean (`true` / `false`) | `false` | Scrubs passwords, bearer tokens, and credentials from markdown before export |

![Migration Import Studio - Desktop Light](images/slice4-imports-1440x900-light.png)

### Setting-by-Setting Technical Paragraphs

- **`per_source_endpoints`:** Ingestion is executed via 4 distinct per-platform endpoints: `POST /api/v1/admin/imports/plane` (Plane workspace JSON), `POST /api/v1/admin/imports/jira` (Jira Cloud/Server JSON or REST dump with ADF support), `POST /api/v1/admin/imports/github` (GitHub Issues REST/CLI JSON), and `POST /api/v1/admin/imports/linear` (Linear JSON archive). Each parser normalizes rich text into sanitized UTF-8 CommonMark while strictly rejecting Unicode lone surrogates.
- **`workspace_slug` and `project_key`:** Defines the destination tenant context and issue key prefix for the imported dataset. If specified, issues are allocated sequential integer sequence IDs under the destination project key (e.g. `KAN-1`, `KAN-2`). If left empty, the importer provisions or resolves the workspace and project names specified within the input bundle.
- **`dry_run`:** Controls whether database modifications are committed. When set to `true`, the importer runs within a PostgreSQL `SAVEPOINT`, parses all entities, validates foreign keys, checks user mappings, and emits an `ImportDiffReport` before rolling back the savepoint. When set to `false`, the operation executes within an atomic database transaction that commits only upon 100% validation success.
- **`user_map`:** A JSON dictionary mapping source account identifiers, legacy usernames, or email addresses to canonical 👍kanban user accounts (e.g. `{"legacy_dev": "alice@example.com"}`). Unmapped accounts fall back to system defaults, ensuring that ownership, assignments, and historical comments remain traceable.
- **`legacy_key_aliases`:** Upstream issue keys (such as `JIRA-101`, `GH-88`, `ENG-42`) are automatically extracted and recorded in the `issue_key_aliases` catalog. When queries arrive for obsolete keys (`GET /api/v1/issues/{issue_key}`), API clients receive `200 OK` JSON with header `X-Kanban-Canonical-Key: {canonical_key}`, while browser requests requesting `text/html` receive `HTTP 308 Permanent Redirect` with `Location: /projects/{project_key}/issues/{canonical_key}`.
- **`export_workspace_slug` and `export_scrub`:** Used by the portable workspace exporter (`POST /api/v1/admin/exports/portable`) to generate a compressed `.tar.gz` bundle. When `scrub=true` (`export_scrub` in UI), secret patterns and authentication tokens are actively redacted from prose fields before packaging.

---

## 13. Admin Diagnostics & Realtime Probes Studio
The Admin Diagnostics Studio (`/admin/diagnostics`) monitors subsystem health, executes active telemetry probes, and tracks container resource limits.

![Admin Diagnostics Studio - Desktop Light](images/slice4-diagnostics-1440x900-light.png)


### Admin Diagnostics Studio Configuration Table

| Field Name | What It Controls | Allowed Values / Format | Default | Security / Operational Impact |
| :--- | :--- | :--- | :--- | :--- |
| `postgresql_rls` | PostgreSQL connectivity, pool saturation, migrations, RLS | 82 migrations, 100 tables `FORCE RLS` | Continuous | Core persistence and tenant isolation; latency threshold < 15ms |
| `realtime_hub_outbox` | Transactional outbox relay and dispatch loop | Backlog depth, lag seconds, listener status | Continuous | Event delivery to WebSocket subscribers; lag threshold < 5s |
| `job_worker_pool` | Background asynchronous task execution engine | Active tasks, worker concurrency, DLQ depth | Continuous | Processes asynchronous jobs; dead-letter queue must equal 0 |
| `wasm_script_sandbox` | Wasmtime AST compiler and script sandbox execution | Compiler state, memory limits, fuel budget | Continuous | Sandboxed custom fields; fuel caps prevent infinite execution loops |
| `agent_runtime_providers`| Health and latency of active AI model providers | `openai`, `gemini`, `ollama` provider status | Continuous | Informs sparkle completions and AI gates; reports monthly budget |
| `remote_runner_fleet` | Connected mTLS build runner nodes over port :8444 | Online runner count, heartbeat timestamp | Continuous | Distributed workload execution; heartbeats must arrive within 30s |
| `rate_limiter` | In-memory token bucket and IP throttle health | Bucket capacity, blocked IP count, error rate | Continuous | Protects API endpoints from volumetric denial-of-service |
| `realtime_pubsub_probe` | Active PostgreSQL LISTEN/NOTIFY latency measurement | Latency milliseconds (target < 1.0ms) | On Demand | Validates database pub/sub bus responsiveness |
| `websocket_ws_probe` | Real WebSocket ping/pong frame roundtrip measurement | Latency milliseconds (target < 50ms) | On Demand | Validates client-to-server WebSocket bidirectional messaging |

![Admin Diagnostics Realtime Probe Active](images/slice4-diagnostics-realtime-probe-active.png)

### Setting-by-Setting Technical Paragraphs

- **`postgresql_rls`:** Evaluates database health via `GET /api/v1/admin/diagnostics`. Asserts that the single-head Alembic migration tree is fully applied (82/82 migrations), connection pool saturation remains under 75%, and all 100 application tables enforce `FORCE ROW LEVEL SECURITY`. Connection latency is sampled continuously with healthy thresholds < 15ms.
- **`realtime_hub_outbox`:** Tracks the transactional outbox relay daemon (`database/outbox/relay.py`). Measures the unprocessed message queue depth, average dispatch lag (healthy < 5s), and PostgreSQL `LISTEN/NOTIFY` channel subscription status. Stalled outboxes trigger immediate administrative alerts.
- **`job_worker_pool`:** Monitors asynchronous background task executors responsible for webhook dispatch, automated snapshot creation, and audit logging. Reports total active tasks, concurrency utilization, and dead-letter queue (DLQ) depth. Any non-zero DLQ count indicates unhandled job failures requiring inspection.
- **`wasm_script_sandbox`:** Monitors the in-process Wasmtime runtime executing custom field formulas and transition helpers. Verifies compiler initialization, memory consumption caps (default 32 MiB / 33,554,432 bytes per instance), and fuel budget limits preventing CPU exhaustion.
- **`agent_runtime_providers`:** Asserts the availability and response latency of registered AI model providers (`gemini`, `openai`, `ollama`). Reports monthly token consumption against configured budget ceilings, warning administrators before cloud budget caps halt automated transition gates.
- **`remote_runner_fleet`:** Tracks external execution nodes connected via mutual TLS (mTLS) over dedicated port `:8444`. Reports active runner counts, certificate expiration dates, and heartbeat timestamps. Runners failing to report within 30 seconds are marked offline and their active leases rescheduled.
- **`rate_limiter`:** Reports the runtime state of in-memory token bucket rate limiters across public and authenticated routes. Tracks blocked request volumes and active IP throttle mappings, ensuring system resilience against abusive traffic.
- **`realtime_pubsub_probe` and `websocket_ws_probe`:** On-demand latency probes. The pub/sub probe (`POST /api/v1/admin/diagnostics/probes/realtime`) injects a synthetic outbox notification and captures `LISTEN/NOTIFY` roundtrip time (typically ~0.38ms). The WebSocket probe initiates a live `/ws` binary ping frame in the operator's browser, measuring connection setup (~13.7ms) and ping/pong roundtrip latency (~0.44ms).

---

## 14. Universal Object Graph Link Auditor Studio
The Universal Object Graph Link Auditor Studio (`/admin/link-auditor`) inspects, classifies, and remediates referential integrity anomalies across all registered entities.

![Link Auditor Studio - Desktop Light](images/slice4-link-auditor-1440x900-light.png)


### Link Auditor Studio Configuration Table

| Field Name | What It Controls | Allowed Values / Format | Default | Security / Operational Impact |
| :--- | :--- | :--- | :--- | :--- |
| `audit_ids` | Flagged link audit record UUIDs selected for purge | List of 1 to 200 UUIDs | Mandatory in purge | Scope of destructive link deletion in single atomic transaction |
| `reason` | Mandatory administrative justification for link purge | String (10 to 500 characters) | Mandatory in purge | Recorded in immutable activity ledger; rejects < 10 chars with 422 |
| `status_filter` | Filter tabs for inspecting audit record lifecycle | `unpurged`, `purged`, `resolved`, `all` | `unpurged` | Isolates active anomalies from resolved historical records |
| `reason_filter` | Filters links by formal invalidity category | All 7 `InvalidLinkReason` codes | `ALL` | Isolates specific defect patterns for forensic inspection |

![Link Auditor Integrity Scan Active](images/slice4-link-auditor-integrity-scan-active.png)

### Setting-by-Setting Technical Paragraphs

- **`audit_scan`:** Triggered via `POST /api/v1/admin/object-links:audit` (or the **Run Integrity Scan** button). Traverses `object_links` and returns summary counts across all 7 formal `InvalidLinkReason` codes without acquiring table locks.
- **`reason_filter`:** Allows administrators to filter detected anomalies across the 7 formal `InvalidLinkReason` classes:
  1. `DANGLING_SOURCE`: Source object UUID does not exist in the universal object spine.
  2. `DANGLING_TARGET`: Target object UUID does not exist in the database.
  3. `SOFT_DELETED_ENDPOINT`: One or both endpoints reference an object soft-deleted beyond the retention window.
  4. `ARCHIVED_POLICY_VIOLATION`: Link connects active and archived entities violating project archiving rules.
  5. `TYPE_MATRIX_VIOLATION`: Relation violates the registered link type matrix allowlist.
  6. `CROSS_WORKSPACE_LEAK`: Link connects entities across disjoint workspace boundaries without federation.
  7. `PERMISSION_SEVERED`: Endpoints span boundaries where caller or entity permissions have been severed.
- **`audit_ids`:** The explicit list of 1 to 200 audit record UUIDs submitted to `POST /api/v1/admin/object-links:purge`. Submissions with fewer than 1 or more than 200 items are rejected with HTTP 422.
- **`reason`:** The mandatory rationale string required by `POST /api/v1/admin/object-links:purge`. The string must contain at least 10 non-whitespace characters (e.g. `"Decommissioning orphaned test links post-cutover"`). Rationale strings containing fewer than 10 characters are rejected with HTTP 422.
- **`status_filter`:** Selects the display subset in the Studio UI: `unpurged` (flagged items requiring operator intervention), `purged` (historically purged records), `resolved` (links where the underlying anomaly was repaired), or `all`.
- **`immutable_audit_ledger`:** Every completed purge operation writes an immutable `INVALID_OBJECT_LINK_PURGED` event to `activity_records`. The response returns `purged_count` and the list of `activity_ids` emitted to the ledger for forensic verification.
