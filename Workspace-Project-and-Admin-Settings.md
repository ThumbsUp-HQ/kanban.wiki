# Workspace, Project, and Admin Settings Guide

Every workspace, project, personal, workflow, AI, MCP, import, and server setting in 👍kanban lives directly inside the web UI with instant validation and audit logging - no hand-editing YAML files or restarting containers. Use the map below to jump straight to any settings screen, review allowed values and defaults, and see what changes in real time.

---

## Settings Navigation Map

| Where You Click in the UI | Route | Who Can Edit | What You Configure |
| :--- | :--- | :--- | :--- |
| **Workspace Settings** | `/workspaces/:ws/settings` | Workspace Admin (AAL2) | Workspace name, default project privacy, session timeouts, trash retention, air-gap mode, groups, custom roles |
| **Project Settings** | `/projects/:proj/settings` | Project Admin | Project icon, feature toggles, workflow columns & WIP limits, priorities, labels, members, trash, danger zone |
| **Personal Settings** | `/settings/profile` | Any signed-in user | Display name, timezone, cropped avatar, password, Passkeys, TOTP 2FA, recovery codes, linked SSO accounts |
| **Workflow Automation & Git** | `/projects/:proj/settings/workflows` | Project Admin | Column transition rules, Wasm checks, AI QA gates, dry-run testing, read-only Git repo mirrors |
| **Custom Fields** | `/projects/:proj/settings/custom-fields` | Project / Workspace Admin | Manual fields, formulas, Wasm scripts, and two-admin approval for Workspace/Server scope |
| **Auth Cards** | `/admin/auth` | Server Admin (AAL2) | OIDC SSO, Active Directory / LDAPS, Local Admin card, users/groups/agents management |
| **AI Providers & Budgets** | `/admin/ai` or `/workspaces/:ws/settings` | Workspace / Server Admin | OpenAI, Gemini, and local Ollama models, failover order, daily/monthly token caps, hard AI freeze |
| **Autonomous Agents** | `/admin/agents` or `/projects/:proj/settings/agents` | Project / Server Admin | Agent personas, allowed MCP tools, CLI pipe (`agy`/`codex`), validation traces |
| **Remote Runners** | `/admin/agent-runners` | Server Admin (AAL2) | mTLS build/test runner pools, 15-minute enrollment tokens, revocation |
| **MCP Keys & OAuth Clients** | `/settings/mcp` & `/admin/oauth` | Users / Server Admin | Scoped MCP keys, OAuth client apps, RFC 8693 CI/CD federation, RFC 8628 `/activate` |
| **Migration Imports** | `/admin/imports` | Server / Workspace Admin | Lossless dry-run & live imports from Jira, Linear, GitHub Issues, and Plane |
| **System, Backups & Health** | `/admin/standalone`, `/admin/diagnostics`, `/admin/link-auditor` | Server Admin (AAL2) | Encrypted `.kbbak` backups, Compose export, 7-subsystem health probes, broken-link cleanup |

---

## Workspace Studio

Open **Workspace Settings** (`/workspaces/:ws/settings` or `/admin/workspace-settings`) to set organization-wide defaults: workspace display name, default project privacy, idle/absolute session timeouts, trash retention days, air-gap isolation, and export permissions. Saving requires an active 15-minute 2FA admin session (AAL2).

![Workspace Settings General and Policy Tab in Desktop Light Mode](images/slice5-workspace-settings-general-desktop-1440x900-light.png)
![Workspace Settings Nested Groups Management](images/slice5-workspace-settings-groups-nested-desktop-1440x900-light.png)
![Workspace Settings Trash and Retention Policy](images/slice5-workspace-settings-trash-retention-desktop-1440x900-light.png)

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
| `default_skip_loaded_sequence_numbers` | Agent-Safe Sequence Numbering policy toggle | Boolean (`true` / `false`) | `false` | Skips distracting sequence numbers (`13`, `69`, `88`, `404`, `420`, `666`, `1337`, `1488`) so AI agents stay focused on work |
| `issue_export_enabled` | Allows exporting work items to JSON or CSV archives | Boolean (`true` / `false`) | `true` | Controlled data exfiltration prevention |
| `issue_export_allowed_roles` | Explicit RBAC roles permitted to export work item data | List of role strings (`"workspace_admin"`, `"project_admin"`, `"member"`, `"guest"`) | `["workspace_admin", "project_admin", "member"]` | Restricts bulk export capability to authorized team members |
| `issue_import_enabled` | Allows lossless ingestion from external trackers | Boolean (`true` / `false`) | `true` | Gates administrative bulk ingestion workflows |
| `report_export_enabled` | Allows exporting statistical flow reports and audit logs | Boolean (`true` / `false`) | `true` | Governs access to compliance and telemetry exports |
| `report_export_allowed_roles` | Roles allowed to download statistical flow telemetry | List of role strings (`"ADMIN"`, `"MEMBER"`) | Both roles | Prevents unauthorized aggregation of engineering velocity data |

### Setting-by-Setting Technical Paragraphs (Workspace Settings)

- **name:** Internal database name representing the workspace tenant in PostgreSQL. Required during bootstrap and immutable across standard operation, binding the tenant scope for Row-Level Security policies.
- **slug:** URL-safe ASCII slug identifying the tenant in REST API endpoints (`/api/v1/workspaces/{slug}`) and browser URL routes (`/{slug}/projects`). Must be between 2 and 63 alphanumeric characters and hyphens.
- **display_name:** The human-facing label rendered on topbars, page document titles, mobile shells, and notification cards. Supports UTF-8 strings up to 80 characters.
- **default_project_visibility:** Sets the default privacy tier assigned when users create new projects: `"private"` (visible only to invited members and project admins, default) or `"workspace"` (visible to all authenticated workspace members).
- **session_idle_timeout_min:** Controls how long an idle user session stays active before requiring re-authentication (5 to 720 minutes, default 60 minutes).
- **session_absolute_timeout_min:** Hard maximum duration for any active session cookie regardless of activity (60 to 10080 minutes, default 720 minutes / 12 hours).
- **trash_retention_days:** Defines how many days soft-deleted work items, docs, stickies, and cycles stay in Trash (`/trash`) before automated permanent purge (7 to 365 days, default 30 days).
- **mcp_key_max_ttl_days:** Maximum lifetime allowed when minting MCP API keys (1 to 365 days, default 90 days).
- **air_gap_mode:** When `true`, blocks all outbound connections to cloud AI APIs and external webhooks at the transport layer, restricting AI execution strictly to LAN Ollama servers and on-prem runners.
- **default_skip_loaded_sequence_numbers:** Agent-Safe Sequence Numbering policy (overridable per project via `skip_loaded_sequence_numbers`). When enabled, ticket creation skips distracting numbers (`13`, `69`, `88`, `404`, `420`, `666`, `1337`, `1488`) and writes a `SEQUENCE_SKIPPED` audit event so coding agents do not misread `#404` as HTTP 404 or fixate on superstitions around `#13`.
- **issue_export_enabled:** Master toggle for `/api/v1/projects/{project}/issues/export` across UI and API.
- **issue_export_allowed_roles:** Role allowlist permitted to export tickets, defaulting to `["workspace_admin", "project_admin", "member"]` (excluding guests).
- **issue_import_enabled:** Controls access to bulk external tracker imports under `/api/v1/admin/imports`.
- **report_export_enabled:** Controls whether cycle-time and Monte Carlo flow telemetry reports can be downloaded as CSV or JSON.
- **report_export_allowed_roles:** Minimum permission tier (`"ADMIN"` and/or `"MEMBER"`) allowed to export engineering flow reports.

### Step-by-Step Guide: Configuring Workspace Policies and Trash Retention

1. Click your workspace settings link in the sidebar (or navigate to `/workspaces/<slug>/settings`).
2. Under **General & Policy**, update **Display Name**, confirm your **Workspace Slug**, and pick **Default Project Visibility** (`Private` or `Workspace`).
3. Set **Session Idle Timeout** (default `60` minutes) and **Session Absolute Timeout** (default `720` minutes).
4. Adjust **Trash Retention Days** (`7` to `365` days, default `30`).
5. Enable **Air-Gap Mode** if running offline with local Ollama only, and confirm **Allowed Export Roles**.
6. Click **Save Settings**. Changes apply immediately across the workspace.

![Workspace Settings Dark and Responsive Viewports](images/slice5-workspace-settings-general-desktop-1440x900-dark.png)
![Workspace Settings Tablet Landscape](images/slice5-workspace-settings-general-tablet-landscape-1024x768.png)
![Workspace Settings Tablet Portrait](images/slice5-workspace-settings-general-tablet-portrait-768x1024.png)
![Workspace Settings Mobile Portrait](images/slice5-workspace-settings-general-mobile-portrait-390x844.png)

---

## Project Studio & Personal Settings

