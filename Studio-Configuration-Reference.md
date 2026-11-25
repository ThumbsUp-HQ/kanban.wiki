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
| `deployment_mode` | Current platform runtime environment | `STANDALONE_CONTAINER`, `MULTI_CONTAINER_COMPOSE` | Detected at boot | Gates availability of nsjail container sandboxes and Redis hubs |
| `passphrase` | Secret passphrase used to derive AES-256 backup key | String (Minimum 16 characters) | User-supplied | PBKDF2 (600,000 iterations) encrypts archive into KBKP or KBBAK1 format |
| `auto_backup_enabled` | Recurring automated background snapshot toggle | Boolean (`true` / `false`) | `false` | Instructs .kb_ops.sock daemon to create automated snapshots |
| `backup_interval_hours`| Frequency of automated snapshot execution | `6`, `12`, `24`, `48` | `24` | Governs Recovery Point Objective (RPO) and background IO scheduling |
| `snapshot_retention_count` | Number of historical snapshot archives retained on server disk | Integer between 3 and 30 | `7` | Purges older snapshots automatically while keeping latest N snapshots |
| `confirm_overwrite` | Confirmation phrase required for destructive restore | Exact string `"RESTORE"` | None | Prevents accidental database erasure during snapshot restoration |
| `target_postgres_url` | External database URL used during promotion cutover | Valid PostgreSQL connection string | None | Must support UTF-8, RLS, and required extensions (`ltree`, `pgvector`) |
| `target_redis_url` | External Redis connection string for WebSocket pub/sub | Valid Redis URL (`redis://` or `rediss://`) | None | Decouples distributed realtime events from single-process memory |
| `backup_storage_path` | Local filesystem path where backups are stored | Directory path (`/var/lib/kanban/backups`) | `/var/lib/kanban/backups` | Isolated storage managed by `/var/lib/kanban/.kb_ops.sock` daemon |
| `compose_networks` | Network isolation topology for exported compose bundle | 5 networks (`edge_net`, `app_net`, `data_net`, `sandbox_net`, `egress_llm_net`) | 5 networks | Eliminates single-network lateral movement across services |

![Standalone Backups and Snapshot History](images/slice4-standalone-backups-snapshot-history.png)

### Setting-by-Setting Technical Paragraphs

- **`deployment_mode`:** Detects whether 👍kanban is executing inside a single standalone container (`STANDALONE_CONTAINER`, typically launched via `docker run -p 8080:8080 thumbs-up-kanban:latest` with internal PostgreSQL 16) or within a compartmentalized production cluster (`MULTI_CONTAINER_COMPOSE`). In standalone mode, external Redis is optional and background tasks run in-process, whereas multi-container mode unlocks dedicated worker containers and nsjail container isolation.
- **`passphrase`:** The client-supplied cryptographic passphrase submitted during manual backup creation (`POST /api/v1/admin/standalone/backup`) and database restoration (`POST /api/v1/admin/standalone/restore`). Must be at least 16 characters in length. The server derives an AES-256-GCM symmetric key via PBKDF2-HMAC-SHA256 across 600,000 iterations, never persists the cleartext passphrase, and scrubs derived key buffers from memory using `zeroize`.
- **`auto_backup_enabled` and `backup_interval_hours`:** Toggles automated recurring background snapshots executed by the root-privileged `/var/lib/kanban/.kb_ops.sock` daemon. Available intervals are 6, 12, 24, and 48 hours. When enabled, the daemon captures full PostgreSQL state and object graph assets into `/var/lib/kanban/backups` using the timestamped `KBBAK1` format without interrupting active HTTP or WebSocket connections.
- **`snapshot_retention_count`:** Defines the maximum number of automated snapshot `.kbbak` archives preserved within `/var/lib/kanban/backups` (configurable from 3 to 30, default 7). When a newly generated snapshot exceeds this threshold, the snapshot manager automatically unlinks the oldest archives while verifying that at least the configured retention count remains accessible.
- **`confirm_overwrite`:** The mandatory safety gate required by the destructive database restore endpoint (`POST /api/v1/admin/standalone/restore`). The payload must contain the exact uppercase string `"RESTORE"`. Any request containing mismatched, lowercase, or omitted confirmation tokens is immediately rejected with HTTP 422 before any database sequence is touched or tables are dropped.
- **`compose_networks`:** The 5-network topology exported by `GET /api/v1/admin/standalone/compose-export`. Separates traffic across `edge_net` (Caddy TLS ingress), `app_net` (FastAPI backend), `data_net` (PostgreSQL 16 and Redis), `sandbox_net` (untrusted Wasm and runner execution), and `egress_llm_net` (outbound AI provider traffic). Accompanied by a secret-scrubbed `.env.example` file.

