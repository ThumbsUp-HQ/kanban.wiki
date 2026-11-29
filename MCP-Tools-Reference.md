# [Informational] Model Context Protocol (MCP) Tools Reference Manual

## Overview

The 👍kanban platform exposes 25 intent-driven Model Context Protocol (MCP) tools across three streamable HTTP surfaces (`2025-06-18` specification). Unlike conventional project management APIs that force agents to coordinate dozens of low-level CRUD endpoints, 👍kanban tools encapsulate multi-step engineering workflows into atomic, type-safe operations.

Responses are serialized using `InlineSafeDumper` compact YAML, stripping null values and empty collections to maximize LLM context efficiency and token economy.

```mermaid
flowchart TD
    subgraph Surfaces["Three Dedicated MCP Surfaces"]
        AgentSurf["/mcp/agent (10 Tools) - Token budget: <= 1,850 tokens - Target: Coding & QA Autonomous Agents"]
        DocsSurf["/mcp/docs (3 Tools) - Token budget: <= 1,300 tokens - Target: Documentation & Knowledge Bots"]
        AdminSurf["/mcp/admin (12 Tools) - Token budget: <= 2,800 tokens - Target: DevOps & Migration Administrators (AAL2)"]
    end

    subgraph LOD["InlineSafeDumper YAML Engine"]
        Summary["lod='summary' - Keys, titles, states only"]
        Standard["lod='standard' - Balanced properties & assignees"]
        Full["lod='full' - Exhaustive body, history & links"]
    end

    Surfaces --> LOD
```

![MCP Access Studio and Scoped Token Minting](images/slice3-mcp-access-studio-mint-modal.png)

![MCP Config Snippet and Client Onboarding](images/slice3-mcp-config-snippet-modal.png)

---

## Surface 1: `/mcp/agent` (Execution and QA Tools)

Dedicated to autonomous coding agents, test runners, and QA bots. Bounded strictly by caller permissions; contains zero administrative or destructive tools. CLI binary mental model: `kanban-cli-agent`.

### 1. `search_tickets`
- **Description:** Hybrid lexical and semantic search across project tickets with multi-attribute filtering.
- **Required Parameters:** None.
- **Optional Parameters:**
  - `query` (string): Text or semantic query.
  - `workspace` (string): Target workspace slug or UUID.
  - `project` (string): Target project key (e.g. `KAN`).
  - `states` (array of strings): Filter by state names (e.g. `['in_progress', 'todo']`).
  - `assignees` (array of strings): Filter by username or agent handle.
  - `cycle` (string): Sprint cycle slug or UUID.
  - `modules` (array of strings): Filter by module slugs.
  - `labels` (array of strings): Filter by label names.
  - `blocked` (boolean): Filter for blocked or non-blocked items.
  - `gate_status` (string): Filter by agent gate state (`pending_agent_gate`, `vetoed`, `approved`).
  - `mode` (string): `lexical`, `semantic`, or `hybrid` (default).
  - `lod` (string): Level of detail: `summary`, `standard` (default), `full`.
  - `limit` (integer): Maximum items to return (1 to 50, default 20).
  - `cursor` (string): Pagination cursor.
- **CLI Example:** `kanban-cli-agent search_tickets --query="progressive error" --project=KAN`

### 2. `read_ticket`
- **Description:** Retrieve complete ticket details, canonical Markdown description, activity feed, and access manifest.
- **Required Parameters:**
  - `identifier` (string): Human ticket key (e.g. `KAN-42`) or UUID.
- **Optional Parameters:**
  - `workspace` (string): Workspace context.
  - `lod` (string): Level of detail: `summary`, `standard` (default), `full`.
  - `comments_limit` (integer): Max recent comments to return (default 10).
- **CLI Example:** `kanban-cli-agent read_ticket --identifier=KAN-19 --lod=standard`

### 3. `create_ticket`
- **Description:** Create ticket or atomic child tree (max 50 nodes, depth <=6; omit project and parent inside children).
- **Required Parameters:**
  - `project` (string): Target project key (e.g. `KAN`). Root only; inherited by children.
  - `summary` (string): Single-line ticket title.