**Project Settings** (`/projects/:proj/settings`) organizes project governance into 3 top-level groups (**Standard**, **Security**, **Advanced**) across 14 focused tabs: General, Features, States & WIP, Priorities, Labels, Members & Access, Roles & Permissions, MCP Keys, Public Share, Workflow Automation, Custom Fields, AI & Agents, Trash & Retention, and Danger Zone. **Personal Settings** (`/settings/profile`) lets every user configure their display name, timezone, cropped avatar, password, Passkeys, TOTP 2FA, recovery codes, and linked SSO accounts.

![Project Settings Standard General Tab](images/54-project-settings-studio.png)
![Project Settings Priorities Tab in Desktop Light Mode](images/slice5-project-settings-priorities-desktop-1440x900-light.png)
![Project Settings States and WIP Limits Form and Table](images/55-project-workflow-states-wip.png)
![Project Settings WIP Limits Overview in Desktop Light Mode](images/slice5-project-settings-wip-limits-desktop-1440x900-light.png)
![Project Settings Danger Zone Two-Stage Deletion](images/slice5-project-settings-danger-zone-desktop-1440x900-light.png)

### Project Studio Configuration Table

| Field Name | What It Controls | Allowed Values / Format | Default | Security / Operational Impact |
| :--- | :--- | :--- | :--- | :--- |
| `name` | Human-readable project display name | UTF-8 String (1 to 120 characters) | Required at creation | Scoped to workspace; surfaced in topbars and command palette |
| `key` | Issue identifier prefix (e.g. `KAN`, `CORE`) | Uppercase ASCII alphanumeric `^[A-Z][A-Z0-9]{1,9}$` (2 to 10 chars) | Required at creation | Immutable; generates unique issue keys across all surfaces |
| `skip_loaded_sequence_numbers` | Per-project Agent-Safe Sequence Numbering toggle | Boolean (`true` / `false`) | Inherits workspace default (`false`) | Skips distracting numbers (`13`, `69`, `88`, `404`, `420`, `666`, `1337`, `1488`) during allocation |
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

- **name:** Project title rendered in breadcrumbs, issue peek drawers, and workspace cards (max 120 characters).
- **key:** Immutable uppercase prefix for ticket keys (`KAN-1`, `KAN-2`), matching `^[A-Z][A-Z0-9]{1,9}$` (2 to 10 characters).
- **skip_loaded_sequence_numbers:** Per-project override for Agent-Safe Sequence Numbering, bypassing distracting numbers (`13`, `69`, `88`, `404`, `420`, `666`, `1337`, `1488`) and logging `SEQUENCE_SKIPPED`.
- **state_name:** Column title (`Backlog`, `In Progress`, `In Review`, `Done`). Renaming updates active cards immediately without altering audit history.
- **group:** Lifecycle phase (`backlog`, `unstarted`, `started`, `completed`, `cancelled`) powering cycle burn-downs, cumulative flow charts, and throughput forecasts.
- **color_hex:** 7-character `#RRGGBB` accent color applied to column headers and state pills.
- **sort_order:** Left-to-right column order on the Kanban board.
- **is_default:** Initial state for newly quick-created issues (exactly one default state per project).
- **wip_soft_limit:** Advisory WIP threshold (1 to 999) showing an amber badge when exceeded.
- **wip_hard_limit:** Blocking WIP limit (1 to 999, `>= wip_soft_limit`) enforced at the API (`422 HARD_WIP_LIMIT_EXCEEDED`).
- **priority_slug & priority_label:** Machine slug (`urgent`, `high`, `medium`, `low`) and human label with emoji.
- **exclusive_group:** Optional tag group enforcing single-select mutual exclusion (picking `env:prod` automatically clears `env:staging`).

### Step-by-Step Guide: Setting Project WIP Limits and Workflow States

1. Open your project and select **Project Settings -> Standard -> States & WIP**.
2. Click **Add State** (or **Edit** on an existing row) to set the **State Name**, **Lifecycle Stage** (`backlog`, `unstarted`, `started`, `completed`, `cancelled`), **Color**, and **Default** toggle.
3. Expand **Advanced State Limits & Sorting** to set **Sort Order**, advisory **Soft WIP Limit**, and blocking **Hard WIP Limit** (`0` = unlimited).
4. Reorder lanes with the up/down controls and save. Board columns update live across connected WebSockets.

### Project General Settings and Icons
The **General** tab (`Standard -> General`) configures core project identity and default policies:
- **Project Icon:** Uses `EntityIconPicker` to choose between auto-generated `letters`, semantic `emoji`, or uploaded `image` avatar (persisted under `URI-03` entity icon routes).
- **Project Name & Description:** Display title (1 to 120 characters) and canonical UTF-8 Markdown project brief.
- **Enable Modules & Default Modules:** Enables project modules and selects which modules auto-attach to newly created work items.
- **Agent-Safe Sequence Numbering (`skip_loaded_sequence_numbers`):** Project-level override skipping distracting sequence numbers (`13`, `69`, `88`, `404`, `420`, `666`, `1337`, `1488`).
- **Auto-Archive Days & Default Workflow Gate Timeout:** Optional archival window (1 to 365 days) after completion/cancellation, and project default workflow interceptor deadline (1,000 to 600,000 ms, or inherit agent default).

### Project Feature Toggles
The **Features** tab (`Standard -> Features`) exposes non-destructive tri-state overrides (`Inherit (On/Off)`, `Enabled`, `Disabled`) per project without deleting existing items:
- **Work Items (Issues):** Core issue list, issue creation, detail drawer, search, and comments remain permanently active (`issues: true`).
- **Project Layouts:** Independently toggles **Board**, **Table**, **Calendar**, and **Timeline** layouts.
- **Project Planning & Knowledge:** Independently toggles **Cycles**, **Modules**, **Project Stickies**, **Project Docs**, **Analytics**, and **Saved Views**.

### Project Workflow States and WIP Limits
The **States & WIP** tab (`Standard -> States & WIP`) defines board columns and concurrency limits:
- **State Group:** Maps each state to `backlog`, `unstarted`, `started`, `completed`, or `cancelled`.
- **Default State:** Marks the initial column for new work items (exactly one default state per project).
- **Sort Order & WIP Limits:** Sets horizontal column order (`sort_order`), advisory amber **Soft WIP Limit** (`wip_soft_limit`), and API-enforced **Hard WIP Limit** (`wip_hard_limit >= wip_soft_limit`, `0` = unlimited).

### Project Priorities
The **Priorities** tab (`Standard -> Priorities`) manages custom priority tiers:
- **Priority Slug:** Normalized lowercase key (`^[a-z][a-z0-9_-]{0,31}$`) used in filters, formulas, and MCP queries.
- **Sort Order & Default:** Controls ranking order (`Auto (+10)`) and designates the fallback priority for new tickets.

### Project Labels
The **Labels** tab (`Standard -> Labels`) defines color-coded tags and mutual-exclusion rules:
- **Exclusive Group (`exclusive_group`):** Optional group tag (e.g., `env`, `tier`) enforcing single-selection per group.

### Project Members and Access
The **Members & Access** tab (`Security -> Members & Access`) assigns Users, Groups, and Agent principals to project roles:
- **Inspect Effective Access:** Opens the live `AccessInspectorPopover` showing direct role bindings, inherited workspace scopes, and effective capability masks.
- **Member Role:** Assigns `MEMBER` (read & write), `PROJECT_ADMIN` (full project control), or `VIEWER` (read-only) alongside custom RBAC role labels.

### Project Trash and Retention
The **Trash & Retention** tab (`Advanced -> Trash & Retention`) lists soft-deleted work items, cycles, modules, stickies, and docs filtered by entity kind, showing remaining retention days and 1-click **Restore**.

### Project Danger Zone and Deletion
The **Danger Zone** tab (`Advanced -> Danger Zone`) requires two-stage confirmation (`destructive:request` + `destructive:execute`) with blast-radius counters and exact phrase matching:
- **Move Project to Trash (Stage 1):** Soft-deletes the project and child items into Trash for the configured workspace retention period.
- **Permanent Purge (Stage 2):** `SERVER_ADMIN`-only irreversible purge requiring fresh AAL2 step-up after Stage 1 trash placement.

#### Responsive Project Settings Views (Dark, Tablet, Mobile)

![Project Priorities Dark](images/slice5-project-settings-priorities-desktop-1440x900-dark.png)
![Project Priorities Tablet Landscape](images/slice5-project-settings-priorities-tablet-landscape-1024x768.png)
![Project Priorities Tablet Portrait](images/slice5-project-settings-priorities-tablet-portrait-768x1024.png)
![Project Priorities Mobile Portrait](images/slice5-project-settings-priorities-mobile-portrait-390x844.png)
![Project WIP Limits Dark](images/slice5-project-settings-wip-limits-desktop-1440x900-dark.png)
![Project WIP Limits Tablet Landscape](images/slice5-project-settings-wip-limits-tablet-landscape-1024x768.png)
![Project WIP Limits Tablet Portrait](images/slice5-project-settings-wip-limits-tablet-portrait-768x1024.png)
![Project WIP Limits Mobile Portrait](images/slice5-project-settings-wip-limits-mobile-portrait-390x844.png)
![Project Danger Zone Dark](images/slice5-project-settings-danger-zone-desktop-1440x900-dark.png)
![Project Danger Zone Tablet Landscape](images/slice5-project-settings-danger-zone-tablet-landscape-1024x768.png)
![Project Danger Zone Tablet Portrait](images/slice5-project-settings-danger-zone-tablet-portrait-768x1024.png)
![Project Danger Zone Mobile Portrait](images/slice5-project-settings-danger-zone-mobile-portrait-390x844.png)