---

## 12. Migration Import Studio
The Migration Import Studio (`/admin/imports`) provides lossless data ingestion from Plane, Jira, GitHub Issues, Linear, and canonical portable workspace bundles.

![Migration Import Studio Multi-Source Tabs](images/slice4-imports-multi-source-tabs.png)


### Migration Import Studio Configuration Table

| Field Name | What It Controls | Allowed Values / Format | Default | Security / Operational Impact |
| :--- | :--- | :--- | :--- | :--- |
| `source` | Source issue tracker schema and parser | `plane`, `jira`, `github`, `linear`, `portable` | `plane` | Directs parsing logic, status taxonomy mapping, and custom field extractors |
| `workspace_slug` | Destination workspace tenant identifier | Lowercase alphanumeric ASCII with hyphens | Bundle default | Attaches imported entities to specified tenant under PostgreSQL RLS |
| `project_key` | Destination project prefix key (e.g. `KAN`) | Uppercase ASCII alphanumeric (2 to 10 chars) | Bundle default | Re-keys issues sequentially while preserving historical keys as aliases |
| `dry_run` | Non-destructive simulation toggle | Boolean (`true` / `false`) | `true` | Calculates entity diffs inside a database savepoint without persisting |
| `user_map` | Mapping dictionary from source users to canonical users | JSON dictionary of strings | `{}` | Binds historical authors, assignees, and commenters to active principals |
| `preserve_states` | Re-creates source workflow states verbatim | Boolean (`true` / `false`) | `true` | When false, maps states to standard Kanban state categories |
| `export_workspace_slug` | Target workspace for generating portable bundles | Existing workspace slug | Current | Exports canonical `.tar.gz` archive containing entities, docs, and links |

![Migration Import Studio - Desktop Light](images/slice4-imports-1440x900-light.png)

### Setting-by-Setting Technical Paragraphs

