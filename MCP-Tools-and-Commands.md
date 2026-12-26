# MCP Tools and Commands

👍kanban exposes **25 intent-driven Model Context Protocol (MCP) tools** across three isolated streamable HTTP endpoints (`2025-06-18` spec): `/mcp/agent` (10 tools), `/mcp/docs` (3 tools), and `/mcp/admin` (12 tools). Every tool accepts human keys like `KAN-42` instead of raw UUIDs, returns compact YAML (stripping nulls and empty lists to save ~35% on tokens), and replies with self-correcting `"Did you mean?"` hints whenever an agent makes a typo.

## The 4-Call Daily Agent Loop

Coding agents do 90% of their daily work on `/mcp/agent` with four commands:

1. `read_ticket(identifier="KAN-42")` - Fetch the spec, acceptance criteria, and comments.
2. `begin_work(identifier="KAN-42", plan_markdown="...")` - Claim a 15-minute lease, move the ticket to `In Progress`, and record your plan.
3. `update_workpad(identifier="KAN-42", body_markdown="...")` - Save intermediate test logs and scratch notes in the private `🤖 Workpad` without spamming comments.
4. `complete_work(identifier="KAN-42", summary_markdown="...", verification_proof={...})` - Attach proof and close the ticket (running any attached QA gate automatically).

![MCP Access Key and Client Configuration Snippet Modal](images/slice3-mcp-config-snippet-modal.png)

```mermaid
flowchart TD
    subgraph Surfaces["Three Isolated MCP Endpoints"]
        AgentSurf["/mcp/agent (10 Tools) - <= 2,450 token budget - Coding & QA Agents"]
        DocsSurf["/mcp/docs (3 Tools) - <= 1,350 token budget - Docs & Stickies"]
        AdminSurf["/mcp/admin (12 Tools) - AAL2 Required - Workspace & Ops Admins"]
    end

    subgraph LOD["Compact YAML + Detail Tiers"]
        Summary["lod='low' or 'summary' - Keys, titles, states"]
        Standard["lod='standard' - Description & assignees"]
        Full["lod='full' - Full history, links & access manifest"]
    end

    Surfaces --> LOD
```

---

## Surface 1: `/mcp/agent` (10 Coding and QA Tools)

Strictly bounded by the caller's role with zero administrative or destructive tools. CLI mental model: `kanban-cli-agent`.

### 1. `search_tickets`
- **Purpose:** Hybrid or lexical search across project tickets with state, assignee, cycle, module, label, and gate filtering.
- **Required Parameters:** None.
- **Optional Parameters:**
  - `query` (string): Search text.
  - `workspace` (string): Workspace slug or UUID.
  - `project` (string): Project key (e.g. `KAN`).
  - `states` (array of strings): Specific state names.
  - `state_groups` (array of strings): State group filters.
  - `include_closed` (boolean): Include completed/cancelled tickets.
  - `assignees` (array of strings): User or agent handles.
  - `cycle` (string): Cycle slug or UUID.
  - `modules` (array of strings): Module slugs.
  - `labels` (array of strings): Label names.
  - `blocked` (boolean): Filter blocked items.
  - `gate_status` (string): `pending`, `approved`, or `rejected`.
  - `mode` (string): `lexical` (default) or `hybrid`.
  - `lod` (string): `low` (default), `summary`, or `standard`.
  - `limit` (integer): `1` to `50` (default `20`).
  - `cursor` (string): Pagination cursor.
- **Example:** `kanban-cli-agent search_tickets --query="progressive error" --project=KAN`

### 2. `read_ticket`
- **Purpose:** Retrieve ticket details, canonical Markdown description, workpad/comments, and access visibility.
- **Required Parameters:**
  - `identifier` (string): Ticket key (e.g. `KAN-42`) or UUID.
- **Optional Parameters:**
  - `workspace` (string): Workspace context.
  - `lod` (string): `low`, `summary`, `standard` (default), or `full`.
  - `comments_limit` (integer): `0` to `50` (default `20`).
- **Example:** `kanban-cli-agent read_ticket --identifier=KAN-19 --lod=standard`