---

### Personal Settings

Open **Personal Settings** (`/settings/profile`) to update your display name, local timezone, cropped profile avatar, password, WebAuthn Passkeys, TOTP authenticator app, one-time recovery codes, and linked external SSO accounts.

![Personal Settings Profile and Timezone Screen in Desktop Light Mode](images/slice5-personal-settings-desktop-1440x900-light.png)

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

- **display_name:** Public name rendered on comments, avatars, activity feeds, and assignees; stripped of zero-width and control characters.
- **timezone:** Selected from 15 canonical IANA timezones (`America/New_York`, `Europe/London`, `Asia/Tokyo`, `UTC`). Timestamps stay stored as UTC in PostgreSQL and format locally in the browser.
- **avatar:** Uploaded via `PUT /api/v1/auth/me/avatar`. Server checks MIME magic bytes, rejects SVG fail-closed, and re-encodes sanitized PNG output.
- **current_password & new_password:** Rotating your local password via `POST /api/v1/auth/me/password` requires your current password plus 12+ characters (14+ for Server Admins) and revokes active sessions on other devices.
- **passkeys:** Enrolls Touch ID, Face ID, Windows Hello, or hardware FIDO2 keys with **Test Key**, **Rename**, and **Remove** actions.
- **totp_enabled & recovery_codes:** Configures RFC 6238 authenticator apps alongside 10 single-use recovery codes.
- **linked_identities:** Connects or unlinks Google, GitHub, OIDC, or LDAP accounts (unlinking requires AAL2).

### User Avatars & Profile Media

User profile pictures enforce strict client-side cropping and server-side image re-encoding:

- **Supported Formats:** `image/png`, `image/jpeg`, and `image/webp`. Active SVG and scriptable formats are rejected fail-closed.
- **Size Limit & Cropping:** Client accepts uploads up to 5 MB (5,242,880 bytes) inside `AvatarCropModal` (320x320 crop frame, 1.0x to 4.0x zoom, pointer drag, mouse wheel, keyboard arrows, pinch-to-zoom), exporting a normalized 512x512 PNG before `PUT /api/v1/auth/me/avatar` enforces the 2 MiB backend limit.
- **Lightbox & EXIF Stripping:** `AvatarLightboxModal` inspects avatars in a 440x440 viewport up to 4.0x zoom, while the backend re-encodes uploads through Pillow to strip EXIF metadata and GPS tags.

![Personal Settings Dark and Responsive Views](images/slice5-personal-settings-desktop-1440x900-dark.png)
![Personal Settings Tablet Landscape](images/slice5-personal-settings-tablet-landscape-1024x768.png)
![Personal Settings Tablet Portrait](images/slice5-personal-settings-tablet-portrait-768x1024.png)
![Personal Settings Mobile Portrait](images/slice5-personal-settings-mobile-portrait-390x844.png)

---

## Workflow Transition Studio & Git Repo Bindings

Open **Project Settings -> Advanced -> Workflow Automation** (`/projects/:proj/settings/workflows`) to add fast column checks, attach AI QA gates, run non-destructive dry-run tests, and bind read-only Git repository mirrors.

![Workflow Transition Studio Configuring Default Gate Timeout and Column Hooks](images/15-workflow-transition-studio.png)
![Workflow Transition Studio Dry-Run Drawer Testing a Transition Hook](images/50-workflow-studio-dry-run-drawer.png)
![Bind Read-Only Bare Git Mirror Modal](images/51-workflow-bind-git-repo-modal.png)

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
| `timeout_ms` | Maximum allowed execution time in milliseconds | Integer between 1000 and 600000 ms (10m) | 60000 for Agent | Resolves `hook -> project -> agent -> 60000`, capped by `provider.settings.timeout_ms` |
| `allowed_mutable_fields` | Explicit field allowlist for mutator hooks | List of field names (`labels`, `priority`, `assignees`, `start_date`, `due_date`, `cycle`, `custom_fields.<slug>`) | `[]` (Empty) | Enforces least-privilege mutation; `state` and `description` are forbidden |
| `repo_slug` | Identifier for project bare Git mirror | Regex `^[a-z0-9][a-z0-9-]{1,62}$` | Required | Names binding in API; bare mirror stored at `<KANBAN_REPO_MIRROR_DIR>/<workspace_id>/<binding_id>.git` |
| `remote_url` | Upstream Git repository clone URL | HTTPS or SSH Git URL | Required | Validated against SSRF policy before initiating background fetch |
| `default_ref` | Primary branch or ref used for agent diff inspections | Valid Git ref name (e.g. `main`, `master`) | `"main"` | Baseline target branch used by reality-checker audits |
| `access_mode` | Storage access mode for repository mirror | `"ro_vfs_mount"`, `"bare_git_tools"` | `"ro_vfs_mount"` | Enforces read-only filesystem or git tool execution |
| `credential` | Optional credential reference for private repository authentication | `null`, `"workspace-pat"`, `"ssh-key"` | `null` | Secure token reference stored in credentials vault |

### Setting-by-Setting Technical Paragraphs (Workflow Transition Studio & Repo Bindings)

- **name, from_state, to_state:** Names the rule (`qa-done-gatekeeper`) and matches moves from a specific column (or wildcard `null`) into a protected destination column (`Done`).
- **hook_kind & failure_policy:** `sync_validator` runs fast in-process checks (<25ms); `sync_mutator` updates safe metadata fields; `agent_interceptor` runs an async AI reviewer against your read-only repo. `fail_closed` blocks incomplete moves; `fail_open_warn` logs warnings without blocking.
- **wasm_module_sha256:** Pins the exact SHA-256 hash of compiled Wasm bytecode.
- **agent & timeout_ms:** Selects the agent slug and timeout (`1,000` to `600,000` ms, default `60,000` ms, resolved `hook -> project -> agent -> 60000` and capped by provider timeout).
- **allowed_mutable_fields:** Restricts mutators to `labels`, `priority`, `assignees`, `start_date`, `due_date`, `cycle`, and `custom_fields.<slug>` (never `state` or `description_markdown`).
- **repo_slug, remote_url, default_ref, access_mode, credential:** Binds an HTTPS or SSH Git remote (with private-IP SSRF blocking) into `<KANBAN_REPO_MIRROR_DIR>/<workspace_id>/<binding_id>.git` for read-only inspection (`ro_vfs_mount` or `bare_git_tools`).

### Step-by-Step Guide: Attaching Workflow Transition Hooks with Dry-Run

1. Open `/projects/<PROJECT_KEY>/settings/workflows`.
2. Locate your target transition (for example, `In Review -> Done`) and click **+ Add Hook**.
3. Enter a **Hook Name**, choose **Hook Kind** (`sync_validator`, `sync_mutator`, or `agent_interceptor`), and choose **Failure Policy**.
4. Pick the Wasm module, agent definition (with timeout between `1,000` and `600,000` ms), or allowed mutable fields, then save.
5. Click **Dry-Run Against Sample Ticket** (or pick an existing issue) and click **Run Dry-Run** to verify timings and verdicts without changing database state.

### Step-by-Step Guide: Binding Git Repositories

1. Scroll to **Repository Bindings** on `/projects/<PROJECT_KEY>/settings/workflows` and click **+ Bind Git Repository**.
2. Enter **Repository Identifier / Slug**, **Remote Git URL**, **Default Branch / Ref** (`main`), **Access Mode** (`Read-Only Virtual Filesystem Mount` or `Bare Git Tools`), and optional credential secret.
3. Click **Bind Repository**, then **Refresh Mirror** to verify your initial read-only fetch completes.

![Workflow Studio Dark and Responsive Views](images/slice5-workflow-studio-desktop-1440x900-dark.png)
![Workflow Studio Tablet Landscape](images/slice5-workflow-studio-tablet-landscape-1024x768.png)
![Workflow Studio Tablet Portrait](images/slice5-workflow-studio-tablet-portrait-768x1024.png)
![Workflow Studio Mobile Portrait](images/slice5-workflow-studio-mobile-portrait-390x844.png)

---

## Custom Fields Studio & Dual-Control Escalation

Open **Project Settings -> Advanced -> Custom Fields** (`/projects/:proj/settings/custom-fields`) to add manual fields, formula badges, WebAssembly modules, or Linux-isolated scripts. Project-scoped fields work right away; requesting Workspace or Server scope triggers two-admin AAL2 sign-off.

![Custom Fields Studio in Desktop Dark Mode](images/slice5-custom-fields-studio-desktop-1440x900-dark.png)
![Custom Fields Tier A Wasm Editor](images/slice5-custom-fields-editor-tier-a-desktop-1440x900-light.png)
![Custom Fields Structured Output Formats](images/slice5-custom-fields-structured-format-desktop-1440x900-light.png)
![Custom Fields Two-Admin Dual-Control Escalation Approval](images/slice5-custom-fields-escalation-dual-control-desktop-1440x900-light.png)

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

