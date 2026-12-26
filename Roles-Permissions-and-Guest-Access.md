# Roles, Team Permissions, and Guest Access

Invite external clients, read-only stakeholders, and AI coding agents into specific projects or individual tickets without exposing private boards or your company user directory. Customize 30 granular permissions with a plain-English role builder, inspect exactly who can view or edit any ticket in one click, and rely on PostgreSQL database isolation so an application bug can never leak data across teams.

---

## System Roles

👍kanban assigns every human user, service account, and AI coding agent to one of seven clear roles:

1. **Guest (`WORKSPACE_GUEST` / `PROJECT_GUEST`):** External contractor or client. Sees **only** the specific projects or items explicitly shared with them, with zero visibility into private boards or the workspace member directory.
2. **Viewer (`WORKSPACE_VIEWER` / `PROJECT_VIEWER`):** Read-only stakeholder. Can browse workspace-public or assigned projects, boards, and docs without creating or editing items.
3. **Member (`WORKSPACE_MEMBER` / `PROJECT_MEMBER`):** Day-to-day engineer or contributor. Creates, edits, comments on, and transitions tickets, stickies, and docs in assigned projects.
4. **Project Admin (`PROJECT_ADMIN`):** Project lead. Manages workflow columns, WIP limits, project member access, custom fields, and project trash.
5. **Workspace Admin (`WORKSPACE_ADMIN`):** Organization admin. Manages workspace policies, nested user groups, custom roles, retention rules, and workspace trash.
6. **Server Admin (`SERVER_ADMIN`):** Infrastructure operator. Manages global SSO/LDAP cards, encrypted backups, air-gap flags, and irreversible permanent purges.
7. **Scoped MCP Agent (Service Principal):** Coding agent or CI bot calling `/mcp/agent`, `/mcp/docs`, or `/mcp/admin` using a token restricted to explicit projects, scopes, and capability ceilings.

![Project Members and Access Control List Settings](images/56-project-members-access-acl.png)

---

## Workspace-Level Roles

Workspace roles set a user's baseline access across the organization:

- **Workspace Admin:** Full organization control over settings, user provisioning, nested groups, custom RBAC roles, and trash retention (protected by 15-minute AAL2 2FA).
- **Workspace Member:** Standard team contributor who can collaborate in workspace-public projects and any private project they are invited to.
- **Workspace Viewer:** Read-only auditor or stakeholder across workspace-public projects and docs.
- **Workspace Guest:** Strictly sandboxed collaborator. Guests cannot browse the workspace member list or discover unshared projects; access is granted solely via explicit project or resource shares.

Permissions combine additively across teams and groups unless an explicit **DENY** override is set. A Workspace Member can also be promoted to Project Admin on one project without gaining admin power over the rest of the organization.

![Workspace Nested Groups and Group Hierarchy Management](images/slice5-workspace-settings-groups-nested-desktop-1440x900-light.png)

---

## Live "Who Can See This?" Inspector

Never guess whether a contractor, teammate, or AI agent can read a sensitive ticket. Click the shield/access indicator on any ticket, doc, or sticky to open the live **Effective Access** inspector (`AccessInspectorPopover`), showing direct users, nested groups, active AI agents, and any explicit `DENY` blocks in one view.

![Live Effective Access Inspector Showing Users, Groups, Agents, and Explicit DENY Overrides](images/17-access-visibility-inspector.png)

When a user lacks permission to view a workspace setting or private resource, 👍kanban fails closed without revealing whether the private object even exists, returning a timing-normalized `Not found or no access` response.

![Standard User Failing Closed with Not Found or No Access on Admin Workspace Settings](images/69-standard-user-negative-rbac.png)

---

## Granular RBAC Policy Builder

Create custom roles tailored to QA leads, security auditors, or release managers inside **Workspace Settings -> Roles & Permissions** without touching config files.

![Granular RBAC Policy Builder in Workspace Settings](images/slice1-custom-rbac-policy-builder.png)

### Narrative Policy Configuration Header

The editor frames permissions as a plain-English sentence:

> **"As a [ system admin | workspace admin | project admin ] I want [ *create new* ] ... to have access to"**

