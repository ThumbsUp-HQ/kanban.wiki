# [Informational] Role and Permission Matrix

This document defines the authoritative, fine-grained access control model across all 7 principal tiers in the 👍kanban platform.

The platform enforces Row-Level Security (FORCE RLS) at the PostgreSQL database layer, capability bitmasks with explicit DENY precedence, multi-factor AAL2 step-up authentication, and strict cryptographic scoping for agents and custom scripts.

---

## Legend

| Symbol | Status | Description |
| :---: | :--- | :--- |
| **●** | **Allowed by Role** | Operation is natively permitted by the principal tier without extra elevation. |
| **◐** | **Conditional** | Operation requires an explicit ACL share, matching token scope, project assignment, or fresh AAL2 step-up verification. |
| **○** | **Never Allowed** | Operation is strictly forbidden by policy and rejected by database RLS or API gatekeepers. |

---

## System Roles

👍kanban unifies human users, service accounts, and autonomous agents under 7 canonical principal tiers:

1. **Guest** (`WORKSPACE_GUEST` / `PROJECT_GUEST`): Ephemeral or external collaborator. Confined strictly to explicitly shared objects with zero ambient project or workspace visibility.
2. **Viewer** (`WORKSPACE_VIEWER` / `PROJECT_VIEWER`): Read-only stakeholder. Permitted to inspect unrestricted workspace or project assets, but cannot author or modify data.
3. **Member** (`WORKSPACE_MEMBER` / `PROJECT_MEMBER`): Standard day-to-day engineer or contributor. Can author and manage issues, docs, stickies, and views in assigned projects.
4. **Project Admin** (`PROJECT_ADMIN`): Lead for a specific project. Controls project configuration, workflow state transitions, WIP limits, project member bindings, and project trash.
5. **Workspace Admin** (`WORKSPACE_ADMIN`): Organization administrator. Governs workspace settings, groups, user provisioning, retention policy, and workspace trash studio.
6. **Server Admin** (`SERVER_ADMIN`): Root platform operator. Manages global server topology, multi-card authentication, air-gap flags, and cryptographic permanent purge.
7. **Scoped MCP Agent (Service Principal):** Autonomous or assisted agent accessing `/mcp/agent`, `/mcp/docs`, or `/mcp/admin` bound to an API key or OAuth 2.0 PKCE token.

---

## Workspace-Level Roles

Workspace roles govern tenancy defaults, administrative delegation, and cross-project visibility:

- **Workspace Admin:** Holds full administrative authority across all projects, custom fields, user groups, and workflows within the workspace. Enforces AAL2 step-up for user lifecycle mutations and trash restoration.
- **Workspace Member:** Baseline contributor role assigned to standard enterprise users. Can create and participate in projects where granted explicit project membership.
- **Workspace Viewer:** Auditing and stakeholder role with read-only visibility into workspace settings, public projects, and shared documentation.
- **Workspace Guest:** Restricted access tier for external contractors and vendors. Has no ambient visibility into workspace member lists or project catalogs; visibility is granted exclusively through direct resource ACL grants.

Role inheritance is strictly additive except where explicit DENY masks are applied. A user who is a Workspace Member can be elevated to Project Admin on specific projects without granting broader workspace administration privileges.

---

## Granular RBAC Policy Builder

The Granular RBAC Policy Builder (`/settings/workspace` -> **Roles & Permissions**) provides a narrative interface for authoring and managing custom role definitions with fine-grained capability sets.

![Custom RBAC Policy Builder](images/slice1-custom-rbac-policy-builder.png)

### Narrative Policy Configuration Header

The policy editor frames permission assignment as an intuitive narrative sentence:

> **"As a [ system admin | workspace admin | project admin ] I want [ ● role x ] ... to have access to"**

- **Tier Scope Selector:** Pins the target scope of the role being defined (`system admin`, `workspace admin`, or `project admin`). Built-in roles belonging to higher tiers are locked against modification by lower-tier administrators.
- **Role Selector & Creation Popover:** Allows administrators to select an existing custom role or click **Create Custom Role** to specify role name, slug, badge color, and description.
- **Tri-State Checkboxes:** Permissions are toggled across three states:
  - **Unchecked (○):** Inherits default permission behavior from lower tiers or defaults to Deny.
  - **Checked (●):** Explicitly grants the capability.
  - **Indeterminate / Deny:** Applies an explicit Deny mask that overrides all inherited permissions.

### Step-by-Step Guide: Building Custom RBAC Roles