- **name & slug:** Display label (`1` to `80` characters) and derived ASCII key used in formulas and JSON payloads.
- **flavor & sandbox_tier:** UI defaults to `"scalar"` (`CustomFieldDefinitionEditor.tsx`); `"formula"` runs Python AST math (<5ms); `"wasm"` runs WebAssembly via `wasmtime` (<25ms, API default); `"nsjail"` runs isolated container scripts (<250ms, gated in standalone mode).
- **credential_mode & target_scope:** Defaults to `"INVOKING_USER"` in `"PROJECT"` scope. Requesting `"PROJECT_ADMIN_SP"`, `"SERVER_ADMIN_SP"`, `"WORKSPACE"`, or `"SERVER"` requires cryptographic two-admin approval.
- **output_format & format_metadata:** Supports `text`, `number`, `badge`, `severity_pill`, `url`, `markdown_snippet`, and `json_table`.
- **script_source & egress_allowlist:** Script contents are SHA-256 signed at commit; `nsjail` network egress is disabled unless domains are explicitly allowlisted.
- **approval_status & aal2_freshness:** Tracks dual-control approval states requiring AAL2 verification within 900 seconds.

### Step-by-Step Guide: Authoring and Requesting Dual-Control Custom Scripted Fields

1. Open `/projects/<PROJECT_KEY>/settings/custom-fields` and click **+ New Field**.
2. Enter **Name** and **Slug**, pick **Flavor** (`formula` or `wasm`), and select **Output Format**.
3. If elevating **Target Scope** to `WORKSPACE` or `SERVER` (or selecting an elevated **Credential Mode**), review the Dual-Control warning banner.
4. Click **Test Execute** to verify results in memory, then click **Save & Request Escalation**.
5. A second Workspace or Server Administrator inspects the SHA-256 manifest, clicks **Approve Escalation**, and completes AAL2 verification.

![Custom Fields Studio Responsive Tablet and Mobile Views](images/slice5-custom-fields-studio-tablet-landscape-1024x768.png)
![Custom Fields Studio Tablet Portrait](images/slice5-custom-fields-studio-tablet-portrait-768x1024.png)
![Custom Fields Studio Mobile Portrait](images/slice5-custom-fields-studio-mobile-portrait-390x844.png)

---

## Authentication Studio

Open **Administration -> Auth Cards** (`/admin/auth`) to configure SSO, Active Directory / LDAPS, Passkeys, TOTP 2FA, and **Workspace Settings -> Roles & Permissions** to customize RBAC roles. For step-by-step setup, see [Single Sign-On (SSO), Active Directory / LDAP, Passkeys, and 2FA](SSO-LDAP-Passkeys-and-2FA) and [Roles, Team Permissions, and Guest Access](Roles-Permissions-and-Guest-Access).

![Multi-Card Authentication Login Surface in Desktop Light Mode](images/slice1-desktop-1440x900-light.png)

### Authentication Studio Configuration Table

| Field Name | What It Controls | Allowed Values / Format | Default | Security / Operational Impact |
| :--- | :--- | :--- | :--- | :--- |
| `provider_kind` | Underlying identity protocol card | `LOCAL_ADMIN`, `OAUTH2`, `OIDC`, `LDAP` | Required | Determines credential validation handshake, secret custody, and token exchange |
| `slug` | URL-safe card identifier used in auth routes | Lowercase ASCII `^[a-z0-9][a-z0-9-]{1,46}[a-z0-9]$` (3 to 48 chars) | Required | Formats callback and login endpoints (e.g. `/api/v1/auth/oidc/{slug}/start`) |
| `display_name` | User-facing card title rendered on `/login` screen | UTF-8 String (1 to 100 characters) | Required | Displayed directly on login buttons and cards |
| `button_subtext` | Optional explanatory subtext beneath button | UTF-8 String (up to 200 characters) or null | None | Guides users on credential format or organizational tenant |
| `icon_preset` | Visual icon rendered inside login card button | `key`, `shield`, `google`, `github`, `microsoft`, `ldap`, `terminal` | `key` | Provides immediate visual recognition on `/login` container |
| `is_enabled` | Master active state toggle for the card | Boolean (`true` / `false`) | `false` | Disabled cards reject login attempts immediately with 403 FORBIDDEN |
| `sort_rank` | Fractional rank ordering on `/login` screen | Fractional-index midpoint string (e.g. `"V00V"`, `"kV0FV"`) computed via `midpoint_rank()` | Derived | Lower ranks appear first; allows prioritizing corporate SSO over fallback admin |
| `auto_provision_users` | Automatic local user creation on first SSO login | Boolean (`true` / `false`) | `false` | When true, new users are provisioned in workspace with default role |
| `allowed_email_domains` | Domain allowlist for user registration and SSO | Array of domain strings (e.g. `["corp.example.com"]`) | Empty list (Allow all) | Rejects unmatched email claims during OIDC and LDAP authentication |
| `public_config` | Non-sensitive provider configuration dictionary | JSON object | `{}` | Exposes discovery URLs and client IDs without leaking secrets |
| `secret` | Sensitive client secret or bind password | Write-only string | None | Encrypted at rest via AES-256-GCM envelope encryption (`MASTER_KEK`) |
| `google_oauth_json` | Google Cloud Console client secret JSON | Valid JSON string (up to 32,768 characters) | None | Quick-import payload automatically parsed and verified by backend |

### Active Directory and LDAPS Configuration Table

| Field Name | What It Controls | Allowed Values / Format | Default | Security / Operational Impact |
| :--- | :--- | :--- | :--- | :--- |
| `url` | Directory connection URL with scheme and host | `^(ldaps\|ldap)://[A-Za-z0-9.-]+(:[0-9]{1,5})?$` | Required | Plaintext unencrypted LDAP rejected; requires `ldaps://` or `ldap://` with StartTLS |
| `transport_mode` | Cryptographic transport security protocol | `ldaps` (implicit TLS on port 636), `starttls` (explicit StartTLS on port 389) | `ldaps` | Enforces TLS handshake before transmitting bind credentials |
| `ca_cert_pem` | Custom enterprise Certificate Authority bundle | PEM-formatted X.509 certificate string (max 64 KiB) | None | Pins enterprise root CA; rejects untrusted self-signed certificates |
| `spki_sha256_pins` | Subject Public Key Info SHA-256 pin hashes | Array of 64-hex SHA-256 strings (up to 4 pins) | `[]` | Cryptographically pins public key identity; prevents rogue CA issuance |
| `service_bind_dn` | Service account Distinguished Name | LDAP DN string (up to 512 chars) or null | None | Read-only service principal used for user lookup and group searches |
| `base_dn` | Directory search subtree root Distinguished Name | LDAP DN string (1 to 512 chars) | Required | Scopes user search to authorized organizational container (e.g. `OU=Users,DC=corp,DC=com`) |
| `user_search_filter` | LDAP query filter for user account resolution | LDAP filter expression substituting `{username}` | `(&(objectClass=person)(uid={username}))` | Resolves login username to directory user; AD preset uses `sAMAccountName` |
| `subject_attribute` | Attribute providing immutable user identity | ASCII attribute name (e.g. `entryUUID`, `objectGUID`) | `entryUUID` | Binds external user identity immutably across username renames |
| `email_attribute` | Attribute containing user email address | ASCII attribute name (e.g. `mail`) | `mail` | Source of verified user email address for workspace mapping |
| `display_name_attribute` | Attribute containing user full name | ASCII attribute name (e.g. `displayName`, `cn`) | `cn` | Displayed on user profile and activity ledger |
| `member_of_attribute` | Attribute containing direct group memberships | ASCII attribute name (e.g. `memberOf`) | `memberOf` | Evaluated during group membership extraction and role mapping |
| `group_dn_map` | Dictionary mapping directory group DNs to roles | JSON dictionary of `{dn: role_slug}` (up to 200 mappings) | `{}` | Automatically provisions mapped workspace and project roles upon login |
| `access_mode` | Access restriction policy | `any_user` (all valid users), `group_restricted` (member of allowed group) | `any_user` | When restricted, users not in `user_groups` or `admin_groups` are denied entry |
| `admin_groups` | Directory group names granting admin authority | Array of group names (up to 200 chars each) | `[]` | Grants `SERVER_ADMIN` or `WORKSPACE_ADMIN` to authenticated group members |
| `user_groups` | Directory group names granting member authority | Array of group names (up to 200 chars each) | `[]` | Grants baseline member access when `access_mode` is `group_restricted` |

### OpenID Connect (OIDC) and Google OAuth Configuration Table

