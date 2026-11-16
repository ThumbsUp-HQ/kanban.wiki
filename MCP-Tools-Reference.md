# Model Context Protocol (MCP) Tools Reference Manual

## Overview

The 👍kanban platform exposes 27 intent-driven Model Context Protocol (MCP) tools across three streamable HTTP surfaces (`2025-06-18` specification). Unlike conventional project management APIs that force agents to coordinate dozens of low-level CRUD endpoints, 👍kanban tools encapsulate multi-step engineering workflows into atomic, type-safe operations.

Responses are serialized using `InlineSafeDumper` compact YAML, stripping null values and empty collections to maximize LLM context efficiency and token economy.

```mermaid
flowchart TD
    subgraph Surfaces["Three Dedicated MCP Surfaces"]
        AgentSurf["/mcp/agent (9 Tools)<br/>Token budget: <= 1,850 tokens<br/>Target: Coding & QA Autonomous Agents"]
        DocsSurf["/mcp/docs (6 Tools)<br/>Token budget: <= 1,300 tokens<br/>Target: Documentation & Knowledge Bots"]
        AdminSurf["/mcp/admin (12 Tools)<br/>Token budget: <= 2,800 tokens<br/>Target: DevOps & Migration Administrators (AAL2)"]
    end

    subgraph LOD["InlineSafeDumper YAML Engine"]
        Summary["lod='summary'<br/>Keys, titles, states only"]
        Standard["lod='standard'<br/>Balanced properties & assignees"]
        Full["lod='full'<br/>Exhaustive body, history & links"]
    end

    Surfaces --> LOD
```

![MCP Access Studio and Scoped Token Governance](images/13-mcp-access-studio.png)

![MCP Level of Detail Tiers Studio](images/21-mcp-lod-tiers-studio.png)

---

## Surface 1: `/mcp/agent` (Execution and QA Tools)

Dedicated to autonomous coding agents, test runners, and QA bots. Bounded strictly by caller permissions; contains zero administrative or destructive tools.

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

### 2. `read_ticket`
- **Description:** Retrieve complete ticket details, canonical Markdown description, activity feed, and access manifest.
- **Required Parameters:**
  - `identifier` (string): Human ticket key (e.g. `KAN-42`) or UUID.
- **Optional Parameters:**
  - `workspace` (string): Workspace context.
  - `lod` (string): Level of detail: `summary`, `standard` (default), `full`.
  - `comments_limit` (integer): Max recent comments to return (default 10).

### 3. `create_ticket`
- **Description:** Create a new work item with canonical Markdown description, properties, and optional sub-tasks.
- **Required Parameters:**
  - `project` (string): Target project key (e.g. `KAN`).
  - `summary` (string): Single-line ticket title.
- **Optional Parameters:**
  - `description_markdown` (string): Canonical Markdown description.
  - `state` (string): Initial state key.
  - `priority` (string): `urgent`, `high`, `medium`, `low`, `none`.
  - `assignees` (array of strings): Handles of assignees.
  - `labels` (array of strings): Label names.
  - `cycle` (string): Cycle slug or UUID.
  - `modules` (array of strings): Module slugs.
  - `parent` (string): Parent issue identifier.
  - `start_date` (string): ISO 8601 start date.
  - `due_date` (string): ISO 8601 due date.
  - `children` (array of objects): Sub-issues to create atomically.

### 4. `update_ticket`
- **Description:** Update ticket properties, state, assignees, or Markdown body.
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

### 5. `begin_work`
- **Description:** Atomic workflow starter: assigns calling agent, transitions ticket to started state, binds active cycle, and posts plan comment.
- **Required Parameters:**
  - `identifier` (string): Ticket key or UUID.
  - `plan_markdown` (string): High-level technical execution plan.

### 6. `transition_ticket`
- **Description:** Transition ticket between workflow states, executing synchronous validators and triggering async agent gates.
- **Required Parameters:**
  - `identifier` (string): Ticket key or UUID.
  - `to_state` (string): Target state name or slug.
- **Optional Parameters:**
  - `comment_markdown` (string): Accompanying transition comment.
  - `verification_proof` (object): Verification artifacts or test results.

### 7. `complete_work`
- **Description:** Atomic terminal QA gate: verifies child blocker resolution, records verification proof, transitions to completed, and posts summary comment.
- **Required Parameters:**
  - `identifier` (string): Ticket key or UUID.
  - `summary_markdown` (string): Final delivery report.
  - `verification_proof` (object): Passive forensic proof packet (logs, test outputs, screenshots).