### 3. `create_ticket`
- **Purpose:** Create a single ticket or an atomic parent-child tree (max 50 total nodes, depth <= 6; omit `project` and `parent` inside `children`).
- **Required Parameters:**
  - `project` (string): Target project key (root only; inherited by children).
  - `summary` (string): Ticket title.
- **Optional Parameters:**
  - `description_markdown` (string): Canonical Markdown body.
  - `state` (string): Initial state key.
  - `priority` (string): `urgent`, `high`, `medium`, `low`, `none`.
  - `assignees` (array of strings): Assignee handles.
  - `labels` (array of strings): Label names.
  - `cycle` (string): Cycle slug or UUID.
  - `modules` (array of strings): Module slugs.
  - `parent` (string): Parent issue identifier (root only; omit inside `children`).
  - `start_date` / `due_date` (string): ISO 8601 dates.
  - `children` (array of objects): Nested child tickets (each requires `summary`; must omit `project` and `parent`).
- **Example:** `kanban-cli-agent create_ticket --project=KAN --summary="Self-correcting error UX"`

### 4. `update_ticket`
- **Purpose:** Update ticket fields, Markdown description, assignees, labels, or lease status. Use `transition_ticket` for workflow column moves.
- **Required Parameters:**
  - `identifier` (string): Ticket key or UUID.
- **Optional Parameters:**
  - `if_match` (string): Version ETag lock to prevent lost updates.
  - `summary` (string): Updated title.
  - `description_markdown` (string): Canonical Markdown content.
  - `description_mode` (string): `append` (default) or `replace`.
  - `assignees_add` / `assignees_remove` (array of strings): Incremental assignee updates.
  - `priority` (string): Updated priority.
  - `start_date` / `due_date` (string): ISO 8601 dates.
  - `cycle` (string): Target cycle.
  - `modules_add` / `modules_remove` (array of strings): Incremental module updates.
  - `labels_add` / `labels_remove` (array of strings): Incremental label updates.
  - `parent` (string): Parent issue identifier.
  - `fencing_token` (integer): Monotonic lease fencing token.
  - `lease_action` (string): `renew`, `release`, or `keep`.
- **Example:** `kanban-cli-agent update_ticket --identifier=KAN-19 --summary="Refined Error UX"`

### 5. `begin_work`
- **Purpose:** Atomically acquire/renew an agent lease, assign the ticket, move it to a started state, bind the active cycle, and post your plan.
- **Required Parameters:**
  - `identifier` (string): Ticket key or UUID.
  - `plan_markdown` (string): Technical implementation plan.
- **Optional Parameters:**
  - `ttl_seconds` (integer): Lease duration (`60` to `7200` seconds).
  - `fencing_token` (integer): Existing fencing token when renewing.
  - `lease_action` (string): `acquire` or `renew`.
  - `use_workpad` (boolean): Store intermediate traces in the silent workpad (default `true`).
- **Example:** `kanban-cli-agent begin_work --identifier=KAN-19 --plan-markdown="1. Implement schema validation"`

### 6. `transition_ticket`
- **Purpose:** Move a ticket between workflow columns, running synchronous Tier A rules and any attached Tier B AI gates.
- **Required Parameters:**
  - `identifier` (string): Ticket key or UUID.
  - `to_state` (string): Target state name or slug.
- **Optional Parameters:**
  - `comment_markdown` (string): Transition note.
  - `verification_proof` (object): Structured proof artifacts or test outputs.
  - `fencing_token` (integer): Lease fencing token.
  - `lease_action` (string): `renew`, `release`, or `keep`.
- **Example:** `kanban-cli-agent transition_ticket --identifier=KAN-19 --to-state="In Review"`

### 7. `complete_work`
- **Purpose:** Complete one ticket (`identifier`) or a batch (`identifiers`) through any attached clean-room Done gate, record proof, and release the lease.
- **Required Parameters:** None enforced statically at JSON Schema level, though callers supply `identifier` or `identifiers` (plus `summary` / `summary_markdown` and `verification_proof` when completing work).
- **Optional Parameters:**
  - `identifier` (string): Single ticket key or UUID.
  - `identifiers` (array of strings): Batch list of ticket keys or UUIDs.
  - `summary` / `summary_markdown` (string): Final delivery summary.
  - `verification_proof` (object): Test logs, build checks, and screenshot proof paths.
  - `to_state` (string): Target terminal state (defaults to `Done`).
  - `fencing_token` (integer): Lease fencing token.
  - `lease_action` (string): `release`, `keep`, or `renew`.