| Field Name | What It Controls | Allowed Values / Format | Default | Security / Operational Impact |
| :--- | :--- | :--- | :--- | :--- |
| `issuer_url` | OIDC discovery endpoint base URL | Valid HTTPS URL | Required | Fetches `/.well-known/openid-configuration` and cryptographic JWKS keys |
| `client_id` | OAuth application client identifier | ASCII string | Required | Identifies application to identity provider authorization server |
| `client_secret` | OAuth application client secret | Write-only secret string | Required | Stored encrypted in PostgreSQL; never returned in REST responses |
| `scopes` | OIDC OAuth scope parameters | Array of scope strings in API; comma-separated in drawer | `["openid", "email", "profile"]` | Must include `openid` and `email` for verified claim extraction |
| `redirect_uri` | Callback endpoint registered with IdP | Fixed format `/api/v1/auth/oidc/{slug}/callback` | Derived | Enforces strict origin matching against current deployment URL |
| `require_email_verified` | Rejects unverified IdP email addresses | Boolean (`true`) | `true` | If `email_verified: false`, rejects authentication with 403 EMAIL_NOT_VERIFIED |

### Personal Security and Multi-Factor Authentication Configuration Table

| Field Name | What It Controls | Allowed Values / Format | Default | Security / Operational Impact |
| :--- | :--- | :--- | :--- | :--- |
| `rp_name` | WebAuthn Relying Party display name | Canonical string `👍kanban` | `👍kanban` | Displayed by browser and hardware security keys during passkey prompts |
| `rp_id` | WebAuthn Relying Party domain identifier | Strict ASCII FQDN without protocol or port | Hostname of deployment | Must match browser origin to prevent credential theft or relay attacks |
| `totp_secret` | High-entropy base32 secret for TOTP | Base32 string (RFC 6238) | Generated on enroll | Validates 6-digit one-time codes with 30s step interval and +/- 1 drift |
| `recovery_codes` | Backup emergency recovery codes | Array of 10 single-use high-entropy recovery codes | 10 codes | Single-use emergency codes stored as salted hashes for break-glass recovery |
| `websudo_duration_seconds` | Duration of elevated AAL2 administrator session | Integer (seconds) | `900` (15 minutes) | Sliding window for sensitive mutations; explicit drop via `/aal2/drop` |
| `lockout_prevention_layer` | Anti-lockout verification enforcement | `db_trigger`, `handshake_probe_15m` | Both active | Blocks disabling LOCAL_ADMIN without verified interactive admin login within 15m |

### Granular RBAC Policy Builder Configuration Table

| Field Name | What It Controls | Allowed Values / Format | Default | Security / Operational Impact |
| :--- | :--- | :--- | :--- | :--- |
| `rbac_scope_tier` | Administrative scope tier of the role | `system admin`, `workspace admin`, `project admin` | `workspace admin` | Governs role hierarchy and locks lower-tier admins from editing parent roles |
| `role_slug` | Unique lowercase identifier for custom role | Lowercase ASCII `^[a-z0-9][a-z0-9-]{1,46}[a-z0-9]$` | Required | Identifies role in database bindings and audit ledger records |
| `role_name` | Human-readable role title | UTF-8 String (1 to 100 characters) | Required | Displayed on user management surfaces, member cards, and badges |
| `color_hex` | UI badge accent color | 7-character hex code (e.g. `#4f46e5`) | `#6b7280` | Distinguishes role visually across member tables and peek drawers |
| `rbac_permissions` | List of granted granular permissions | Array of permission strings from 30 canonical keys | `[]` | Evaluated with explicit DENY precedence (`effective = allow & (~deny)`) |

![Custom RBAC Policy Builder in Workspace Settings](images/slice1-custom-rbac-policy-builder.png)

### Setting-by-Setting Technical Paragraphs

- **Authentication Cards (`provider_kind`, `slug`, `sort_rank`, `secret`, `google_oauth_json`):** Each card maps a login route (`/api/v1/auth/oidc/{slug}/start` or `/api/v1/auth/ldap/{slug}/login`), orders itself via fractional `midpoint_rank()`, and encrypts client secrets via AES-256-GCM envelope encryption (`MASTER_KEK`).
- **LDAPS / Active Directory (`url`, `transport_mode`, `ca_cert_pem`, `spki_sha256_pins`, `group_dn_map`):** Rejects unencrypted plaintext LDAP, validates against custom CA bundles or up to 4 SHA-256 SPKI pins, and maps AD groups directly to roles.
- **OIDC & Lockout Guard (`issuer_url`, `require_email_verified`, `lockout_prevention_layer`):** Requires verified email claims (`403 EMAIL_NOT_VERIFIED` if unverified) and blocks disabling `LOCAL_ADMIN` until an external `SERVER_ADMIN` has completed an interactive login within 15 minutes (`handshake_probe_15m`).

---

## AI Providers Studio

Open **Administration -> AI Providers** (`/admin/ai` or `/workspaces/:ws/settings`) to connect OpenAI, Google Gemini, or local Ollama models, set failover order, and enforce daily or monthly token budgets.

![AI Providers and Token Caps Studio Listing Ollama and Gemini](images/43-admin-ai-studio-providers.png)
![AI Providers Studio Desktop Light Overview](images/slice2-ai-studio-1440x900-light.png)
![Register AI Provider Drawer with Write-Only API Secret Input](images/slice2-ai-provider-drawer-create.png)
![Token Budget Modal with Unlimited Quota Option](images/slice2-ai-budget-modal-unlimited.png)
![Token Budget Modal with Hard AI Freeze Warning](images/slice2-ai-budget-modal-freeze.png)

### AI Providers Studio Configuration Table

| Field Name | What It Controls | Allowed Values / Format | Default | Security / Operational Impact |
| :--- | :--- | :--- | :--- | :--- |
| `provider_kind` | Underlying AI runtime architecture | `gemini`, `openai`, `ollama` | Required | Governs protocol serialization, tool calling format, and streaming handlers |
| `display_name` | Human-readable provider label | UTF-8 String (1 to 80 characters) | Required | Displayed on provider cards, failover stack, and token ledger |
| `base_url` | Upstream API endpoint address | Valid HTTP or HTTPS URL | Provider default | Local Ollama uses `http://127.0.0.1:11434`; cloud requires HTTPS |
| `api_key` | Secret cryptographic provider credential | String (Write-only custody) | None | Stored encrypted in PostgreSQL; zero `input[type="password"]` fields in drawer DOM |
| `model_allowlist` | Permitted model identifiers for dispatch | Array of strings (`>= 1` non-empty model IDs) | Probed list | Only allowlisted models are accessible for completion and agent execution |
| `timeout_ms` / `cutoff_timeout_ms` | Hard ceiling on provider HTTP transactions | Integer between 1000 and 600000 ms (10m) | 30000 ms | Upstream requests exceeding timeout fail closed with `GATE_TIMEOUT` (up to 600s) |
| `temperature` | Randomness parameter for model sampling | Float between 0.0 and 2.0 | 0.7 | Low values (`0.1` to `0.3`) ensure deterministic verification gate verdicts |
| `top_p` | Nucleus sampling probability cutoff | Float between 0.0 and 1.0 | 1.0 | Filters tail tokens; 1.0 evaluates the full cumulative distribution |
| `max_tokens` | Maximum generation token ceiling | Integer between 1 and 128000 tokens | 4096 | Constrains generation size to avoid runaway completion loops |
| `num_ctx` | Ollama context window token size (`provider-num-ctx-input`, `ollama` only) | Integer between 2048 and 262144 (`> max_tokens`) | 65536 | Stored in `settings.num_ctx` (or `KANBAN_OLLAMA_NUM_CTX` env); must exceed `max_tokens` |
| `allowed_ollama_cidrs` | SSRF CIDR pinning allowlist for Ollama | List of IPv4/IPv6 CIDR networks | Auto from `base_url` | Prevents DNS rebinding/SSRF; auto-populates loopback or host `/32`/`/128` |
| `mtls_client_cert_pem` | Client certificate for mutual TLS | Valid PEM certificate block or empty | None | Enables certificate-authenticated transport to private gateways |
| `is_enabled` | Master active toggle for the provider | Boolean (`true` / `false`) | `true` | Disabled providers are skipped during model probing and runtime dispatch |
| `period_kind` | Accounting duration for consumption caps | `daily` or `monthly` | `monthly` | Accounting period tier: daily or monthly (resets token consumption counter) |
| `token_cap` | Monthly token consumption budget limit | Non-negative integer (0 to 10000000000) | 10000000000 | `0` enforces Hard AI Freeze; `10000000000` enables Unlimited Quota |

### Setting-by-Setting Technical Paragraphs: AI Providers and Token Budgets

- **provider_kind, base_url, api_key:** Supports `gemini`, `openai`, and `ollama`. API keys are write-only and encrypted with `MASTER_KEK`.
- **model_allowlist & num_ctx:** Only allowlisted models can execute. For Ollama, `num_ctx` (`2,048` to `262,144`, default `65,536` via UI `provider-num-ctx-input`, `settings.num_ctx`, or `KANBAN_OLLAMA_NUM_CTX`) must strictly exceed `max_tokens`.
- **timeout_ms & cutoff_timeout_ms:** Hard request timeout (`1,000` to `600,000` ms, default `30,000` ms). Gate timeouts resolve `hook -> project -> agent -> 60000` capped by `provider.settings.timeout_ms`.
- **token_cap & failover order:** Setting `token_cap = 0` enforces an immediate Hard AI Freeze (`BudgetExceeded`); `PUT /api/v1/admin/ai/providers/order` controls failover priority.