1. **Open RBAC Studio:** Navigate to Workspace Settings and select **Roles & Permissions**.
2. **Select Scope Tier:** In the narrative sentence header, select the target administrative scope (e.g., `workspace admin`).
3. **Define Custom Role Identity:** Click the role pill, select **Create Custom Role**, and enter a descriptive **Role Name** (e.g., `Security Auditor`), lowercase alphanumeric **Slug** (e.g., `security-auditor`), and badge **Color** preset.
4. **Configure Workspace Tier:** Toggle capabilities for member management, audit inspection, and integration configuration.
5. **Configure Issue Tier:** Toggle capabilities for creating issues, transitioning workflow states, moving rank, linking, and managing item ACLs.
6. **Configure Field Tier:** Toggle read and edit capabilities for standard and custom fields.
7. **Save Policy:** Click **Save Changes**. The backend executes `POST /api/v1/admin/rbac/roles` or `PUT /api/v1/admin/rbac/roles/{role_id}`, validating caller AAL2 elevation and persisting the policy in `rbac_roles` and `rbac_role_permissions`.

---

## 30-Permission Granular Engine

👍kanban implements 30 granular permission keys across three distinct operational tiers:

### 1. Workspace Tier (8 Permissions)
- `workspace:create` - Provision new tenant workspaces.
- `workspace:edit_settings` - Modify workspace metadata, retention thresholds, and default roles.
- `workspace:manage_members` - Invite, deactivate, and remove workspace members.
- `workspace:manage_groups` - Create and manage principal groups and nested group hierarchies.
- `workspace:create_role` - Author custom RBAC roles and modify role permission bitmasks.
- `workspace:create_project` - Create new projects within the workspace.
- `workspace:manage_trash` - Inspect soft-deleted workspace objects and restore items.
- `workspace:manage_mcp_keys` - Mint, scope, and revoke MCP API tokens.

### 2. Issue Tier (10 Permissions)
- `issue:create` - Author new issues, tasks, and bugs.
- `issue:view` - Read issue details, history, and metadata.
- `issue:comment` - Post comments and replies on work items.
- `issue:transition` - Move issues between workflow states.
- `issue:move_rank` - Reorder issues within Kanban columns and backlogs.
- `issue:link` - Create typed object links between issues, stickies, and docs.
- `issue:copy` - Duplicate existing issues with selective metadata cloning.
- `issue:archive` - Archive completed or stale issues outside active board views.
- `issue:delete` - Soft-delete issues to the project trash bin.
- `issue:manage_acl` - Share items with specific principals or set explicit Deny entries.

### 3. Field Tier (12 Permissions)
- `field:title:view` / `field:title:edit` - Inspect and modify issue titles.
- `field:description:view` / `field:description:edit` - Inspect and author canonical markdown descriptions.
- `field:assignee:view` / `field:assignee:edit` - Inspect and change issue assignment.
- `field:priority:view` / `field:priority:edit` - Inspect and update issue priority tiers.
- `field:estimate:view` / `field:estimate:edit` - Inspect and update story point estimates.
- `field:custom:view` / `field:custom:edit` - Inspect and modify custom scripted and formula field values.

---

## Capability Bitmask and Deny Precedence

To guarantee high-performance authorization evaluation without recursive database queries, 👍kanban compiles permissions into an authoritative 8-bit integer bitmask:

```python
class Capability(IntFlag):
    NONE = 0
    VIEW = 1 << 0        # 1
    COMMENT = 1 << 1     # 2
    EDIT = 1 << 2        # 4
    TRANSITION = 1 << 3  # 8
    LINK = 1 << 4        # 16
    SHARE = 1 << 5       # 32
    ADMIN = 1 << 6       # 64
    DELETE = 1 << 7      # 128
    ALL = 0xFF           # 255
```

### Absolute DENY Precedence Rule

When computing effective access for a user or agent across inherited groups and direct ACLs:

$$\text{Effective Capability} = (\text{Inherited} \cup \text{Direct Allow}) \setminus \text{Direct Deny}$$

If any role, group, or explicit resource ACL specifies an explicit `DENY` mask for a capability, that capability is mathematically stripped (`allow & (~deny)`). An explicit `DENY` takes precedence over all administrative tiers below Server Administrator.

---

## Master Capability Matrix

