# [Informational] Studio Configuration Reference

Authoritative technical reference specification for all configuration attributes, execution tiers, and administrative controls across all 14 👍kanban Studios.

---

## 1. Workspace Studio
The Workspace Studio (`/workspaces/:ws/settings` or `/admin/workspaces`) manages top-level tenancy, membership defaults, data lifecycle policies, and security guardrails.


### Workspace Studio Configuration Table

| Field Name | What It Controls | Allowed Values / Format | Default | Security / Operational Impact |
| :--- | :--- | :--- | :--- | :--- |
| `name` | Human-readable name of the workspace displayed in header and navigation | UTF-8 String (1 to 128 characters) | Required at provisioning | Public within workspace; visible to all members and invited guests |
| `slug` | URL-safe workspace identifier used in API routes and web paths | Lowercase alphanumeric ASCII with hyphens (2 to 64 chars) | Derived from name | Immutable after creation; binds database RLS tenancy context |
| `default_role` | Default permission tier assigned to newly provisioned local users | `WORKSPACE_MEMBER`, `WORKSPACE_VIEWER`, `WORKSPACE_GUEST` | `WORKSPACE_MEMBER` | Restricts baseline capabilities before explicit project assignments |
| `trash_retention_days` | Number of days soft-deleted items remain in Trash Studio before automated purge | Integer between 7 and 365 | 30 | Governs compliance data retention; automated purge requires daemon runner |
| `auto_archive_threshold_days` | Inactivity duration after which closed tickets are automatically archived | Integer between 0 and 730 (0 disables auto-archive) | 90 | Keeps active board queries lightweight; archived tickets remain search-indexable |
| `max_projects_limit` | Maximum number of active projects allowed within this workspace | Positive integer (1 to 1000) | 50 | Resource cap preventing tenant sprawl and memory exhaustion |
| `air_gap_enforced` | Strict zero-egress flag blocking all external cloud AI and runner connections | Boolean (`true` / `false`) | `false` | When enabled, only local Ollama models and internal runners execute |
| `allowed_email_domains` | Comma-separated domain allowlist for user registration and invite cards | List of valid domain strings (e.g. `corp.example.com`) | Empty (Allow all verified) | Rejects non-corporate email addresses at registration gate |

---

## 2. Project Studio
The Project Studio (`/projects/:proj/settings`) configures project-level attributes, work item defaults, view presets, and planning dimensions.


### Project Studio Configuration Table

| Field Name | What It Controls | Allowed Values / Format | Default | Security / Operational Impact |
| :--- | :--- | :--- | :--- | :--- |
| `name` | Display name of the project | UTF-8 String (1 to 128 characters) | Required at creation | Scoped to workspace; surfaced in command palette and breadcrumbs |
| `key` | Prefix key for issue identifiers (e.g. `KAN-142`) | Uppercase ASCII alphanumeric (2 to 10 characters) | Required at creation | Immutable; generates human-readable issue keys across all surfaces |
| `description` | Markdown overview and charter for the project | Canonical UTF-8 Markdown (up to 10,000 characters) | Empty | Sanitized server-side; safe Mermaid and media proxying enabled |
| `default_workflow_id` | Identifier of active workflow managing state transitions | Valid UUID of existing project workflow | Default Kanban Workflow | Determines active transition gates, validators, and AI agent checks |
| `auto_archive_days` | Project-specific threshold for archiving closed work items | Integer (0 to 365, 0 = inherit workspace) | 0 | Overrides workspace retention for high-velocity software teams |
| `enable_cycles` | Toggles Agile/Scrum cycle and sprint planning features | Boolean (`true` / `false`) | `true` | Enables cycle velocity tracking, start/end dates, and rollover |
| `enable_modules` | Toggles functional module breakdown and progress roll-ups | Boolean (`true` / `false`) | `true` | Allows hierarchical grouping of work items under functional deliverables |
| `wip_limits_enforcement` | Behavior when Kanban column WIP limits are exceeded | `warn`, `strict_block`, `disabled` | `warn` | `strict_block` rejects card drop operations exceeding column capacity |
| `default_assignee_mode` | Initial assignment policy for newly authored work items | `unassigned`, `project_lead`, `creator` | `unassigned` | Prevents orphaned tickets and automates triage assignment |

---

## 3. Workflow Transition Studio
The Workflow Transition Studio (`/projects/:proj/settings/workflows`) defines state groups, transition helper hooks, synchronous validators, and asynchronous AI agent gates.


### Workflow Transition Studio Configuration Table