- **Tier Scope Selector:** Choose whether the custom role applies at `system admin`, `workspace admin`, or `project admin` scope. Lower-tier admins cannot edit roles owned by higher tiers.
- **Role Selector & Creation Popover:** Pick an existing role or click `*create new*` to name a custom role, slug, badge color, and description.
- **Tri-State Checkboxes:**
  - **Unchecked (`○`):** Not granted for any selected role.
  - **Checked (`●`):** Granted across all selected roles.
  - **Indeterminate (`-`):** Granted in some selected roles but not others (clicking grants it across all selected roles; this is partial coverage, not an explicit DENY).

### Step-by-Step Guide: Building Custom RBAC Roles

1. Open **Workspace Settings** (`/workspaces/<slug>/settings`) and click **Roles & Permissions**.
2. Choose the target tier scope in the narrative header (for example, `workspace admin` or `project admin`).
3. Click `*create new*` and enter a **Role Name** (e.g., `Security Auditor`), **Slug** (`security-auditor`), and badge **Color**.
4. Check the exact permissions needed across the **Workspace**, **Issue**, and **Field** sections (or click **Read-Only** / **Select All** shortcuts).
5. Changes save automatically to PostgreSQL (`PUT /api/v1/admin/rbac/roles/permissions:batch` or `PUT /api/v1/admin/rbac/roles/{role_id}/permissions`) after validating your active AAL2 admin session.

---

## 30-Permission Granular Engine

👍kanban evaluates 30 fine-grained permissions organized across three tiers:

### 1. Workspace Tier (8 Permissions)
- `workspace:create` (**Create Workspaces**) - Create new tenant workspaces.
- `workspace:edit_settings` (**Edit Settings**) - Update workspace policies, retention windows, and default visibility.
- `workspace:manage_members` (**Manage Members**) - Invite, update, and deactivate workspace members.
- `workspace:create_role` (**Manage Roles**, alias `workspace:manage_roles`) - Create and edit custom RBAC roles.
- `workspace:manage_mcp_keys` (**Manage Integrations**, alias `workspace:manage_integrations`) - Mint, scope, and revoke MCP API keys.
- `workspace:audit_logs` (**View Audit Logs**) - Inspect immutable workspace audit records.
- `workspace:export_data` (**Export Data**) - Export workspace and project archives.
- `workspace:manage_trash` (**Purge Trash**, alias `workspace:purge_trash`) - Inspect and permanently purge soft-deleted items.

### 2. Issue Tier (10 Permissions)
- `issue:create` (**Create Issues**) - Create new tickets, tasks, and bugs.
- `issue:view` (**View Issues**) - Read ticket details, comments, and history.
- `issue:comment` (**Comment on Issues**) - Post comments and replies.
- `issue:transition` (**Transition States**) - Move tickets between workflow columns.
- `issue:move_rank` (**Re-order / Move Rank**) - Reorder cards on boards and backlogs.
- `issue:copy` (**Copy Issues**) - Duplicate tickets with selected metadata.
- `issue:link` (**Link Objects**) - Link tickets, stickies, and docs together.
- `issue:archive` (**Archive Issues**) - Move completed or stale tickets to the archive.
- `issue:delete` (**Delete Issues**) - Move tickets to the project trash bin.
- `issue:manage_acl` (**Subscribe to Issues**, alias `issue:subscribe`) - Share items with specific principals or manage item-level ACLs.

### 3. Field Tier (12 Permissions)
- `field:modify_summary` - Edit ticket title.
- `field:modify_description` - Edit ticket Markdown description.
- `field:modify_state` - Change workflow state.
- `field:modify_priority` - Change priority (`urgent`, `high`, `medium`, `low`).
- `field:modify_assignees` - Assign or unassign people and agents.
- `field:modify_labels` - Add or remove labels.
- `field:modify_dates` - Change start and due dates.
- `field:modify_cycle` - Assign or remove sprint cycles.
- `field:modify_modules` (UI: `field:modify_module`) - Assign or remove modules.
- `field:modify_parent` - Set or change parent-child epic links.
- `field:modify_custom_fields` - View and edit custom field values.
- `field:attach_files` - Upload and remove file attachments.

---

## Master Capability Matrix