- **Optional Parameters:**
  - `description_markdown` (string): Canonical Markdown description.
  - `state` (string): Initial state key.
  - `priority` (string): `urgent`, `high`, `medium`, `low`, `none`.
  - `assignees` (array of strings): Handles of assignees.
  - `labels` (array of strings): Label names.
  - `cycle` (string): Cycle slug or UUID.
  - `modules` (array of strings): Module slugs.
  - `parent` (string): Parent issue identifier. Root only; omit in children.
  - `start_date` (string): ISO 8601 start date.
  - `due_date` (string): ISO 8601 due date.
  - `children` (array of objects): Sub-issues to create atomically. Each child object requires `summary` and inherits `project` from the root and `parent` from its enclosing node; both `project` and `parent` must be omitted inside `children`. Max 49 items per node, total nodes <= 50, maximum depth <= 6.
- **CLI Example:** `kanban-cli-agent create_ticket --project=KAN --summary="Self-correcting error UX"`

### 4. `update_ticket`
- **Description:** Update ticket properties, state, assignees, or Markdown body. State changes must use `transition_ticket`.
- **Required Parameters:**
  - `identifier` (string): Ticket key or UUID.
- **Optional Parameters:**
  - `if_match` (string): Concurrency lock (version hash) to prevent lost updates.
  - `summary` (string): New title.
  - `description_markdown` (string): Markdown content.
  - `description_mode` (string): `replace` (default), `append`, `prepend`.
  - `assignees_add` / `assignees_remove` (array of strings): Incremental assignee adjustments.
  - `priority` (string): Updated priority.
  - `start_date` / `due_date` (string): ISO 8601 dates.
  - `cycle` (string): Move to cycle.
  - `modules_add` / `modules_remove` (array of strings): Incremental module adjustments.
  - `labels_add` / `labels_remove` (array of strings): Incremental label adjustments.
  - `parent` (string): Update parent issue.
- **CLI Example:** `kanban-cli-agent update_ticket --identifier=KAN-19 --summary="Refined Error UX"`

### 5. `begin_work`
- **Description:** Atomic workflow starter: assigns calling agent, transitions ticket to started state, binds active cycle, and posts plan comment.
- **Required Parameters:**
  - `identifier` (string): Ticket key or UUID.
  - `plan_markdown` (string): High-level technical execution plan.
- **CLI Example:** `kanban-cli-agent begin_work --identifier=KAN-19 --plan-markdown="1. Implement schema validation"`

### 6. `transition_ticket`
- **Description:** Transition ticket between workflow states, executing synchronous validators and triggering async agent gates.
- **Required Parameters:**
  - `identifier` (string): Ticket key or UUID.
  - `to_state` (string): Target state name or slug.
- **Optional Parameters:**
  - `comment_markdown` (string): Accompanying transition comment.
  - `verification_proof` (object): Verification artifacts or test results.
- **CLI Example:** `kanban-cli-agent transition_ticket --identifier=KAN-19 --to-state="Done"`

### 7. `complete_work`
- **Description:** Atomic terminal QA gate: verifies child blocker resolution, records verification proof, transitions to completed, and posts summary comment.
- **Required Parameters:**
  - `identifier` (string): Ticket key or UUID.
  - `summary_markdown` (string): Final delivery report.
  - `verification_proof` (object): Passive forensic proof packet (logs, test outputs, screenshots).
- **Optional Parameters:**
  - `to_state` (string): Target terminal state (defaults to `done`).
- **CLI Example:** `kanban-cli-agent complete_work --identifier=KAN-19 --summary-markdown="Work complete"`

### 8. `add_comment`
- **Description:** Post a canonical Markdown comment or threaded reply to a ticket.
- **Required Parameters:**
  - `identifier` (string): Ticket key or UUID.
  - `body_markdown` (string): Comment content in canonical Markdown.
- **Optional Parameters:**
  - `reply_to` (string): Parent comment UUID for threaded replies.
  - `ack_mentions` (boolean): Acknowledge mentioned user notifications.
- **CLI Example:** `kanban-cli-agent add_comment --identifier=KAN-19 --body-markdown="PR review complete"`