| Field Name | What It Controls | Allowed Values / Format | Default | Security / Operational Impact |
| :--- | :--- | :--- | :--- | :--- |
| `state_name` | Human-readable label for the workflow state | String (1 to 64 characters) | Required (e.g. `In Review`) | Appears on board columns, peek drawers, and transition selectors |
| `state_group` | Standardized category mapping for cycle metrics | `backlog`, `unstarted`, `started`, `completed`, `cancelled` | `started` | Used in velocity burn-down and sub-issue progress roll-ups |
| `helper_type` | Engine used to evaluate transition eligibility | `wasm_validator`, `wasm_mutator`, `agent_gate` | `wasm_validator` | Governs execution latency and synchronous vs asynchronous processing |
| `hook_path` | Target module, wasm bytecode, or agent identifier | File path, slug, or registered agent UUID | Required | Executes within sandboxed environment with strict resource caps |
| `failure_policy` | Action taken if transition helper rejects or times out | `BLOCK_TRANSITION`, `WARN_AND_ALLOW`, `PROVISIONAL_HOLD` | `BLOCK_TRANSITION` | Fail-closed invariant preventing invalid transitions into protected states |
| `execution_timeout_ms` | Maximum allowed wall-clock execution time | 50ms to 30000ms (Sync Wasm: <=250ms) | 100ms | Prevents hanging transitions and thread pool starvation |
| `sandbox_tier` | Isolation level enforced during helper execution | `wasm` (in-process wasmtime) or `nsjail` (container) | `wasm` | Sandboxed with zero network or filesystem syscall access |

---

## 4. Custom Fields Studio
The Custom Fields Studio (`/projects/:proj/settings/custom-fields`) defines dynamic metadata, computed story points, and sandboxed formulas.


### Custom Fields Studio Configuration Table

| Field Name | What It Controls | Allowed Values / Format | Default | Security / Operational Impact |
| :--- | :--- | :--- | :--- | :--- |
| `name` | Human-readable label displayed on ticket rails and tables | String (1 to 64 characters) | Required | Displayed alongside execution status badge (`🧪`) |
| `slug` | Unique field identifier used in formulas and JSON payloads | Lowercase alphanumeric ASCII with hyphens | Derived from name | Used in formula expressions and API JSON properties |
| `flavor` | Execution tier and computation engine | `scalar`, `formula`, `wasm`, `nsjail` | `formula` | Determines performance budget and standalone mode availability |
| `sandbox_tier` | Multi-tier sandbox engine used for execution | `scalar`, `wasmtime` (Tier A), `nsjail` (Tier B) | `wasmtime` | `nsjail` requires multi-container compose; fail-closed in standalone |
| `credential_mode` | Token identity provided during script execution | `INVOKING_USER`, `SERVICE_ACCOUNT` | `INVOKING_USER` | `SERVICE_ACCOUNT` requires dual-control cryptographic approval |
| `target_scope` | Maximum tenant visibility boundary of the field | `PROJECT`, `WORKSPACE`, `SERVER` | `PROJECT` | Escalation beyond `PROJECT` requires AAL2 administrative step-up |
| `output_format` | Canonical schema used to format and render output | `text`, `number`, `badge`, `severity_pill`, `url`, `markdown_snippet`, `json_table` | `text` | Enforces strict Pydantic validation before persisting to JSONB |
| `format_metadata` | Configuration options tailored to chosen output format | JSON object matching schema specification | `{}` | Governs decimal precision, color tokens, allowlists, or table headers |
| `script_source` | Raw source code for formula or script evaluation | Python AST expression, Rust Wasm, or container script | Required | Signed with SHA-256 digest upon commit; immutable against database tampering |
| `egress_allowlist` | Allowed destination hostnames for nsjail tier | Comma-separated domain list (e.g. `api.github.com`) | Empty (Zero egress) | Network disabled by default via Linux kernel `CLONE_NEWNET` |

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

![MCP Access Studio and Key Minting Modal](images/slice3-mcp-access-studio-mint-modal.png)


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

![Connect OAuth App Modal](images/slice3-connect-oauth-modal.png)

### Setting-by-Setting Technical Paragraphs