- **Example:** `kanban-cli-agent complete_work --identifier=KAN-19 --summary-markdown="Tests passing"`

### 8. `add_comment`
- **Purpose:** Post a canonical Markdown comment or threaded reply.
- **Required Parameters:**
  - `identifier` (string): Ticket key or UUID.
  - `body_markdown` (string): Comment body.
- **Optional Parameters:**
  - `reply_to` (string): Parent comment UUID.
  - `ack_mentions` (boolean): Acknowledge mentioned notifications (default `false`).
- **Example:** `kanban-cli-agent add_comment --identifier=KAN-19 --body-markdown="PR review complete"`

### 9. `link_objects`
- **Purpose:** Add or remove a typed Universal Object Graph relationship between two entities.
- **Required Parameters:**
  - `source` (string): Source key or UUID.
  - `target` (string): Target key or UUID.
  - `link_type` (string): Relationship kind (e.g. `blocks`, `relates_to`, `duplicates`, `parent_of`).
- **Optional Parameters:**
  - `action` (string): `add` (default) or `remove`.
- **Example:** `kanban-cli-agent link_objects --source=KAN-19 --target=KAN-25 --link-type="relates_to"`

### 10. `update_workpad`
- **Purpose:** Write intermediate reasoning, test results, and scratch notes into the collapsible `🤖 Workpad` slot without spamming human comments.
- **Required Parameters:**
  - `identifier` (string): Ticket key or UUID.
  - `body_markdown` (string): Markdown workpad content (max 65,536 bytes).
- **Optional Parameters:**
  - `revision` (integer): Optimistic concurrency revision number.
- **Example:** `kanban-cli-agent update_workpad --identifier=KAN-19 --body-markdown="### Checks\n- pytest: 42 passed"`

---

## Surface 2: `/mcp/docs` (3 Docs and Sticky Tools)

Consolidated into 3 high-leverage tools for docs, nested child pages, and color-coded stickies. CLI mental model: `kanban-cli-docs`.

### 1. `search`
- **Purpose:** Read by `id` (or `id="help"`), list project docs/stickies, or run hybrid lexical/semantic knowledge search.
- **Required Parameters:** None.
- **Optional Parameters:**
  - `id` (string): Document slug, sticky ID, or UUID (`id="help"` returns surface help).
  - `query` (string): Search text.
  - `type` (string): `ALL` (default), `DOC`, `STICKY` (case-insensitive).
  - `project` (string): Project key filter.
  - `mode` (string): `hybrid` (default) or `lexical`.
  - `lod` (string): `summary`, `standard` (default), or `full`.
  - `include_tree` (boolean): Include nested child pages (default `false`).
  - `limit` (integer): `1` to `50` (default `20`).
  - `cursor` (string): Pagination cursor.
- **Example:** `kanban-cli-docs search --query="architecture" --type=DOC`

### 2. `create`
- **Purpose:** Create a Doc, nested child Page under `parent`, or Sticky note, with optional inline graph links.
- **Required Parameters:**
  - `type` (string): `DOC` or `STICKY` (case-insensitive).
  - `title` (string): Document title or sticky heading.
- **Optional Parameters:**
  - `project` (string): Project key (required for stickies).
  - `content` (string): Canonical Markdown body (default `""`).
  - `parent` (string): Parent Doc UUID or slug for nested pages.
  - `color` (string): Sticky color (`amber` default, `mint`, `sky`, `lavender`, `coral`, `slate`).
  - `links` (array of objects): Typed object links to attach inline.
- **Example:** `kanban-cli-docs create --type=DOC --title="Architecture Guide" --content="# Overview"`

### 3. `update`
- **Purpose:** Update Markdown content, metadata, or run surgical line-level diff-patching with ETag safety, or promote a Sticky to a Doc (`type="DOC"`).
- **Required Parameters:**
  - `id` (string): Doc slug, sticky ID, or UUID.