---

## Agent Definitions Studio

Open **Administration -> Agents** (`/admin/agents` or `/projects/:proj/settings/agents`) to register AI reviewers, bind allowed MCP tools, test prompts with a 4-section trace, and customize onboarding instructions from `/llms.txt`.

![Autonomous Agent Definitions Studio Cards](images/44-admin-agent-definitions.png)
![Agent Definitions Studio Desktop Light](images/slice2-agent-studio-1440x900-light.png)
![Agent Definitions Studio Desktop Dark](images/slice2-agent-studio-1440x900-dark.png)
![Agent Validation Modal Showing 4-Section Trace](images/slice2-agent-validation-modal-trace.png)
![Agent Onboarding Prompt Builder Card](images/slice2-onboarding-1440x900-light.png)

### Agent Definitions Studio Configuration Table

| Field Name | What It Controls | Allowed Values / Format | Default | Security / Operational Impact |
| :--- | :--- | :--- | :--- | :--- |
| `slug` | Unique URL-safe agent identifier | Lowercase alphanumeric ASCII with hyphens (1 to 64 chars) | Required | Used in ticket `@mentions`, API URLs, and activity logs |
| `display_name` | Human-readable name of the agent | UTF-8 String (1 to 200 characters) | Required | Displayed on ticket assignment cards and inspection drawers |
| `harness_kind` | Runtime execution environment | `in_app_sdk`, `cli_pipe`, `remote_runner` | `in_app_sdk` | Governs execution boundary, isolation model, and process privileges |
| `provider_kind` | AI provider bound to the agent | `gemini`, `openai`, `ollama` | Provider default | Used when `harness_kind = in_app_sdk` to route LLM queries |
| `model_id` | Model slug for agent reasoning | Valid model identifier string | Provider default | Controls reasoning depth and token processing speed |
| `cli_binary_allowlist_id`| Pre-approved binary for CLI pipe harness | `agy`, `codex` | `agy` | Zero-shell execution over stdin/stdout inside hardened Linux jail |
| `cli_args` | Command-line arguments for CLI pipe | Array of string arguments | `["-p"]` | Structured arguments passed directly via `execve` (never shell) |
| `remote_runner_pool_slug`| Target pool for remote worker dispatch | Valid pool slug identifier | `default` | Routes heavy build tasks to distributed mTLS worker nodes |
| `repo_access_mode` | Repository filesystem access permissions | `none`, `ro_vfs_mount`, `bare_git_tools` | `none` | `ro_vfs_mount` mounts Git repo read-only; prevents code tampering |
| `mcp_allowed_tools` | Permitted Model Context Protocol tools | Array of tool names | Basic read set | Restricts capabilities to least-privilege allowlist (`search_tickets`, `read_ticket`, `search_knowledge`, `read_doc`) |
| `system_instructions_md`| Persona prompt and operational charter | Canonical UTF-8 Markdown | `load_reality_checker_guidance()` when empty | Directs reasoning behavior and verification requirements |
| `timeout_ms` | Maximum execution time before cancellation | Integer between 1000 and 600000 ms (10m) | 60000 ms | Hard cutoff ceiling; uncompleted tasks fail closed safely (up to 600s) |
| `project_id` | Project scoping and tenancy binding | Valid UUID or null | Null (Workspace) | Enforces PostgreSQL `FORCE ROW LEVEL SECURITY` tenant isolation |
| `agent_onboarding_prefs`| User preferences for agent onboarding | JSON object | `{}` | Stores execution mode, model strategy, and QA rigor from `/llms.txt` |

### Setting-by-Setting Technical Paragraphs: Agent Definitions and Onboarding

- **harness_kind (`in_app_sdk`, `cli_pipe`, `remote_runner`):** `in_app_sdk` calls your configured LLM providers; `cli_pipe` invokes allowlisted `agy` or `codex` binaries directly via `execve` (never `/bin/sh`) inside a zero-network jail; `remote_runner` dispatches to mTLS runners.
- **repo_access_mode & mcp_allowed_tools:** Controls whether the agent sees ticket prose only (`none`) or a read-only repo (`ro_vfs_mount` / `bare_git_tools`), while locking tool visibility to an explicit allowlist.
- **Test Validation (`:validate`):** Runs a non-destructive dry check returning `=== 1. RENDERED CONTEXT ===`, `=== 2. TOOL TRACE ===`, `=== 3. LATENCY & TOKENS ===`, and `=== 4. SCHEMA & POLICY STATUS ===`.

---

## Remote Runners Studio

Open **Administration -> Remote Runners** (`/admin/agent-runners`) to monitor distributed mTLS build/test runners, mint single-use 15-minute enrollment tokens, and revoke compromised or retired nodes.

![Remote mTLS Runners Studio with Online Fleet Cards](images/45-admin-runner-studio.png)
![Remote Runners Studio Desktop Light](images/slice2-runner-studio-1440x900-light.png)
![Remote Runners Studio Desktop Dark](images/slice2-runner-studio-1440x900-dark.png)
![Remote Runner Mint Enrollment Token Modal](images/slice2-runner-mint-token-modal.png)

### Remote Runners Studio Configuration Table

| Field Name | What It Controls | Allowed Values / Format | Default | Security / Operational Impact |
| :--- | :--- | :--- | :--- | :--- |
| `hostname` | Unique network hostname of the runner node | String (1 to 64 characters) | Required | Displayed in runner health cards and active execution telemetry |
| `pool_slug` | Resource pool grouping for runner fleet | Lowercase ASCII slug | `default` | Allows target assignment of jobs to specialized hardware fleets |
| `enrollment_token` | Single-use cryptographic enrollment token | Base64-encoded HMAC string | Minted on demand | Expires in 60s to 900s (max 15 min); burns upon first enrollment |
| `client_cert_sha256_hex`| SHA-256 fingerprint of client certificate | 64-char hexadecimal string | Computed at enroll | Binds hardware identity to mTLS WebSocket connection over port :8444 |
| `cert_expires_at` | Client certificate expiration timestamp | ISO-8601 Timestamp | 30 days from mint | Enforces periodic hardware credential rotation |
| `status` | Current operational connectivity state | `online`, `offline`, `revoked` | `offline` | Only `online` runners receive dispatched build and verification jobs |
| `last_heartbeat_at` | Timestamp of most recent daemon ping | ISO-8601 Timestamp or null | Null | Heartbeat frame received every 15s; missing 45s marks runner offline (`DEAD_EVICTION_S = 45.0`) |
| `runner_cli_command` | Canonical enrollment CLI invocation | Shell command string | Auto-generated | `echo "$TOKEN" \| uv run kanban-agent-runner enroll --server-url <origin> --token-stdin --pool <pool>` |
| `state_dir_permissions` | POSIX permissions on runner daemon host | Octal mode (`0o700`, `0o600`, `0o644`) | Strict defaults | `0o700` state dir, `0o600` `client.key` & `ca.pem`, `0o644` `client.crt` |
| `mtls_pop_challenge` | Challenge format for Proof-of-Possession | Text challenge string | Auto-generated | Syntax: `kb-runner-pop-v1:{runner_id}:{nonce}:{cert_sha256}` |

### Setting-by-Setting Technical Paragraphs: Remote Runners Fleet

- **enrollment_token & mtls_pop_challenge:** Single-use tokens expire in `60` to `900` seconds and enroll an unprivileged `kanban-agent-runner` daemon over port `:8444` (`/api/v1/agent-runners/ws`) using signed Proof-of-Possession (`kb-runner-pop-v1:{runner_id}:{nonce}:{cert_sha256}`).
- **status, heartbeats, & revocation:** Runners heartbeat every 15 seconds (`DEAD_EVICTION_S = 45.0`). Revoking a runner closes its WebSocket and blocks its certificate immediately (`403 Forbidden`).

---

## MCP Access Studio

Open **Personal MCP Keys & Connected Apps** (`/settings/mcp`) or **Administration -> Bot API Keys** (`/admin/mcp`) to mint project-scoped MCP keys, restrict allowed IP CIDRs, copy setup snippets for Claude Code / Cursor / Codex / Antigravity / Gemini, and configure passwordless CI/CD Workload Identity Federation.

![Personal MCP Keys and Connected Apps Studio](images/13-mcp-access-studio.png)
![MCP Access Studio Mint Key Modal](images/slice3-mcp-access-studio-mint-modal.png)
![Connect OAuth App Modal](images/slice3-connect-oauth-modal.png)
![MCP Config Snippet Modal](images/slice3-mcp-config-snippet-modal.png)

### MCP Access Studio Configuration Table