- **`surface_type`:** Selects the target streamable MCP endpoint. `/mcp/agent` exposes 10 execution and QA tools with a strict token ceiling of <= 1,850 tokens. `/mcp/docs` exposes 3 knowledge and documentation tools capped at <= 1,350 tokens. `/mcp/admin` exposes 12 governance and lifecycle tools capped at <= 2,800 tokens, requiring AAL2 administrative credentials.
- **`label`:** Human-readable label assigned to the key during creation (1 to 120 characters). Surfaced in audit log feeds, active session inspectors, and the visual key management table to identify the calling entity or developer machine.
- **`owner_kind`:** Selects between `personal_user` (executing on behalf of an authenticated human user) and `service_bot` (executing as an autonomous background bot). Service bot keys execute under dedicated service accounts with explicit RLS principal contexts.
- **`scope_tier`:** Binds the minted token to a specific tenant boundary: `personal` (bound to current user), `project` (scoped to a single project key like `KAN`), `workspace` (scoped to all projects in workspace), or `global` (cross-workspace server scope). Project-scoped keys cannot query or mutate tickets in adjacent projects.
- **`expires_in_days`:** Key expiration duration in days. The UI offers presets for 30 days, 60 days (default in Studio mint modal), 90 days, 365 days (1 year), and `0` (Unlimited). Selecting `Unlimited` triggers an explicit security risk warning checkbox (`confirm_unlimited`) that must be acknowledged before the key can be minted. Expired keys are rejected with `401 UNAUTHORIZED`.
- **`capability_mask`:** Monotonic 8-bit integer capability bitmask ceiling (0 to 255). A value of `0` (`NONE`) creates a deny-all key where all tool calls are rejected with `isError: true` (`INSUFFICIENT_CAPABILITY`). A value of `1` (`VIEW`) restricts operations to read-only, `31` (`VIEW | COMMENT | EDIT | TRANSITION | LINK`) grants standard member permissions (UI default), and `255` (`ALL`) enables complete operational privileges. The backend API default is `7` (`VIEW | COMMENT | EDIT`). Enforced via PostgreSQL `SET LOCAL app.credential_boundary`.
- **`allowed_tools`:** Optional explicit tool allowlist. When specified, only tools in this list may be listed or invoked by the client. Any invocation of unlisted tools is rejected with `TOOL_NOT_PERMITTED`.
- **`disabled_tools`:** Explicit tool denylist (default empty). Specific tools can be disabled on a per-key basis (e.g. disabling `transition_ticket` for read/comment bots) even if permitted by surface and capability mask.
- **`allowed_cidrs`:** Optional network boundary allowlist containing comma- or whitespace-separated IPv4 or IPv6 subnets (e.g. `127.0.0.1/32`, `192.168.1.0/24`). Requests originating outside allowed CIDR blocks are rejected immediately with HTTP 403 `FORBIDDEN_CIDR`.

![MCP Config Snippet and Client Onboarding Modal](images/slice3-mcp-config-snippet-modal.png)

### Connect OAuth App and Client Snippets Modals

- **Connect OAuth App Modal:** Provides one-click visual integration guides and connection snippets for external AI tools:
  - **Gemini App:** Generates direct OAuth Resource URLs for Google Gemini Connected Apps (`gemini.google.com -> Settings -> Connected Apps -> Add Custom MCP Server`).
  - **Claude Code & Desktop:** Emits standard `claude_desktop_config.json` stanzas and `claude mcp add` CLI commands.
  - **VS Code & Cursor:** Emits `mcpServers` configuration blocks with automatic SSE endpoint binding.
  - **Antigravity CLI:** Emits `agy mcp add kanban <url> --auth oauth` commands.
  - **OpenAI Codex:** Emits `codex mcp add kanban <url> --auth oauth` commands.
- **MCP Config Snippet Modal:** Generates copy-paste configuration snippets for newly minted static API keys across Claude Code, Cursor, Gemini CLI, Antigravity, and OpenAI Codex. Includes a write-only custody warning reminding operators that secrets will never be displayed again.

![Workload OIDC Federation Studio](images/slice3-workload-oidc-studio.png)

### Workload Identity Federation Studio (`/settings/mcp` and `/admin/mcp`)

The Workload Identity Federation Studio allows administrators to author and manage RFC 8693 token exchange policies for headless CI/CD runners:

| Field Name | What It Controls | Allowed Values / Format | Default | Security / Operational Impact |
| :--- | :--- | :--- | :--- | :--- |
| `name` | Descriptive policy identifier | String (1 to 120 characters) | Required | Displayed in workload policy table and audit ledger |
| `description` | Human-readable explanation of policy purpose | String (up to 500 characters) or None | None | Documents workload integration context and team ownership |
| `issuer` | OpenID Connect token issuer URL | Strict HTTPS URL (1 to 500 characters) | Required | Validates incoming JWT `iss` claim; plaintext HTTP rejected |
| `client_id` | Expected audience claim | String (1 to 255 characters) | Required | Matches incoming JWT `aud` claim |
| `subject_pattern` | Subject matching pattern | Glob or Regex (1 to 500 characters) | Required | Matches incoming JWT `sub` claim (e.g. `repo:org/repo:*`) |
| `required_claims_json` | Exact claim match constraints | JSON Object | `{}` | Enforces additional claims (e.g. `{"environment": "production"}`) |
| `surface` | Target MCP surface | `agent` or `docs` | `agent` | Determines which MCP endpoint the federated token can invoke |
| `scopes` | Allowed OAuth privilege scopes | List of `SURFACE_SCOPES` strings | `[]` (Empty) | Bounds the granted scopes (e.g. `["agent:read", "agent:write"]`) |
| `allowed_project_ids` | Permitted project UUID boundaries | List of UUIDs or None | None (All accessible) | Limits workload token authority strictly to designated project IDs |
| `allowed_cidrs` | Subnet IP allowlist for token exchange | Comma or whitespace separated IPv4/IPv6 CIDRs | None (Allow all) | Restricts token exchange to specific runner network IP blocks |
| `capability_mask` | Capability bitmask ceiling | Integer between 0 and 255 | 255 | Monotonic capability ceiling enforced by RLS |
| `max_ttl_seconds` | Lifespan of issued ephemeral token | Integer between 60 and 86400 seconds | 3600 (1 hour) | Limits exposure window of federated workload credentials |
| `is_enabled` | Policy active toggle | Boolean (`true` / `false`) | `true` | Disabled policies immediately reject token exchange |

- **Setting-by-Setting Workload Technical Details:**
  - **`name`:** Descriptive name assigned to the workload identity policy (1 to 120 characters). Displayed in governance tables and audit records.
  - **`description`:** Optional documentation field (up to 500 characters) explaining the pipeline context, team owner, or workflow triggering the token exchange.
  - **`issuer`:** The trusted OpenID Connect issuer URL. Must use a strict HTTPS scheme (e.g. `https://token.actions.githubusercontent.com`). Plaintext HTTP URLs are rejected.
  - **`client_id`:** Expected audience identifier (`aud`) matching the workload runner configuration (1 to 255 characters).
  - **`subject_pattern`:** Glob pattern or regex matched against the incoming OIDC JWT `sub` claim (1 to 500 characters). Evaluated using POSIX pattern matching.
  - **`required_claims_json`:** Arbitrary JSON dictionary of required key-value claims that must match exactly in the incoming token (e.g. branch, environment, or repository slug).
  - **`surface`:** The target MCP surface granted to the federated token (`agent` or `docs`).
  - **`scopes`:** List of allowed scopes granted upon successful exchange, restricted strictly to valid surface scopes (such as `agent:read`, `agent:write`, or `docs:read`).
  - **`allowed_project_ids`:** Optional list of project UUIDs restricting where the exchanged token can query or mutate work items.
  - **`allowed_cidrs`:** Optional network boundary allowlist restricting token exchange requests to authorized runner subnet IP addresses.
  - **`capability_mask`:** Monotonic capability bitmask ceiling (0 to 255, default 255). Further constrains the operations permitted by the resulting token.
  - **`max_ttl_seconds`:** Maximum validity period for issued short-lived access tokens (60 to 86,400 seconds, default 3,600 seconds / 1 hour).
  - **`is_enabled`:** Administrative master switch for the policy. When set to `false`, token exchange requests matching this policy are rejected immediately.
- **Built-in Presets:** The Studio provides one-click presets for common automated environments:
  - **GitHub Actions:** Pre-fills issuer `https://token.actions.githubusercontent.com` and pattern `repo:org/repo:ref:refs/heads/*`.
  - **GitLab CI:** Pre-fills issuer `https://gitlab.com` and pattern `project_path:group/project:ref:*:ref_type:branch`.
  - **Kubernetes:** Pre-fills in-cluster issuer `https://kubernetes.default.svc.cluster.local` and pattern `system:serviceaccount:default:*`.

---

## 7. OAuth 2.1 Governance Studio
The OAuth 2.1 Governance Studio (`/admin/oauth`) registers client applications, enforces PKCE code challenges, configures token lifetimes, and manages client revocation.

![OAuth Client Governance Studio Bulk Purge](images/slice3-oauth-governance-bulk-purge.png)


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

![OAuth Client Governance Studio Paginated 500 Clients](images/slice3-oauth-governance-paginated-500.png)