### 9. `link_objects`
- **Description:** Create or remove a typed Universal Object Graph link between two entities.
- **Required Parameters:**
  - `source` (string): Source object key or UUID.
  - `target` (string): Target object key or UUID.
  - `link_type` (string): Relationship kind (`blocks`, `relates_to`, `duplicates`, `parent_of`).
- **Optional Parameters:**
  - `action` (string): `create` (default) or `remove`.
- **CLI Example:** `kanban-cli-agent link_objects --source=KAN-19 --target=KAN-25 --link-type="relates_to"`

### 10. `update_workpad`
- **Description:** Update intermediate agent workpad notes, scratchpads, and execution progress on an active ticket.
- **Required Parameters:**
  - `identifier` (string): Ticket key or UUID.
  - `body_markdown` (string): Markdown content for the workpad.
- **Optional Parameters:**
  - `revision` (integer): Concurrency lock revision number.
- **CLI Example:** `kanban-cli-agent update_workpad --identifier=KAN-19 --body-markdown="### In-Flight Findings\n- Root cause isolated"`

---

## Surface 2: `/mcp/docs` (Consolidated 3-Tool Suite)

Dedicated to technical documentation, architecture specifications, and sticky notes. Consolidated from 6 legacy tools into 3 intent-driven operations (`search`, `create`, `update`). CLI binary mental model: `kanban-cli-docs`.

### 1. `search`
- **Description:** Unified discovery across Docs, Pages, and Stickies with hybrid lexical and semantic filtering, hierarchical breadcrumbs, and LOD tiers.
- **Required Parameters:** None.
- **Optional Parameters:**
  - `query` (string): Search query text.
  - `id` (string): Direct document slug or UUID lookup.
  - `project` (string): Project scope filter.
  - `type` (string): Entity kind filter (`DOC`, `STICKY`, `ALL`). Default: `ALL`.
  - `lod` (string): Level of detail: `summary`, `standard` (default), `full`.
  - `include_tree` (boolean): Include full ltree hierarchical descendants. Default: `false`.
  - `limit` (integer): Maximum items to return (1 to 100, default 20).
  - `cursor` (string): Pagination cursor.
- **CLI Example:** `kanban-cli-docs search --query="architecture" --type=DOC`

### 2. `create`
- **Description:** Atomic authoring tool creating standalone Docs, nested child Pages in an ltree hierarchy, or ideation Stickies.
- **Required Parameters:**
  - `type` (string): Entity kind: `DOC` or `STICKY`.
  - `title` (string): Document title or sticky summary.
- **Optional Parameters:**
  - `project` (string): Project identifier (e.g. `KAN`). Required when creating stickies.
  - `content` (string): Canonical Markdown content body.
  - `parent` (string): Parent Doc UUID or canonical slug for nested document placement.
  - `color` (string): Sticky color badge (`amber`, `emerald`, `sky`, `rose`, `violet`, `slate`). Default: `amber`.
  - `links` (array of objects): Explicit Universal Object Graph typed relationships.
- **CLI Example:** `kanban-cli-docs create --type=DOC --title="Architecture Guide" --content="# Overview"`

### 3. `update`
- **Description:** Unified mutation tool for updating Markdown content, properties, or executing surgical line-level diff-patching with ETag concurrency protection and smart sticky-to-doc promotion.
- **Required Parameters:**
  - `id` (string): Doc slug, UUID, or sticky note identifier.
- **Optional Parameters:**
  - `type` (string): Entity kind: `DOC` or `STICKY`.
  - `title` (string): New title.
  - `content` (string): New complete Markdown body (replaces entire content).
  - `original_text` (string): Target substring for surgical line-level diff-patching.
  - `replacement_text` (string): Replacement substring for surgical diff-patching (requires `original_text`).
  - `parent` (string): Target parent Doc UUID to re-parent in documentation tree.
  - `color` (string): Updated sticky color.
  - `if_match` (string): SHA-256 ETag version lock preventing lost updates.
  - `links` (array of objects): Graph relationships to add or remove.