- **`source`:** Specifies the source tracker parser invoked by `POST /api/v1/admin/imports`. Options are `plane` (Plane JSON bundle), `jira` (Jira Cloud/Server JSON export or REST dump with Atlassian Document Format ADF), `github` (GitHub Issues REST/CLI JSON dump), `linear` (Linear JSON archive), and `portable` (canonical 👍kanban `.tar.gz`). Each parser normalizes rich text into sanitized UTF-8 CommonMark while strictly rejecting Unicode lone surrogates.
- **`workspace_slug` and `project_key`:** Defines the destination tenant context and issue key prefix for the imported dataset. If specified, issues are allocated sequential integer sequence IDs under the destination project key (e.g. `KAN-1`, `KAN-2`). If left empty, the importer provisions or resolves the workspace and project names specified within the input bundle.
- **`dry_run`:** Controls whether database modifications are committed. When set to `true`, the importer runs within a PostgreSQL `SAVEPOINT`, parses all entities, validates foreign keys, checks user mappings, and emits an `ImportDiffReport` before rolling back the savepoint. When set to `false`, the operation executes within an atomic database transaction that commits only upon 100% validation success.
- **`user_map`:** A JSON dictionary mapping source account identifiers, legacy usernames, or email addresses to canonical 👍kanban user accounts (e.g. `{"legacy_dev": "alice@example.com"}`). Unmapped accounts fall back to system defaults, ensuring that ownership, assignments, and historical comments remain traceable.
- **`preserve_states`:** A boolean configuration option determining workflow state translation. When enabled (`true`), the importer creates custom project states mirroring the source system verbatim. When disabled (`false`), source statuses are normalized into canonical 👍kanban state groups (`backlog`, `unstarted`, `started`, `completed`, `cancelled`).
- **`legacy_key_aliases`:** Upstream issue keys (such as `JIRA-101`, `GH-88`, `ENG-42`) are automatically extracted and recorded in the `issue_key_aliases` catalog. When incoming web or API requests query obsolete keys, 👍kanban resolves the alias and responds with an `HTTP 308 Permanent Redirect` pointing to the canonical issue URL.
- **`export_workspace_slug`:** Used by the portable workspace exporter (`POST /api/v1/admin/exports/portable`) to generate a compressed `.tar.gz` bundle. The bundle packages `entities.jsonl`, `docs/`, `links.jsonl`, and `manifest.json` with cryptographic SHA-256 digests for cross-instance migration.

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
- **`wasm_script_sandbox`:** Monitors the in-process Wasmtime runtime executing custom field formulas and transition helpers. Verifies compiler initialization, memory consumption caps (default 64MB per instance), and fuel budget limits preventing CPU exhaustion.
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
| `audit_scan_mode` | Graph traversal mode for detecting invalid links | `full`, `incremental` | `full` | Scans `object_links` table across all 7 defect classes |
| `defect_class_filter` | Filters links by formal invalidity category | All 7 invalidity classes (or `ALL`) | `ALL` | Isolates specific defect patterns for forensic inspection |
| `justification` | Mandatory operator rationale for purging links | String (Minimum 10 characters) | Required | Recorded in immutable activity ledger; rejects < 10 chars with 422 |
| `dry_run` | Two-stage purge blast-radius simulation toggle | Boolean (`true` / `false`) | `true` | Calculates exact link deletion counts without modifying database |
| `confirm_phrase` | Confirmation phrase required for destructive purge | Exact string `"PURGE"` | None | Prevents accidental deletion of object graph relationships |

![Link Auditor Integrity Scan Active](images/slice4-link-auditor-integrity-scan-active.png)

### Setting-by-Setting Technical Paragraphs

- **`audit_scan_mode`:** Determines the scanning depth executed by `POST /api/v1/admin/object-links:audit`. In `full` mode, the auditor traverses the entire `object_links` table, checking foreign key validity against registered entities, workspace boundaries, and directed acyclic graph invariants without table locks.
- **`defect_class_filter`:** Allows administrators to filter detected anomalies across the 7 formal invalidity classes:
  1. `DANGLING_TARGET`: Target object UUID does not exist in the database.
  2. `DANGLING_SOURCE`: Source object UUID does not exist in the database.
  3. `EXPIRED_ENDPOINT`: One or both endpoints reference an object soft-deleted beyond the retention window.
  4. `TENANT_MISMATCH`: Links connect entities across disjoint workspace boundaries without federation.
  5. `TYPE_UNREGISTERED`: `link_type` is not registered in the schema registry.
  6. `CARDINALITY_VIOLATION`: The relation violates 1:1 or 1:N cardinality constraints.
  7. `SELF_REFERENTIAL_CYCLE`: A circular dependency violates DAG hierarchical sort order.
- **`justification`:** The mandatory rationale string required by `POST /api/v1/admin/object-links:purge`. The string must contain at least 10 non-whitespace characters (e.g. `"Decommissioning orphaned test links post-cutover"`). Rationale strings containing fewer than 10 characters are rejected with HTTP 422.
- **`dry_run`:** When `dry_run=true`, the purge endpoint evaluates the candidate link IDs, checks foreign key impacts, and returns a blast-radius report summarizing counts per defect class without deleting records. When `dry_run=false`, the purge executes within an atomic transaction.
- **`confirm_phrase`:** The explicit confirmation token required during Stage 2 destructive purging. The administrator must enter the confirmation phrase `"PURGE"` in the confirmation dialog before the deletion request is dispatched.
- **`immutable_audit_ledger`:** Every completed purge operation writes an immutable `INVALID_OBJECT_LINK_PURGED` event to `activity_records`. The record captures the operator's principal ID, timestamps, purged link IDs, defect classes, and the full justification string.