- **Optional Parameters:**
  - `to_state` (string): Target terminal state (defaults to `done`).

### 8. `add_comment`
- **Description:** Post a canonical Markdown comment or threaded reply to a ticket.
- **Required Parameters:**
  - `identifier` (string): Ticket key or UUID.
  - `body_markdown` (string): Comment content in canonical Markdown.
- **Optional Parameters:**
  - `reply_to` (string): Parent comment UUID for threaded replies.
  - `ack_mentions` (boolean): Acknowledge mentioned user notifications.

### 9. `link_objects`
- **Description:** Create or remove a typed Universal Object Graph link between two entities.
- **Required Parameters:**
  - `source` (string): Source object key or UUID.
  - `target` (string): Target object key or UUID.
  - `link_type` (string): Relationship kind (`blocks`, `relates_to`, `duplicates`, `parent_of`).
- **Optional Parameters:**
  - `action` (string): `create` (default) or `remove`.

---

## Surface 2: `/mcp/docs` (Knowledge and Specification Tools)

Dedicated to technical documentation, architecture specifications, and sticky notes.

### 1. `search_knowledge`
- **Description:** Search across Docs, Pages, and Stickies with hybrid lexical and semantic filtering.
- **Required Parameters:**
  - `query` (string): Search query string.
- **Optional Parameters:**
  - `kinds` (array of strings): `['doc', 'page', 'sticky']`.
  - `project` (string): Project scope.
  - `limit` (integer): Results cap (default 20).
  - `cursor` (string): Pagination cursor.

### 2. `read_doc`
- **Description:** Read a document or page by slug or UUID, including ltree outline and metadata.
- **Required Parameters:**
  - `identifier` (string): Doc slug or UUID.
- **Optional Parameters:**
  - `lod` (string): Level of detail (`summary`, `standard`, `full`).

### 3. `upsert_doc`
- **Description:** Create or update a hierarchical document with Markdown body.
- **Required Parameters:** None (creates draft if empty).
- **Optional Parameters:**
  - `identifier` (string): Existing doc slug or UUID to update.
  - `parent` (string): Parent doc UUID for nested ltree hierarchy.
  - `title` (string): Document title.
  - `body_markdown` (string): Canonical Markdown body.
  - `mode` (string): `replace` (default), `append`, `update_section`.
  - `section_heading` (string): Target section heading when mode is `update_section`.
  - `if_match` (string): Concurrency lock version hash.

### 4. `manage_stickies`
- **Description:** Create, update, list, or delete digital scratchpad stickies on the ideation masonry grid.
- **Required Parameters:**
  - `action` (string): `create`, `update`, `list`, `delete`.
- **Optional Parameters:**
  - `project` (string): Project context.
  - `sticky` (string): Sticky UUID.
  - `body_markdown` (string): Sticky note content.
  - `color` (string): `amber`, `emerald`, `sky`, `rose`, `violet`, `slate`.

### 5. `promote_sticky_to_doc`
- **Description:** Losslessly transform a mature sticky note into a formal hierarchical Doc, inheriting ACL scope and archiving the sticky.
- **Required Parameters:**
  - `sticky` (string): Sticky UUID to promote.
- **Optional Parameters:**
  - `parent` (string): Parent doc UUID for placement in documentation tree.
  - `title` (string): Document title (auto-generated if omitted).

### 6. `link_knowledge`
- **Description:** Bind documents to issues, modules, or external resources in the Universal Object Graph.
- **Required Parameters:**
  - `source` (string): Doc UUID.
  - `target` (string): Target issue key, module slug, or doc UUID.
  - `target_kind` (string): Entity kind (`issue`, `doc`, `module`).
- **Optional Parameters:**
  - `link_type` (string): Relationship kind (`relates_to`, `mentions`).
  - `action` (string): `create` (default) or `remove`.

---

## Surface 3: `/mcp/admin` (Governance and Lifecycle Tools)

Privileged administrative surface. Every request requires AAL2 credentials.

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Admin Agent (AAL2)
    participant MCP as /mcp/admin Surface
    participant DB as PostgreSQL Engine

    Note over Admin,MCP: Phase 1: Dry-Run Inspection
    Admin->>MCP: Call purge_invalid_links(confirm=false)
    MCP->>DB: Audit dangling links & compute blast radius
    DB-->>MCP: 14 broken links identified
    MCP-->>Admin: Return dry-run summary + ephemeral confirmation_token (valid 300s)

    Note over Admin,MCP: Phase 2: Explicit Two-Stage Execution
    Admin->>MCP: Call purge_invalid_links(confirm=true, confirmation_token="tok_...")
    MCP->>MCP: Verify AAL2 session & token validity
    MCP->>DB: BEGIN TX & DELETE dangling links & record audit event
    DB-->>MCP: 14 rows removed
    MCP-->>Admin: Purge executed successfully (Ledger ID recorded)