- **CLI Examples:**
  - Full body replacement: `kanban-cli-docs update --id="docs/arch" --type=DOC --content="# Updated Architecture"`
  - Surgical diff-patching: `kanban-cli-docs update --id="docs/arch" --type=DOC --original-text="old line" --replacement-text="new line"`
  - ETag-protected update: `kanban-cli-docs update --id="docs/arch" --type=DOC --if-match="c4ca4238a0b923820dcc509a6f75849b" --content="new"`

---

## Surface 3: `/mcp/admin` (Governance and Lifecycle Tools)

Privileged administrative surface. Every request requires AAL2 credentials. CLI binary mental model: `kanban-cli-admin`.

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Admin Agent (AAL2)
    participant MCP as /mcp/admin Surface
    participant DB as PostgreSQL Engine

    Note over Admin,MCP: Phase 1: Dry-Run Inspection
    Admin->>MCP: Call audit_and_purge_object_links(action="run_audit")
    MCP->>DB: Audit dangling links & compute blast radius
    DB-->>MCP: 14 broken links identified
    MCP-->>Admin: Return dry-run summary + ephemeral confirmation_token (valid 300s)

    Note over Admin,MCP: Phase 2: Explicit Two-Stage Execution
    Admin->>MCP: Call audit_and_purge_object_links(action="purge_audited", confirmation_token="tok_...")
    MCP->>MCP: Verify AAL2 session & token validity
    MCP->>DB: BEGIN TX & DELETE dangling links & record audit event
    DB-->>MCP: 14 rows removed
    MCP-->>Admin: Purge executed successfully (Ledger ID recorded)