| Field Name | What It Controls | Allowed Values / Format | Default | Security / Operational Impact |
| :--- | :--- | :--- | :--- | :--- |
| `surface_type` | Target isolated streamable endpoint | `/mcp/agent`, `/mcp/docs`, `/mcp/admin` | `/mcp/agent` | Determines tool catalog and token budget ceiling (<= 1,850 tokens for agent) |
| `label` | Human-readable label identifying the key or client tool | String (1 to 120 characters) | None (Optional) | Surfaced in audit logs and active session inspector |
| `owner_kind` | Identity persona bound to minted key | `personal_user`, `service_bot` | `personal_user` | Service bot keys enforce strict service account RLS boundaries |
| `scope_tier` | Tenancy authorization scope boundary | `personal`, `project`, `workspace`, `global` | `workspace` | Restricts object graph access to specified tenant boundary |
| `expires_in_days` | Key validity lifespan in days | `30`, `60`, `90`, `365`, `0` (Unlimited) | `60` (Studio mint) / `30` (Personal OAuth) | Expired keys reject calls with `401 UNAUTHORIZED`; Unlimited requires explicit risk confirmation |
| `capability_mask` | Operational capability bitmask ceiling | Integer bitmask (0 to 255) | `31` (UI default) / `7` (API default) | Monotonic `CredentialBoundary` ceiling; mask 0 rejects all tools with `INSUFFICIENT_CAPABILITY` |
| `allowed_tools` | Explicit whitelist of accessible tools | List of tool name strings | None (All tools in surface) | Restricts tool visibility and invocation to specified set |
| `disabled_tools` | Explicit blacklist of prohibited tools | List of tool name strings | `[]` (Empty) | Blocks invocation of specified tools even if permitted by surface |
| `allowed_cidrs` | Subnet IP allowlist for incoming MCP invocations | Comma or whitespace separated IPv4/IPv6 CIDRs | None (Allow all) | Rejects calls originating outside specified subnets with `403 FORBIDDEN_CIDR` |

### Setting-by-Setting Technical Paragraphs

- **`surface_type`:** Selects `/mcp/agent` (10 coding/QA tools), `/mcp/docs` (3 knowledge tools), or `/mcp/admin` (12 AAL2 admin tools).
- **`scope_tier` & `capability_mask`:** Pins the key to `personal`, `project`, `workspace`, or `global` scope and caps capabilities (`0` deny-all, `1` read-only, `31` standard member UI default, `7` API default, `255` all).
- **`allowed_cidrs`:** Rejects calls outside listed IPv4/IPv6 CIDR blocks with HTTP 403 `FORBIDDEN_CIDR`.

![Workload OIDC Federation Studio](images/slice3-workload-oidc-studio.png)

### Workload Identity Federation Settings

Configure passwordless RFC 8693 OIDC token exchange at `/settings/mcp` and `/admin/mcp` so GitHub Actions, GitLab CI, and Kubernetes pods exchange short-lived signed JWTs (`POST /oauth/token`) for ephemeral `kb_eat_*` MCP tokens without storing long-lived API keys.

| Field Name | What It Controls | Allowed Values / Format | Default | Security / Operational Impact |
| :--- | :--- | :--- | :--- | :--- |
| `name` | Descriptive policy identifier | String (1 to 120 characters) | Required at creation | Displayed in workload policy table and audit ledger |
| `description` | Human-readable explanation of policy purpose | String (up to 500 characters) or None | None | Documents workload integration context and team ownership |
| `issuer` | OpenID Connect token issuer URL (`Issuer URL`) | Strict HTTPS URL (1 to 500 characters) | Required at creation | Validates incoming JWT `iss` claim; plaintext HTTP rejected |
| `client_id` | Expected audience claim (`Client ID / Audience`) | String (1 to 255 characters) | Required at creation | Matches incoming JWT `aud` claim to prevent token cross-use |
| `subject_pattern` | Subject matching pattern (`Subject Pattern`) | Glob or Regex (1 to 500 characters) | Required at creation | Matches incoming JWT `sub` claim (e.g. `repo:org/repo:*`) |
| `required_claims_json` | Exact claim match constraints | JSON Object | `{}` | Enforces additional claims (e.g. `{"environment": "production"}`) |
| `surface` | Target streamable MCP surface (`Surface`) | `agent` or `docs` | `agent` | Determines which MCP endpoint the federated token can invoke |
| `scopes` | Allowed OAuth privilege scopes | List of `SURFACE_SCOPES` strings | `[]` (Empty) | Bounds the granted scopes (e.g. `["agent:read", "agent:write"]`) |
| `allowed_project_ids` | Permitted project UUID boundaries | List of UUIDs or None | None (All accessible) | Limits workload token authority strictly to designated project IDs |
| `allowed_cidrs` | Subnet IP allowlist for token exchange (`Allowed CIDRs`) | Comma or whitespace separated IPv4/IPv6 CIDRs | None (Allow all) | Restricts token exchange to specific runner network IP blocks |
| `capability_mask` | Capability bitmask ceiling | Integer between 0 and 255 | 255 | Monotonic capability ceiling enforced by RLS |
| `max_ttl_seconds` | Lifespan of issued ephemeral token (`Max TTL`) | Integer between 60 and 86400 seconds | 3600 (1 hour) | Limits exposure window of federated workload credentials |
| `is_enabled` | Policy active toggle | Boolean (`true` / `false`) | `true` | Disabled policies immediately reject token exchange |

---

## OAuth 2.1 Governance Studio

Open **Administration -> OAuth 2.1 Clients** (`/admin/oauth`) to inspect, suspend, revoke, or bulk-purge OAuth 2.1 + PKCE (`S256`) client registrations and monitor RFC 8628 `/activate` terminal logins.

![OAuth 2.1 and PKCE Client Governance Table](images/42-admin-oauth-governance.png)
![OAuth Client Governance Bulk Purge Action](images/slice3-oauth-governance-bulk-purge.png)
![OAuth Client Governance Paginated 500 Clients View](images/slice3-oauth-governance-paginated-500.png)
![RFC 8628 Device Authorization Page at /activate](images/slice3-device-activate-page.png)

### OAuth 2.1 Governance Studio Configuration Table

| Field Name | What It Controls | Allowed Values / Format | Default | Security / Operational Impact |
| :--- | :--- | :--- | :--- | :--- |
| `client_name` | Name of the integrating client application | String (1 to 128 characters) | Required | Displayed on user authorization consent screens |
| `client_id` | Unique OAuth client identifier | String prefixed with `client_` | Auto-generated | Public application key used during authorization code flow |
| `client_type` | Client confidentiality tier | `public`, `confidential` | `public` | Confidential clients require client secret authentication |
| `auth_method` | Client authentication method | `none`, `client_secret_post`, `client_secret_basic`, `private_key_jwt` | `none` for public | Governs how client verifies identity at token endpoint |
| `redirect_uris` | Allowed callback URLs for authorization codes | List of strict HTTPS URLs (localhost allowed for dev) | Required | Exact string matching enforced; wildcards strictly forbidden |
| `pkce_enforce` | Proof Key for Code Exchange requirement | Mandatory `S256` challenge | `true` (`S256`) | Rejects plaintext code challenges; mitigates authorization code interception |
| `allowed_scopes` | List of privilege scopes client can request | `agent:read`, `agent:write`, `docs:read`, `docs:write`, `admin:read`, `admin:write`, `admin:destructive` | `agent:read` | Token capability bitmask cannot exceed granted scopes |
| `access_token_ttl` | Lifetime of minted access tokens | Integer seconds (60 to 86400) | 3600 (1 hour, 900 for JWT) | Ephemeral lifetime limiting blast radius of token leakage |
| `refresh_token_ttl` | Lifetime of rotating refresh tokens | Integer seconds (86400 to 2592000) | 2592000 (30 days) | Refresh tokens rotate upon use; reused tokens revoke family |
| `max_state_len` | Maximum length of OAuth state parameter | 4096 characters | 4096 | Supports large serialized state payloads required by Google Gemini |
| `status_filter` | Filter tabs for client lifecycle view | `all`, `active`, `suspended`, `revoked` | `all` | Isolates active integrations from suspended or revoked clients |
| `device_code_charset` | RFC 8628 user code alphabet | Base20 consonants (`BCDFGHJKLMNPQRSTVWXZ`) | `BCDFGHJKLMNPQRSTVWXZ` | Excludes vowels and digits to prevent visual ambiguity |
| `device_code_ttl` | RFC 8628 user code expiration window | Integer seconds (60 to 900 seconds) | 900 (15 minutes) | Expires pending device codes after 15 minutes |
| `device_rate_limit_lockout` | Lockout threshold for invalid codes | 5 invalid attempts per 5-minute window | 5 attempts / 300s | Triggers 5-minute freeze (`RATE_LIMIT_EXCEEDED` HTTP 429) |
| `device_polling_interval` | RFC 8628 CLI token poll cadence | Integer seconds (1 to 60 seconds) | 5 seconds | Governs `/oauth/token` poll rate (`slow_down` returned if faster) |

### RFC 8628 `/activate` Device Flow and Bulk Purge