| Operational Capability | Guest | Viewer | Member | Project Admin | Workspace Admin | Server Admin | Scoped MCP Agent |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Viewing Workspace-Public Objects** | ○ | ● | ● | ● | ● | ● | ◐ (1) |
| **Viewing Private Project Objects** | ◐ (2) | ◐ (2) | ◐ (2) | ● | ● | ● | ◐ (1, 2) |
| **Explicit ACL DENY Precedence** | ● (3) | ● (3) | ● (3) | ● (3) | ● (3) | ● (3) | ● (3) |
| **Authoring Issues, Stickies, and Docs** | ○ | ○ | ● | ● | ● | ● | ◐ (1) |
| **Editing and Versioning Pages** | ○ | ○ | ● | ● | ● | ● | ◐ (1) |
| **Managing Resource ACLs (Share / Revoke)** | ○ | ○ | ◐ (4) | ● | ● | ● | ◐ (1, 4) |
| **Project Studio and Workflow Management** | ○ | ○ | ○ | ● | ● | ● | ◐ (1) |
| **Custom Field and Script Definition** | ○ | ○ | ○ | ○ | ◐ (5) | ● | ◐ (1, 5) |
| **Soft-Trash Project Objects** | ○ | ○ | ◐ (6) | ● | ● | ● | ◐ (1, 6) |
| **Workspace Trash Studio Inspection** | ○ | ○ | ○ | ◐ (7) | ● (8) | ● (8) | ◐ (1, 8) |
| **Restoring Soft-Deleted Objects** | ○ | ○ | ○ | ◐ (7) | ● (8) | ● (8) | ◐ (1, 8) |
| **Workspace Retention Policy (7 to 365 Days)** | ○ | ○ | ○ | ○ | ● (8) | ● (8) | ○ |
| **Automated Multi-Object Sweep (trash_purge)** | ○ | ○ | ○ | ○ | ○ | ● (9) | ○ |
| **2-Stage Permanent Purge (Cryptographic)** | ○ | ○ | ○ | ○ | ○ | ● (8, 10) | ○ |
| **Local User Provisioning and Password Reset** | ○ | ○ | ○ | ○ | ● (8) | ● (8) | ○ |
| **Role Bindings and Group Hierarchy CRUD** | ○ | ○ | ○ | ◐ (11) | ● (8) | ● (8) | ○ |
| **Multi-Card Auth Studio and Passkey Config** | ○ | ○ | ○ | ○ | ○ | ● (8) | ○ |
| **Minting Scoped MCP API Keys** | ○ | ○ | ○ | ○ | ● (8) | ● (8) | ○ |
| **Immutable Audit Ledger (Inspection Only)** | ○ | ○ | ○ | ○ | ● (8) | ● (8) | ◐ (1) |
| **Tampering with Audit Ledger Records** | ○ | ○ | ○ | ○ | ○ | ○ (12) | ○ |

---

## Detailed Condition Notes

1. **Token Scope Restriction:** Scoped MCP Agents can only exercise capabilities explicitly included in their minted token scopes (`read:issues`, `write:issues`, `read:docs`, `write:docs`, `admin`, etc.). Unscoped tools are rejected with `403 FORBIDDEN`.
2. **Explicit Project Membership / ACL Share:** Guests and Viewers cannot see private project entities unless explicitly added to the project role bindings or granted a specific `ALLOW` entry in `resource_acl_entries`.
3. **Absolute DENY Precedence:** If an explicit `DENY` entry exists for a principal on an object (or inherited group), effective capability bitmasks collapse immediately (`allow & (~deny)`). Even Workspace Admins cannot view or manage objects guarded by an explicit `DENY`.
4. **Ownership Share Delegation:** Standard Members can only share objects they originally authored, provided project policy permits user-level ACL delegation.
5. **Admin Approval Gate:** Custom fields and scripts can only be defined by administrators. Executing a script with Workspace or Server token escalation requires cryptographic approval from an administrator of that tier.
6. **Author Deletion Scope:** Members may soft-delete their own drafts, comments, and unassigned stickies if granted DELETE capability mask. Project-wide item soft-deletion requires Project Admin.
7. **Project Scope Isolation:** Project Admins in the Trash Studio can only view and restore items belonging to projects where they hold explicit `PROJECT_ADMIN` authority.
8. **Fresh AAL2 Step-Up Requirement:** All administrative endpoints (`/api/v1/admin/*`, retention settings, user provisioning, trash operations, key minting) enforce `Depends(require_admin_aal2)`. The session must have verified MFA within the last 900 seconds (`aal2_verified_at <= 900s`).
9. **Daemon Background Job Authority:** The trash purge runner executes with dedicated system worker identity and sweeps expired entities strictly past their per-workspace `trash_retention_days` threshold.
10. **2-Stage Destructive Confirmation:** Permanent purge is exclusively gated to `SERVER_ADMIN` + fresh AAL2. It requires `POST /api/v1/admin/destructive:request` to compute blast radius and mint an ephemeral HMAC `confirmation_token` + `blast_hash`, followed by `POST /api/v1/admin/destructive:execute` with a mandatory human reason (10 to 500 characters).
11. **Project-Level Role Delegation:** Project Admins may manage role bindings within their designated project only. They cannot elevate users to Workspace Admin or Server Admin.
12. **Cryptographic Immutability:** Audit ledger tables (`activity_ledger`) have no `UPDATE` or `DELETE` grants for any database role (including `kanban_app` and `kanban_migrator`). Database triggers prevent tampering.

---

## Architectural Security Invariants

- **Hostile Wire Invariant:** Every input is validated with strict Pydantic schemas and UTF-8 surrogate checks. Cleartext transmission of tokens is prohibited.
- **Walled Component Garden:** Row-Level Security (`FORCE ROW LEVEL SECURITY`) is always active on all database sessions. Dropping session authorization to unprivileged users is mandatory in application flows.
- **Volatile State Sanitization:** Ephemeral tokens and secrets exist only in memory during execution and are erased immediately after verification.
- **Supply Chain Paranoia:** Zero external cloud runtime dependencies for core authentication, authorization, or search.