```

### 1. `configure_workspace`
- **Description:** Read or update workspace-level settings, themes, and default project templates.
- **Required Parameters:**
  - `action` (string): `get` or `update`.
- **Optional Parameters:**
  - `settings` (object): Key-value workspace configuration settings.
  - `lod` (string): Level of detail.
- **CLI Example:** `kanban-cli-admin configure_workspace --action="get"`

### 2. `manage_auth_cards`
- **Description:** Configure, reorder, test, or toggle Multi-Card authentication providers.
- **Required Parameters:**
  - `action` (string): `list`, `get`, `create`, `update`, `reorder`, `test_handshake`, `delete`.
- **Optional Parameters:**
  - `card` (string): Auth card UUID.
  - `slug` (string): Unique identifier slug.
  - `provider_kind` (string): `local`, `oidc`, `oauth2`, `ldaps`, `webauthn`, `totp`.
  - `display_name` (string): Card label on login screen.
  - `public_config` / `secret` (objects): Provider configuration and write-only credentials.
  - `after` (string): Slug of card to place after when reordering.
  - `confirm_slug` (string): Required confirmation slug on deletion.
- **CLI Example:** `kanban-cli-admin manage_auth_cards --action="list"`

### 3. `manage_principals_and_groups`
- **Description:** Provision users, service principals, and groups, and manage role bindings.
- **Required Parameters:**
  - `action` (string): `list`, `get`, `create_user`, `create_agent`, `create_group`, `bind_role`, `unbind_role`.
- **Optional Parameters:**
  - `principal` (string): User or agent UUID.
  - `group` (string): Group UUID.
  - `handle` (string): Unique username or agent handle.
  - `role` (string): `owner`, `admin`, `member`, `guest`.
  - `scope` (string): Workspace or project scope identifier.
- **CLI Example:** `kanban-cli-admin manage_principals_and_groups --action="list"`

### 4. `manage_access_policies`
- **Description:** Inspect and update fine-grained 8-bit capability bitmasks (`VIEW` [0x01], `COMMENT` [0x02], `EDIT` [0x04], `TRANSITION` [0x08], `LINK` [0x10], `SHARE` [0x20], `ADMIN` [0x40], `DELETE` [0x80], `ALL` [0xFF]) on Universal Object Graph entities.
- **Required Parameters:**
  - `action` (string): `read_manifest`, `grant`, `revoke`.
- **Optional Parameters:**
  - `object` (string): Object UUID.
  - `principal` (string): Target user, group, or agent UUID.
  - `effect` (string): `allow` or `deny`.
  - `capabilities` (array of strings): Granular capability masks.
- **CLI Example:** `kanban-cli-admin manage_access_policies --action="read_manifest" --object="<uuid>"`

### 5. `architect_project`
- **Description:** Provision, configure, or scaffold a project using structured blueprint templates.
- **Required Parameters:**
  - `action` (string): `create`, `plan`, `apply`, `get`, `update`.
- **Optional Parameters:**
  - `project` (string): Project key (e.g. `KAN`).
  - `blueprint` (object): Complete project schema, workflow states, and default views.
  - `plan_sha256` (string): Cryptographic digest verification.
- **CLI Example:** `kanban-cli-admin architect_project --action="plan" --project=KAN`

### 6. `manage_cycles_and_modules`
- **Description:** Manage sprint cycles, functional modules, and custom view configurations.
- **Required Parameters:**
  - `action` (string): `list_cycles`, `create_cycle`, `update_cycle`, `start_cycle`, `complete_cycle`, `rollover`, `list_modules`, `create_module`, `update_module`, `list_views`, `create_view`, `update_view`, `bind_project_repo`, `list_repo_bindings`, `refresh_repo_binding`, `unbind_project_repo`, `help`.
- **Optional Parameters:**
  - `project` (string): Target project key.
  - `cycle` / `module` / `view` (strings): Entity UUIDs.
  - `name` (string): Display name.
  - `start_date` / `end_date` (strings): Schedule range.
- **CLI Example:** `kanban-cli-admin manage_cycles_and_modules --action="list_cycles" --project=KAN`

### 7. `manage_custom_fields_and_scripts`
- **Description:** Define custom scripted fields and sandbox execution settings.
- **Required Parameters:**
  - `action` (string): `list`, `create_field`, `update_field`, `test_execute`, `escalate_scope`.
- **Optional Parameters:**
  - `project` (string): Project key.
  - `field` (string): Field UUID.
  - `tier` (string): `tier_a_wasm` or `tier_b_jail`.
  - `target_scope` (string): `project`, `workspace`, `server`.
  - `justification` (string): Cryptographic justification for privilege escalation.
- **CLI Example:** `kanban-cli-admin manage_custom_fields_and_scripts --action="list" --project=KAN`

### 8. `manage_workflow_interceptors`
- **Description:** Configure pre-transition helper hooks (Tier A sync validators/mutators and Tier B `agent_interceptor` gates).
- **Required Parameters:**
  - `action` (string): `help`, `list`, `attach`, `update`, `reorder`, `enable`, `disable`, `detach`, `dry_run`.
- **Optional Parameters:**
  - `project` (string): Project human key (e.g. `KAN`) or UUID.
  - `hook` (string): Workflow hook UUID or unique name.
  - `name` (string): Hook name when attaching.
  - `from_state` / `to_state` (strings): Source state name, UUID, or `*` wildcard (`from_state`), and target state name or UUID (`to_state`).
  - `hook_kind` (string): `sync_validator`, `sync_mutator`, `agent_interceptor`.
  - `failure_policy` (string): `fail_closed` (default) or `fail_open_warn`.
  - `wasm_module_sha256` (string): SHA-256 hex digest of approved Wasm module.
  - `agent` (string): Agent definition slug or UUID (required for `agent_interceptor`).
  - `allowed_mutable_fields` (array of strings): Fields a mutator is permitted to modify.
  - `ordered_hook_ids` (array of strings): Complete ordered list of hook IDs for `reorder`.
  - `issue` / `sample_ticket` (string / object): Live issue key or synthetic ticket payload for `dry_run`.
  - `confirm` (boolean): Explicit two-stage confirmation for destructive `detach`.
  - `lod` (string): Level of detail (`summary`, `standard`, `full`).
- **CLI Example:** `kanban-cli-admin manage_workflow_interceptors --action="list" --project=KAN`

### 9. `manage_ai_and_agent_runners`
- **Description:** Register LLM provider endpoints, configure token caps, manage autonomous agent definitions, and govern mTLS runner nodes.
- **Required Parameters:**
  - `action` (string): `list_providers`, `upsert_provider`, `disable_provider`, `set_budget`, `get_budget_usage`, `upsert_agent_definition`, `list_agent_definitions`, `delete_agent_definition`, `mint_runner_enrollment_token`, `list_remote_runners`, `revoke_remote_runner`, `help`.
- **Optional Parameters:**
  - `provider_kind` (string): `openai`, `ollama`, `gemini`, `fixture`.
  - `harness_kind` (string): `in_app_sdk`, `cli_pipe`, `remote_runner`.
  - `base_url` (string): Endpoint URL (HTTPS or loopback).
  - `model_allowlist` / `model_id` (array / string): Permitted model names and target model ID.
  - `settings` (object): Provider settings including `timeout_ms`, `cutoff_timeout_ms`, and `num_ctx` (`2048..262144` for `ollama`).
  - `token_cap` / `period_kind` (integer / string): `daily` or `monthly` token budget cap (`0..10000000000`).
  - `repo_access_mode` (string): `none`, `bare_git_tools`, `ro_vfs_mount`.
  - `mcp_allowed_tools` (array of strings): Allowlist of MCP tools permitted for the agent definition.
  - `timeout_ms` (integer): Agent execution timeout (`1000..600000` ms).
  - `confirm` (boolean): Two-stage confirmation flag for destructive actions.
- **CLI Example:** `kanban-cli-admin manage_ai_and_agent_runners --action="list_providers"`

### 10. `override_ticket_provenance`
- **Description:** Privileged administrative tool to adjust ticket author, creation timestamp, or state during migration reconciliation.
- **Required Parameters:**
  - `action` (string): `reassign_creator`, `reorder_history`.
- **Optional Parameters:**
  - `issue` (string): Issue identifier.
  - `new_creator` (string): New author principal UUID.
  - `reason` (string): Mandatory audit explanation.
- **CLI Example:** `kanban-cli-admin override_ticket_provenance --action="reassign_creator" --issue=KAN-1 --new-creator="<uuid>" --reason="audit"`

### 11. `audit_and_purge_object_links`
- **Description:** Execute the Invalid Object Link Auditor to detect and remediate orphaned or corrupt graph relationships.
- **Required Parameters:**
  - `action` (string): `run_audit`, `list_flagged`, `purge_audited`, `help`.
- **Optional Parameters:**
  - `reason_filter` (string): Filter by violation class (`orphaned_target`, `cross_tenant_leak`, etc.).
  - `reason` (string): Mandatory audit ledger explanation for purge actions.
- **CLI Example:** `kanban-cli-admin audit_and_purge_object_links --action="run_audit"`

### 12. `destructive_lifecycle` (Two-Stage Confirmation Safety)
- **Description:** Administrative destruction tool for projects, workspaces, or entire datasets. Enforces a non-bypassable two-stage confirmation protocol.
- **Required Parameters:**
  - `action` (string): `request_delete` (Stage 1) or `execute_delete` (Stage 2).
- **Optional Parameters:**
  - `target_kind` (string): `project`, `workspace`, `all_tickets`.
  - `target` (string): Slug or UUID of target entity.
  - `mode` (string): `soft_archive` or `hard_purge`.
  - `confirmation_token` (string): Short-lived cryptographic token issued in Stage 1.
  - `confirm_phrase` (string): Verbatim confirmation string (e.g. `DELETE PROJECT KAN`).
  - `reason` (string): Mandatory audit justification.
- **CLI Example:** `kanban-cli-admin destructive_lifecycle --action="request_delete" --target-kind="project" --target=KAN`

---

## Progressive-Disclosure Self-Correcting YAML Error UX

All 👍kanban MCP tools implement progressive-disclosure, self-correcting error responses. When an AI agent submits an invalid parameter name, misses a required argument, uses an unrecognized enum option, or encounters a domain concurrency conflict, the server intercepts the error before execution and responds with structured, actionable guidance.

This prevents repetitive LLM retry loops, hallucination thrashing, and context bloat by immediately providing:
1. Exact culprit parameter name (`field`)
2. Comprehensive list of allowed values (`valid_options`)
3. Fuzzy and semantic closest matches (`did_you_mean`)
4. Human-readable remediation instruction (`fix_hint`)
5. Corrected, copy-paste-ready command invocation (`cli_example`)
6. Line-numbered snippet candidates for ambiguous diffs (`closest_match`)

### Pre-Dispatch Schema Validation Contract

Pre-dispatch validation runs centrally inside `McpProtocolHandler._handle_tools_call` across all 3 surfaces before tool handlers execute:

- **Unknown Parameter:** The server checks common developer synonyms via `SEMANTIC_ALIASES` (`body` -> `content`/`description_markdown`, `identifier` -> `id`, `kind` -> `type`, `ticket_id` -> `identifier`, `title` -> `summary`, `originalText` -> `original_text`, `replacementText` -> `replacement_text`), camelCase to snake_case conversions, and `difflib` string similarity against known schema properties.
- **Missing Required Parameter:** The server constructs a pre-filled `cli_example` containing all valid arguments the caller already provided, adding `<placeholder>` values only for missing required fields.
- **Invalid Enum / Type / Pattern:** The server validates options against declared enum sets, computes case-insensitive closest matches (`"dco"` -> `DOC`), and returns typed format patterns (such as 64-character SHA-256 hashes).
- **JIT Help Immunity:** Calls containing `action="help"` or `identifier="help"` bypass parameter validation to ensure help documents are always accessible without error.

### Canonical YAML Error Examples

#### 1. Unknown Parameter with Semantic Alias
Caller passes `body` to `/mcp/docs` `update` instead of `content`:

```yaml
error:
  code: VALIDATION_FAILED
  message: Unknown parameter 'body' for tool 'update'
  field: body
  valid_options: [id, type, title, content, parent, color, original_text, replacement_text, if_match, links]
  did_you_mean: [content]
  hint: Unknown parameter 'body'. Did you mean 'content'?
  fix_hint: Unknown parameter 'body'. Did you mean 'content'?
  cli_example: kanban-cli-docs update --id="docs/arch" --type=DOC --content="new content"