| Symbol | Status | Meaning |
| :---: | :--- | :--- |
| **●** | **Allowed by Role** | Permitted natively for this role without extra sharing grants. |
| **◐** | **Conditional** | Requires an explicit share/ACL, matching token scope, ownership, or fresh AAL2 2FA. |
| **○** | **Never Allowed** | Strictly blocked by API guards and PostgreSQL Row-Level Security. |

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

![Safe Two-Stage Delete Blast-Radius Modal Showing Impacted Sub-Issues and Links](images/20-delete-blast-radius.png)

### Detailed Condition Notes

1. **Token Scope Restriction:** Scoped MCP Agents can only perform actions covered by their minted token scopes (`agent:read`, `agent:write`, `docs:read`, `docs:write`, etc.) and capability ceiling. Out-of-scope calls return `403 FORBIDDEN`.
2. **Explicit Project Membership / ACL Share:** Guests and Viewers cannot access private projects unless explicitly added to project bindings or granted an `ALLOW` entry in `resource_acl_entries`.
3. **Absolute DENY Precedence:** Any explicit `DENY` entry on an object or inherited group overrides `ALLOW` grants (`allow & (~deny)`) for every role below Server Admin.
4. **Ownership Share Delegation:** Standard Members can share items they authored when project policy allows member-level sharing.
5. **Admin Approval Gate:** Only administrators can define custom fields or scripts. Escalating a script from Project scope to Workspace or Server scope requires fresh AAL2 approval from an administrator of that tier.
6. **Author Deletion Scope:** Members may soft-delete their own drafts, comments, and unassigned stickies when granted `DELETE`. Moving shared project work items to Trash triggers blast-radius confirmation.
7. **Project Scope Isolation:** Project Admins can view and restore trashed items strictly within projects where they hold `PROJECT_ADMIN`.
8. **Fresh AAL2 Step-Up Requirement:** All `/api/v1/admin/*` routes enforce `Depends(require_admin_aal2)` within a 900-second (15-minute) MFA verification window.
9. **Background Retention Sweep:** The `trash_purge` worker removes expired items only after their workspace `trash_retention_days` window lapses.
10. **2-Stage Permanent Purge:** Permanent destruction is restricted to `SERVER_ADMIN` with fresh AAL2, requiring `POST /api/v1/admin/destructive:request` (minting an HMAC `confirmation_token` and `blast_hash`) followed by `POST /api/v1/admin/destructive:execute` with a 10-to-500-character reason.
11. **Project-Level Role Delegation:** Project Admins manage role bindings only within their own project and cannot promote users to Workspace Admin or Server Admin.
12. **Cryptographic Immutability:** `activity_records` and `activity_chain_heads` tables grant zero `UPDATE` or `DELETE` privileges to any database role, including `kanban_app` and `kanban_migrator`.

---

## Under the Hood: Database-Enforced Isolation

### Capability Bitmask and Deny Precedence

To evaluate permissions in microseconds without expensive recursive joins, 👍kanban compiles effective access into an 8-bit integer bitmask:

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

Effective permissions are always computed as:

```text
Effective Capability = (Inherited Allow | Direct Allow) & (~Direct Deny)
```

If any direct or inherited ACL carries a `DENY` bit, that capability is stripped immediately regardless of group membership.

### Architectural Security Invariants

- **Database-Enforced Row-Level Security (`FORCE ROW LEVEL SECURITY`):** Every application query runs inside PostgreSQL as `kanban_app` (`NOBYPASSRLS`) with `FORCE ROW LEVEL SECURITY` active on every table. Even if an API endpoint forgot a `WHERE` filter, PostgreSQL returns zero rows outside the caller's tenant and ACL scope.
- **Hostile Input Validation:** All incoming fields undergo strict Pydantic schema validation and UTF-16 lone-surrogate checks (`INVALID_UTF8_SURROGATE`) prior to storage.
- **Volatile State Sanitization:** Ephemeral confirmation tokens and setup secrets live in memory or tmpfs only and are invalidated immediately after use.
- **Zero SaaS Runtime Dependencies:** All authentication, authorization, and search enforcement runs locally inside your own container and PostgreSQL instance.