- **Optional Parameters:**
  - `type` (string): `DOC` or `STICKY` (case-insensitive; passing `DOC` on a sticky promotes it).
  - `title` (string): Updated title.
  - `content` (string): Complete replacement Markdown body.
  - `parent` (string): New parent Doc UUID/slug.
  - `color` (string): Updated sticky color.
  - `original_text` (string): Exact snippet to replace during surgical diff-patching.
  - `replacement_text` (string): Replacement snippet (paired with `original_text`).
  - `if_match` (string): SHA-256 ETag version lock.
  - `links` (array of objects): Object links to update.
- **Examples:**
  - Full update: `kanban-cli-docs update --id="docs/arch" --type=DOC --content="# Updated"`
  - Diff patch: `kanban-cli-docs update --id="docs/arch" --type=DOC --original-text="old line" --replacement-text="new line"`

---

## Surface 3: `/mcp/admin` (12 Governance and Ops Tools)

Every tool on `/mcp/admin` requires Authenticator Assurance Level 2 (AAL2) credentials, and every tool supports `action="help"` for zero-error JIT reference. CLI mental model: `kanban-cli-admin`.

![MCP Scope Badges Showing Global, Workspace, and Project Isolation](images/59-mcp-scope-badge.png)

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Admin (AAL2)
    participant MCP as /mcp/admin Surface
    participant DB as PostgreSQL

    Admin->>MCP: 1. destructive_lifecycle(action="request_delete", target_kind="project", target="KAN")
    MCP->>DB: Compute blast radius preview
    DB-->>MCP: Affected tickets, docs, and links
    MCP-->>Admin: Preview + short-lived confirmation_token

    Admin->>MCP: 2. destructive_lifecycle(action="execute_delete", confirmation_token="tok_...", confirm_phrase="DELETE PROJECT KAN", reason="...")
    MCP->>MCP: Verify AAL2 + token + phrase
    MCP->>DB: Execute inside audited transaction
    MCP-->>Admin: Purge complete + audit ledger ID