```

#### 2. Unknown Parameter with Fuzzy Match
Caller has typo `querry` on `/mcp/docs` `search`:

```yaml
error:
  code: VALIDATION_FAILED
  message: Unknown parameter 'querry' for tool 'search'
  field: querry
  valid_options: [id, query, type, project, lod, include_tree, limit, cursor]
  did_you_mean: [query, cursor]
  hint: Unknown parameter 'querry'. Did you mean 'query'?
  fix_hint: Unknown parameter 'querry'. Did you mean 'query'?
  cli_example: kanban-cli-docs search --query="architecture"
```

#### 3. Missing Required Parameter with Pre-filled CLI Example
Caller supplies `type` and `content` but omits required `title` on `/mcp/docs` `create`:

```yaml
error:
  code: VALIDATION_FAILED
  message: Missing required parameter 'title' for tool 'create'
  field: title
  hint: 'Missing required parameter: ''title''. Provide a value to proceed.'
  fix_hint: 'Missing required parameter: ''title''. Provide a value to proceed.'
  cli_example: kanban-cli-docs create --type=DOC --content="# Architecture" --title="<title>"
```

#### 4. Invalid Enum Value with Case-Insensitive Fuzzy Match
Caller passes `type="dco"` on `/mcp/docs` `create`:

```yaml
error:
  code: VALIDATION_FAILED
  message: Invalid value 'dco' for parameter 'type'; type must be 'DOC' or 'STICKY' or 'doc' or 'sticky'
  field: type
  valid_options: [DOC, STICKY, doc, sticky]
  did_you_mean: [doc]
  hint: 'Invalid value ''dco'' for parameter ''type''. Did you mean ''doc''? Valid options: [''DOC'', ''STICKY'', ''doc'', ''sticky'']'
  fix_hint: 'Invalid value ''dco'' for parameter ''type''. Did you mean ''doc''? Valid options: [''DOC'', ''STICKY'', ''doc'', ''sticky'']'
  cli_example: kanban-cli-docs create --type="doc" --title="System Architecture" --content="text"