### Setting-by-Setting Technical Paragraphs

- **`client_name`:** Human-readable title of the client application (1 to 128 characters). Displayed prominently to users on authorization consent screens and within the administrative governance directory.
- **`client_id`:** Unique identifier generated upon client registration, prefixed with `client_` (`client_{secrets.token_urlsafe(16)}`). Serves as the public identifier across OAuth 2.1 authorization and device authorization flows.
- **`client_type`:** Distinguishes between `public` clients (single-page applications, native desktop tools like Cursor or Claude Desktop, and CLI binaries that cannot safeguard secrets) and `confidential` clients (backend server applications capable of storing secrets securely).
- **`auth_method`:** Defines the client authentication mechanism used at `/oauth/token`. Public clients use `none` with mandatory PKCE `S256`. Confidential clients use `client_secret_post` (secret in POST body), `client_secret_basic` (HTTP Basic authentication header), or `private_key_jwt` (RFC 7523 asymmetric client assertion).
- **`redirect_uris`:** Exact list of authorized redirect callback URIs. Every entry must be a valid HTTPS URL, with `http://localhost` and `http://127.0.0.1` permitted exclusively for local development and desktop tools. Wildcards and open redirect patterns are strictly rejected.
- **`pkce_enforce`:** Enforces Proof Key for Code Exchange (RFC 7636). 👍kanban requires `code_challenge_method = S256` for all authorization code flows. Plain code challenges (`code_challenge_method = plain`) are rejected with `400 invalid_request`.
- **`allowed_scopes`:** Space- or comma-delimited list of privilege scopes available to the client, strictly adhering to `SURFACE_SCOPES`: `agent:read`, `agent:write`, `docs:read`, `docs:write`, `admin:read`, `admin:write`, and `admin:destructive`.
- **`access_token_ttl`:** Lifetime in seconds of minted access tokens (configurable from 60 to 86,400 seconds; default 3,600 seconds / 1 hour for client credentials, 900 seconds / 15 minutes for JWT assertions). Minimizes the window of exposure if a bearer token is intercepted.
- **`refresh_token_ttl`:** Lifetime in seconds of refresh tokens (86,400 to 2,592,000 seconds, default 30 days). Refresh tokens rotate upon every exchange; if a previously used refresh token is presented, the entire token family is revoked to prevent replay attacks.
- **`max_state_len`:** Defines the maximum permitted length of the OAuth `state` parameter (4,096 characters). Specifically engineered to accommodate complex serialized routing and nonce payloads generated by Google Gemini and enterprise identity gateways. Requests exceeding 4,096 characters are rejected with HTTP 400.
- **`status_filter`:** Filters displayed clients in the Governance Studio across four lifecycle states: `all` (complete registry), `active` (operational clients), `suspended` (temporarily blocked from token exchange), and `revoked` (permanently disabled).

![Device Activation Page](images/slice3-device-activate-page.png)

### RFC 8628 `/activate` Device Flow and Bulk Purge

- **RFC 8628 `/activate` Device Authorization Flow:** For terminal agents and CLI tools unable to host local redirect servers, 👍kanban implements RFC 8628 device authorization:
  - **Initiation:** The CLI calls `POST /oauth/device/authorize` with `client_id` and target `resource` (e.g. `https://kanban.example.com/mcp/agent`).
  - **User Code Formatting:** The server issues an 8-character `user_code` formatted in hyphenated Base20 (`XXXX-XXXX`) using charset `BCDFGHJKLMNPQRSTVWXZ` (excluding vowels `A,E,I,O,U` to avoid offensive words and numbers `0-9` to eliminate visual ambiguity).
  - **Activation Interface:** The developer visits `/activate`, enters the code, reviews the requested resource and scopes, selects permitted projects, satisfies AAL2 step-up if administrative scopes are requested, and approves the session.
  - **Token Exchange:** The CLI polls `POST /oauth/token` with `grant_type=urn:ietf:params:oauth:grant-type:device_code` at the configured interval (default 5s) until approval completes, receiving an ephemeral scoped MCP access token.
- **Single-Transaction Bulk DCR Client Purge:** High-volume test suites and dynamic client registration can create hundreds of orphaned client rows. The Governance Studio includes a **Purge Stale Clients** action (`POST /api/v1/admin/oauth-clients/bulk-delete`). The backend identifies all public DCR clients with zero active grants and zero refresh tokens, deleting up to thousands of stale records in a single atomic database transaction while preserving active production integrations intact.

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