```

### 1. `configure_workspace`
- **Purpose:** Read or update workspace branding, security defaults, retention windows, and `air_gap_mode`.
- **Required:** `action` (`get`, `update`, `help`).
- **Optional:** `settings` (object), `lod` (`summary` default, `standard`, `full`).

### 2. `manage_auth_cards`
- **Purpose:** Manage login provider cards, ordering, live handshakes, and anti-lockout guards.
- **Required:** `action` (`list`, `get`, `create`, `update`, `enable`, `disable`, `reorder`, `test_handshake`, `delete`, `help`).
- **Optional:** `card`, `slug`, `provider_kind` (`OIDC`, `OAUTH2`, `LDAP`, `LOCAL_ADMIN`), `display_name`, `button_subtext`, `icon_preset`, `public_config`, `secret`, `allowed_email_domains`, `auto_provision_users`, `after`, `confirm_slug`, `lod`.

### 3. `manage_principals_and_groups`
- **Purpose:** Provision or deactivate users, groups, and service agents, and bind RBAC roles.
- **Required:** `action` (`list`, `get`, `provision_user`, `provision_group`, `provision_agent`, `deactivate`, `reactivate`, `add_member`, `remove_member`, `bind_role`, `unbind_role`, `help`).
- **Optional:** `principal`, `group`, `handle`, `display_name`, `email`, `role`, `scope`, `filter` (`USER`, `GROUP`, `AGENT`, `SERVICE_PRINCIPAL`), `limit` (`1..100`, default `50`).

### 4. `manage_access_policies`
- **Purpose:** Inspect an object's `access_manifest`, grant or revoke `ALLOW`/`DENY` 8-bit capability entries (`VIEW` [0x01], `COMMENT` [0x02], `EDIT` [0x04], `TRANSITION` [0x08], `LINK` [0x10], `SHARE` [0x20], `ADMIN` [0x40], `DELETE` [0x80], `ALL` [0xFF]), or verify formal security lemmas.
- **Required:** `action` (`inspect`, `grant`, `revoke`, `lemma_status`, `verify_lemmas`, `inspect_proof_receipts`, `help`).
- **Optional:** `object`, `principal`, `effect` (`ALLOW`, `DENY`), `capabilities`, `lod`, `lemma_ids`, `drt_samples` (`16..2000`), `complexity_permutations` (`1..16`), `include_rls` (default `true`), `include_smt2` (default `false`), `limit` (`1..50`, default `20`).

### 5. `architect_project`
- **Purpose:** Read project configuration, compute diff plans, and apply declarative blueprints atomically.
- **Required:** `action` (`get`, `plan`, `apply`, `help`).
- **Optional:** `project`, `project_key`, `blueprint` (object), `plan_sha256`, `lod`.

### 6. `manage_cycles_and_modules`
- **Purpose:** Manage project cycles, sprint rollover, modules, saved views, and read-only project Git bindings.
- **Required:** `action` (`list_cycles`, `create_cycle`, `update_cycle`, `start_cycle`, `complete_cycle`, `rollover`, `list_modules`, `create_module`, `update_module`, `list_views`, `create_view`, `update_view`, `bind_project_repo`, `list_repo_bindings`, `refresh_repo_binding`, `unbind_project_repo`, `help`).
- **Optional:** `project`, `cycle`, `target_cycle`, `module`, `view`, `name`, `start_date`, `end_date`, `view_spec`, `lod`, `slug`, `remote_url`, `default_ref` (default `main`), `access_mode` (`bare_git_tools`, `ro_vfs_mount`), `credential`, `binding`, `confirm`.

### 7. `manage_custom_fields_and_scripts`
- **Purpose:** Manage admin-defined custom fields, Wasm modules, privilege escalation approvals, and field execution.
- **Required:** `action` (`help`, `list_fields`, `upsert_field`, `delete_field`, `upload_wasm_module`, `request_escalation`, `approve_escalation`, `execute_field`).
- **Optional:** `project`, `field`, `issue`, `name`, `slug`, `tier` (`wasm`, `nsjail`), `output_format` (`text`, `number`, `badge`, `markdown_snippet`, `url`, `json_table`, `severity_pill`), `output_format_metadata`, `script_source`, `wasm_module_sha256`, `target_scope` (`PROJECT`, `WORKSPACE`, `SERVER`), `credential_mode` (`INVOKING_USER`, `PROJECT_ADMIN_SP`, `SERVER_ADMIN_SP`), `egress_allowlist`, `is_enabled`, `wasm_base64`, `manifest_sha256`, `justification`, `sp_warning_acknowledged`, `force_refresh`, `confirm`, `lod`.

### 8. `manage_workflow_interceptors`
- **Purpose:** List, attach, update, reorder, toggle, detach, and dry-run workflow transition hooks (`sync_validator`, `sync_mutator`, `agent_interceptor`).
- **Required:** `action` (`help`, `list`, `attach`, `update`, `reorder`, `enable`, `disable`, `detach`, `dry_run`).
- **Optional:** `project`, `hook`, `name`, `from_state`, `to_state`, `hook_kind` (`sync_validator`, `sync_mutator`, `agent_interceptor`), `failure_policy` (`fail_closed`, `fail_open_warn`), `wasm_module_sha256`, `agent`, `allowed_mutable_fields`, `ordered_hook_ids`, `issue`, `sample_ticket`, `confirm`, `lod`.

### 9. `manage_ai_and_agent_runners`
- **Purpose:** Register AI providers, set token caps, define autonomous agents, mint single-use runner enrollment tokens, and revoke runners.
- **Required:** `action` (`list_providers`, `upsert_provider`, `disable_provider`, `set_budget`, `get_budget_usage`, `upsert_agent_definition`, `list_agent_definitions`, `delete_agent_definition`, `mint_runner_enrollment_token`, `list_remote_runners`, `revoke_remote_runner`, `help`).
- **Optional:** `id`, `provider_kind` (`openai`, `ollama`, `gemini`, `fixture`), `display_name`, `base_url`, `model_allowlist`, `residency_tier`, `priority`, `settings`, `api_key`, `is_enabled`, `project_id`, `project`, `project_key`, `provider_config_id`, `period_kind` (`daily`, `monthly`), `token_cap` (`0..10000000000`), `slug`, `agent`, `harness_kind` (`in_app_sdk`, `cli_pipe`, `remote_runner`), `model_id`, `cli_binary_allowlist_id` (`agy`, `codex`, `gemini-cli`, `claude-code`), `cli_args`, `remote_runner_pool_slug`, `repo_access_mode` (`none`, `bare_git_tools`, `ro_vfs_mount`), `mcp_allowed_tools`, `system_instructions_md`, `timeout_ms` (`1000..600000`), `pool_slug`, `ttl_seconds` (`60..900`), `status`, `runner_id`, `confirm`, `lod`.

### 10. `override_ticket_provenance`
- **Purpose:** Audited admin overrides for `Created by`, Hard WIP limits, and issue unarchivals with a mandatory `reason`.
- **Required:** `action` (`override_creator`, `override_hard_wip_move`, `unarchive_issue`, `help`).
- **Optional:** `issue`, `new_creator`, `target_state`, `after_issue`, `before_issue`, `reason`.

### 11. `audit_and_purge_object_links`
- **Purpose:** Run the Universal Object Graph Auditor, inspect flagged links, and purge defective links with an immutable audit record.
- **Required:** `action` (`run_audit`, `list_flagged`, `purge_audited`, `help`).
- **Optional:** `reason_filter` (`DANGLING_SOURCE`, `DANGLING_TARGET`, `SOFT_DELETED_ENDPOINT`, `ARCHIVED_POLICY_VIOLATION`, `TYPE_MATRIX_VIOLATION`, `CROSS_WORKSPACE_LEAK`, `PERMISSION_SEVERED`), `audit_ids`, `reason`, `lod`, `limit` (`1..100`, default `50`), `cursor`.

### 12. `destructive_lifecycle`
- **Purpose:** Two-stage deletion and restoration gate for `issue`, `project`, `doc`, `page`, `sticky`, `cycle`, `module`, and `view` entities.
- **Required:** `action` (`request_delete`, `execute_delete`, `restore`, `help`).
- **Optional:** `target_kind` (`issue`, `project`, `doc`, `page`, `sticky`, `cycle`, `module`, `view`), `target`, `mode` (`trash` default, `permanent_purge`), `confirmation_token`, `confirm_phrase`, `reason`.

---

## Self-Correcting YAML Error Hints

Whenever an agent guesses a wrong field name, omits a required parameter, or sends a stale ETag, `McpProtocolHandler._handle_tools_call` checks `SEMANTIC_ALIASES` (`body` -> `content`/`description_markdown`, `ticket_id` -> `identifier`, `title` -> `summary`, `originalText` -> `original_text`), computes `difflib` fuzzy matches, and returns a self-correcting YAML payload with `did_you_mean`, `valid_options`, `fix_hint`, `closest_match`, and a ready-to-run `cli_example`.

Calls with `action="help"` or `identifier="help"` bypass required-field validation so help is always reachable.

### Example: Semantic Alias (`body` -> `content`)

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

### Example: Fuzzy Typo (`querry` -> `query`)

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

### Example: Missing Required Field (`title`)

```yaml
error:
  code: VALIDATION_FAILED
  message: Missing required parameter 'title' for tool 'create'
  field: title
  hint: 'Missing required parameter: ''title''. Provide a value to proceed.'
  fix_hint: 'Missing required parameter: ''title''. Provide a value to proceed.'
  cli_example: kanban-cli-docs create --type=DOC --content="# Architecture" --title="<title>"
```

### Example: Diff Patch Mismatch (`closest_match`)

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

### Transition Gate Flow & Error Codes

Calling `transition_ticket(KEY, "Done")` or `complete_work(identifier | identifiers)` automatically invokes any attached clean-room QA gate, posts its `{passed, comment}` review on the ticket, and returns self-guiding error codes when action is required:

- `LEASE_STALE`: Call `begin_work` again to acquire a fresh lease.
- `GATE_REJECTED`: Read the posted gate comment, fix the gaps, and retry.
- `GATE_TIMEOUT`: Retry the same transition call.
- `CAPABILITY_MISSING`: The active MCP key lacks the required scope or capability bit.