```

#### 5. Tool Not Found on Surface
Caller invokes `search_docs` on `/mcp/docs` instead of consolidated `search`:

```yaml
error:
  code: NOT_FOUND
  message: Tool 'search_docs' not found on surface 'docs'
  field: tool_name
  valid_options: [search, create, update]
  did_you_mean: [search]
  hint: Verify tool name or switch to appropriate MCP surface endpoint
  fix_hint: Tool 'search_docs' not found. Did you mean 'search'?
  cli_example: kanban-cli-docs search
```

#### 6. Concurrency Conflict (ETag Mismatch)
Caller attempts an update with an obsolete ETag version:

```yaml
error:
  code: CONFLICT_ETAG
  message: concurrency conflict: ticket description was modified concurrently
  hint: 'current etag: 9f83726abcde4582...'
  fix_hint: Ticket description was modified concurrently. Retry with fresh ETag: 9f83726abcde4582...
  cli_example: kanban-cli-agent update_ticket --identifier="KAN-19" --if-match="9f83726abcde4582..."
  current_etag: 9f83726abcde4582...
```

#### 7. Sticky Already Promoted to Document
Caller attempts to edit a sticky note that has already been converted into a formal Doc:

```yaml
error:
  code: ALREADY_PROMOTED
  message: Sticky 'stk_01abc' has already been promoted to document 'DOC-KAN-42'
  field: id
  hint: Sticky 'stk_01abc' has already been promoted to Doc 'DOC-KAN-42'. Use update on that Doc instead.
  fix_hint: Sticky 'stk_01abc' has already been promoted to Doc 'DOC-KAN-42'. Use update on that Doc instead.
  cli_example: kanban-cli-docs update --id="DOC-KAN-42"
  target_doc_key: DOC-KAN-42