- **Terminal Device Flow (`/activate`):** Headless CLIs request an 8-character Base20 code (`XXXX-XXXX`, expires in 15 minutes, 5-attempt rate limit) via `POST /oauth/device/authorize`. Users approve the requested surface and projects at `/activate`, and the CLI polls `/oauth/token` every 5 seconds.
- **Bulk Purge Unused Clients:** **Purge Unused / Revoked Clients** (`POST /api/v1/admin/oauth-clients/bulk-delete`) removes stale dynamic client registrations with zero active grants or refresh tokens in one atomic database transaction.

---

## Standalone & Promotion Studio

Open **Administration -> System & Backups** (`/admin/standalone`) to check storage mounts, download or schedule `.kbbak` encrypted backups, run 2-stage verified restores, and export a 5-network `docker-compose.yml`. See [Self-Hosting with Docker, HTTPS Reverse Proxy, and Encrypted Backups](Self-Hosting-Docker-and-Backups) for step-by-step commands.

![Standalone Status Studio Desktop Light](images/slice4-standalone-1440x900-light.png)
![Standalone Backups and Snapshot History](images/slice4-standalone-backups-snapshot-history.png)

### Standalone & Promotion Studio Configuration Table

| Field Name | What It Controls | Allowed Values / Format | Default | Security / Operational Impact |
| :--- | :--- | :--- | :--- | :--- |
| `deployment_mode` | Current platform runtime environment | `standalone_embedded_pg`, `production_multi_container` | Detected at boot | Gates availability of `nsjail` container sandboxes and Valkey hubs |
| `passphrase` | Secret passphrase used to derive AES-256 backup key | String (Minimum 16 characters) | User-supplied | Encrypts archive into streaming `KBKP` or snapshot `KBBAK1` format |
| `auto_backup_enabled` | Recurring automated background snapshot toggle | Boolean (`true` / `false`) | `false` | Instructs `.kb_ops.sock` daemon to create automated snapshots |
| `backup_interval_hours`| Frequency of automated snapshot execution | Integer between 1 and 168 hours | `24` | Governs Recovery Point Objective (RPO) and background IO scheduling |
| `snapshot_retention_count` | Number of historical snapshot archives retained on disk | Integer between 1 and 90 | `7` | Purges older snapshots automatically while keeping latest N snapshots |
| `confirm_overwrite` | Confirmation phrase required for destructive restore | Exact string `"RESTORE"` | None | Prevents accidental database erasure during snapshot restoration |
| `backup_storage_path` | Local filesystem path where backups are stored | Directory path (`/var/lib/kanban/data/backups`) | `/var/lib/kanban/data/backups` | Isolated storage managed by `/run/postgresql/.kb_ops.sock` daemon |
| `compose_networks` | Network isolation topology for exported compose bundle | 5 networks (`edge_net`, `app_net`, `data_net`, `sandbox_net`, `egress_llm_net`) | 5 networks | Eliminates single-network lateral movement across services |

---

## Migration Import Studio

Open **Administration -> Migration** (`/admin/imports`) to import projects, tickets, comments, cycles, and attachments from Plane, Jira, GitHub Issues, or Linear with zero-risk dry-run previews and automatic legacy key redirects (`JIRA-101`, `ENG-42`).

![Migration Import Studio Plane Tab](images/49-admin-plane-import-studio.png)
![Migration Import Studio Multi-Source Tabs](images/slice4-imports-multi-source-tabs.png)
![Migration Import Studio Desktop Light](images/slice4-imports-1440x900-light.png)

### Migration Import Studio Configuration Table

| Field Name | What It Controls | Allowed Values / Format | Default | Security / Operational Impact |
| :--- | :--- | :--- | :--- | :--- |
| `workspace_slug` | Destination workspace tenant identifier | Lowercase alphanumeric ASCII with hyphens | Active workspace | Attaches imported entities to specified tenant under PostgreSQL RLS |
| `project_key` | Destination project prefix key (e.g. `KAN`, `JIRA`) | Uppercase ASCII alphanumeric (2 to 10 chars) | Bundle default | Re-keys issues sequentially while preserving historical keys as aliases |
| `dry_run` | Non-destructive simulation toggle | Boolean (`true` / `false`) | `false` | Calculates entity diffs inside a database savepoint without persisting |
| `user_map` | Mapping dictionary from source users to canonical users | JSON dictionary of strings | `{}` | Binds historical authors, assignees, and commenters to active principals |
| `export_workspace_slug` | Target workspace for generating portable bundles | Existing workspace slug | Current | Exports canonical `.tar.gz` archive containing entities, docs, and links |
| `export_scrub` | Redacts sensitive secrets and tokens during export | Boolean (`true` / `false`) | `false` | Scrubs passwords, bearer tokens, and credentials from markdown before export |

### Setting-by-Setting Technical Paragraphs

- **`per_source_endpoints`:** Platform parsers at `/api/v1/admin/imports/{plane,jira,github,linear}` normalize rich text to sanitized UTF-8 CommonMark and record `issue_key_aliases` so legacy ticket URLs redirect cleanly (`HTTP 308` for browsers, `X-Kanban-Canonical-Key` header for APIs).
- **`dry_run` & `export_scrub`:** Dry runs execute inside a PostgreSQL `SAVEPOINT` and roll back cleanly; portable exports (`POST /api/v1/admin/exports/portable`) support secret redaction via `scrub=true`.

---

## Admin Diagnostics & Realtime Probes Studio

Open **Administration -> Diagnostics** (`/admin/diagnostics`) for live subsystem health checks, PostgreSQL `LISTEN/NOTIFY` and WebSocket `/ws` latency probes, and container posture inspection. See [System Health Checks, Troubleshooting, and Database Integrity](System-Health-and-Troubleshooting) for full remediation steps.

![Admin Diagnostics Studio Desktop Light](images/slice4-diagnostics-1440x900-light.png)
![Admin Diagnostics Realtime Probe Active](images/slice4-diagnostics-realtime-probe-active.png)

### Admin Diagnostics Studio Configuration Table

| Field Name | What It Controls | Allowed Values / Format | Default | Security / Operational Impact |
| :--- | :--- | :--- | :--- | :--- |
| `postgresql_rls` | PostgreSQL connectivity, pool saturation, migrations, RLS | Single-head Alembic migrations, `FORCE RLS` | Continuous | Core persistence and tenant isolation; latency threshold < 15ms |
| `realtime_hub_outbox` | Transactional outbox relay and dispatch loop | Backlog depth, lag seconds, listener status | Continuous | Event delivery to WebSocket subscribers; lag threshold < 5s |
| `job_worker_pool` | Background asynchronous task execution engine | Active tasks, worker concurrency, DLQ depth | Continuous | Processes asynchronous jobs; dead-letter queue must equal 0 |
| `wasm_script_sandbox` | Wasmtime AST compiler and script sandbox execution | Compiler state, memory limits, fuel budget | Continuous | Sandboxed custom fields; fuel caps prevent infinite execution loops |
| `agent_runtime_providers`| Health and latency of active AI model providers | `openai`, `gemini`, `ollama` provider status | Continuous | Informs sparkle completions and AI gates; reports monthly budget |
| `remote_runner_fleet` | Connected mTLS build runner nodes over port :8444 | Online runner count, heartbeat timestamp | Continuous | Distributed workload execution; heartbeats must arrive within 45s |
| `rate_limiter` | Sliding-window rate limiter health | Backend (`memory` / `valkey`), throttle health | Continuous | Protects API endpoints from volumetric denial-of-service |
| `realtime_pubsub_probe` | Active PostgreSQL `LISTEN/NOTIFY` latency measurement | Latency milliseconds (target < 1.0ms) | On Demand | Validates database pub/sub bus responsiveness |
| `websocket_ws_probe` | Real WebSocket ping/pong frame roundtrip measurement | Latency milliseconds (target < 50ms) | On Demand | Validates client-to-server WebSocket bidirectional messaging |

---

## Universal Object Graph Link Auditor Studio

Open **Administration -> Diagnostics -> Link Inspector & Purger** (`/admin/link-auditor`) to scan for broken or cross-workspace links across all 7 invalidity classes and purge confirmed anomalies with an immutable audit reason.

![Link Auditor Studio Desktop Light](images/slice4-link-auditor-1440x900-light.png)
![Link Auditor Integrity Scan Active](images/slice4-link-auditor-integrity-scan-active.png)

### Link Auditor Studio Configuration Table

| Field Name | What It Controls | Allowed Values / Format | Default | Security / Operational Impact |
| :--- | :--- | :--- | :--- | :--- |
| `audit_ids` | Flagged link audit record UUIDs selected for purge | List of 1 to 200 UUIDs | Mandatory in purge | Scope of destructive link deletion in single atomic transaction |
| `reason` | Mandatory administrative justification for link purge | String (10 to 500 characters) | Mandatory in purge | Recorded in immutable activity ledger; rejects < 10 chars with 422 |
| `status_filter` | Filter tabs for inspecting audit record lifecycle | `unpurged`, `purged`, `resolved`, `all` | `unpurged` | Isolates active anomalies from resolved historical records |
| `reason_filter` | Filters links by formal invalidity category | All 7 `InvalidLinkReason` codes | `ALL` | Isolates specific defect patterns for forensic inspection |