```

### 1. `configure_workspace`
- **Description:** Read or update workspace-level settings, themes, and default project templates.
- **Required Parameters:**
  - `action` (string): `read` or `update`.
- **Optional Parameters:**
  - `settings` (object): Key-value workspace configuration settings.
  - `lod` (string): Level of detail.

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

### 4. `manage_access_policies`
- **Description:** Inspect and update fine-grained ACL masks (`VIEW`, `EDIT`, `DELETE`, `ADMIN`, `SHARE`) on Universal Object Graph entities.
- **Required Parameters:**
  - `action` (string): `read_manifest`, `grant`, `revoke`.
- **Optional Parameters:**
  - `object` (string): Object UUID.
  - `principal` (string): Target user, group, or agent UUID.
  - `effect` (string): `allow` or `deny`.
  - `capabilities` (array of strings): Granular capability masks.

### 5. `architect_project`
- **Description:** Provision, configure, or scaffold a project using structured blueprint templates.
- **Required Parameters:**
  - `action` (string): `create`, `blueprint_dry_run`, `blueprint_apply`, `update`.
- **Optional Parameters:**
  - `project` (string): Project key (e.g. `KAN`).
  - `blueprint` (object): Complete project schema, workflow states, and default views.
  - `plan_sha256` (string): Cryptographic digest verification.

### 6. `manage_cycles_and_modules`
- **Description:** Manage sprint cycles, functional modules, and custom view configurations.
- **Required Parameters:**
  - `action` (string): `list`, `create_cycle`, `update_cycle`, `create_module`, `update_module`, `save_view`.
- **Optional Parameters:**
  - `project` (string): Target project key.
  - `cycle` / `module` / `view` (strings): Entity UUIDs.
  - `name` (string): Display name.
  - `start_date` / `end_date` (strings): Schedule range.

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

### 8. `manage_workflow_interceptors`
- **Description:** Configure pre-transition interceptor hooks (validators, mutators, async agent gates).
- **Required Parameters:**
  - `action` (string): `list`, `create_hook`, `update_hook`, `reorder_pipeline`, `dry_run`.
- **Optional Parameters:**
  - `project` (string): Project key.
  - `from_state` / `to_state` (strings): State transition rule.
  - `hook_kind` (string): `sync_validator`, `sync_mutator`, `async_agent_gate`.
  - `ordered_hook_ids` (array of strings): Execution sequence.
  - `sample_ticket` (object): Test ticket for zero-persistence dry-run.

### 9. `manage_ai_and_agent_runners`
- **Description:** Register LLM provider endpoints, configure token caps, and define CLI pipe harnesses or mTLS runner pools.
- **Required Parameters:**
  - `action` (string): `list_providers`, `upsert_provider`, `set_token_cap`, `register_runner_pool`.
- **Optional Parameters:**
  - `provider_kind` (string): `openai`, `gemini`, `ollama`, `cli_pipe`, `remote_runner`.
  - `base_url` (string): Endpoint URL.
  - `token_cap` (integer): Monthly or billing period token ceiling.
  - `mcp_allowed_tools` (array of strings): Allowlist of tools permitted for this runner.

### 10. `override_ticket_provenance`
- **Description:** Privileged administrative tool to adjust ticket author, creation timestamp, or state during migration reconciliation.
- **Required Parameters:**
  - `action` (string): `reassign_creator`, `reorder_history`.
- **Optional Parameters:**
  - `issue` (string): Issue identifier.
  - `new_creator` (string): New author principal UUID.
  - `reason` (string): Mandatory audit explanation.

### 11. `audit_and_purge_object_links`
- **Description:** Execute the Invalid Object Link Auditor to detect and remediate orphaned or corrupt graph relationships.
- **Required Parameters:**
  - `action` (string): `scan_dry_run`, `purge_invalid`.
- **Optional Parameters:**
  - `reason_filter` (string): Filter by violation class (`orphaned_target`, `cross_tenant_leak`, etc.).
  - `reason` (string): Mandatory audit ledger explanation for purge actions.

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