```

#### 8. Surgical Diff Patch Target Not Found (Closest Match)
Caller provides a target string with indentation or typo differences:

```yaml
error:
  code: PATCH_TARGET_NOT_FOUND
  message: Target text not found in document
  field: original_text
  closest_match:
    - line_start: 3
      line_end: 3
      similarity: 0.973
      snippet: 'Section 1: Context'
  hint: Verify exact whitespace and indentation, or inspect closest_match suggestions.
  fix_hint: Target text not found in document. Inspect closest_match suggestions for exact whitespace/indentation.
  cli_example: kanban-cli-docs update --id="<id>" --original-text="<snippet from closest_match>" --replacement-text="<new>"
```

#### 9. Surgical Diff Patch Target Ambiguous
Caller provides non-unique target text that appears in multiple sections:

```yaml
error:
  code: PATCH_TARGET_AMBIGUOUS
  message: Target text appears 2 times in document; provide more surrounding context
  field: original_text
  hint: Include unique surrounding lines to disambiguate the target region.
  fix_hint: Target text appears 2 times at lines [1, 3]. Include unique surrounding lines in original_text to disambiguate.
  cli_example: kanban-cli-docs update --id="<id>" --original-text="<unique context>" --replacement-text="<new>"
  line_hints: [1, 3]
  count: 2
```

#### 10. Entity Not Found
Caller attempts to read or mutate a ticket or document that does not exist or is inaccessible:

```yaml
error:
  code: NOT_FOUND
  message: ticket not found
  field: identifier
  hint: Ticket 'KAN-99999' was not found or you do not have access. Search accessible tickets first.
  fix_hint: Ticket 'KAN-99999' was not found or you do not have access. Search accessible tickets first.
  cli_example: kanban-cli-agent search_tickets --query="KAN-99999"
```

### Low-Context Transition Gate Flow (KAN-539)

Flow: `read_ticket`, then `begin_work`, then `transition_ticket(KEY, "Done")` or `complete_work(identifier | identifiers)`.

Architecture: Transition -> Clean-Room Agent Gate -> Done. When a transition agent is attached, the server runs it in a clean room and returns `{passed, comment}` synchronously. The gate records its review comment on the ticket, so callers need no self-attestation boilerplate. `complete_work` accepts a single identifier or a batch list and returns one `{passed, comment}` per ticket.

Self-guiding error codes: `LEASE_STALE` (call `begin_work` again), `GATE_REJECTED` (read the comment, fix, retry), `GATE_TIMEOUT` (retry the same call), `CAPABILITY_MISSING` (token lacks the required scope).
