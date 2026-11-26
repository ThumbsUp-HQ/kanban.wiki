# [Architectural] Universal Object Graph and Invalid Link Auditor

## Overview

Traditional project management databases rely on fragmented, ad-hoc foreign keys connecting tickets, documents, and attachments. This fragmented design leads to dangling pointers, orphaned files, accidental cross-tenant data leaks, and broken graph traversals when objects are archived or deleted.

👍kanban resolves this through the **Universal Object Graph (UOG)**. Every major entity in the system inherits from a unified object spine, and all relationships are represented as typed, bidirectional, and audited graph links.

---

## The Unified Object Spine Architecture

The Universal Object Graph defines 9 first-class entity kinds (`database/models/spine.py`):

```mermaid
flowchart TD
    Spine["Universal Object Spine<br/>- id: UUIDv7 (time-ordered monotonic)<br/>- entity_kind: Enum (9 kinds)<br/>- workspace_id: UUID (mandatory tenant boundary)<br/>- access_control_list & timestamps"]
    
    Spine --> Issue["ISSUE"]
    Spine --> Doc["DOC"]
    Spine --> Sticky["STICKY"]
    Spine --> Cycle["CYCLE"]
    Spine --> Module["MODULE"]
    Spine --> View["VIEW"]
    Spine --> Page["PAGE"]
    Spine --> Project["PROJECT"]
    Spine --> Workspace["WORKSPACE"]
```

![Link Graph Popover and Dependency Visualization](images/19-link-graph-popover.png)

### Key Spine Invariants
1. **Monotonic UUIDv7 Identifiers:** All objects use UUIDv7 keys, providing temporal sorting, index locality, and sub-millisecond insert performance in PostgreSQL.
2. **Mandatory Tenant Boundary:** Every spine record requires a `workspace_id`. Cross-workspace objects cannot exist in the spine.
3. **Canonical UTF-8 Markdown Content:** Textual representations store normalized Markdown exclusively.

---

## The 13 Typed Object Relationships

All inter-object relationships are stored in the centralized `object_links` table with strict referential typing:

| Link Kind | Inbound Complement | Permitted Entity Pairs | Semantic Meaning |
| :--- | :--- | :--- | :--- |
| **`BLOCKS`** | `BLOCKED_BY` | `ISSUE` -> `ISSUE` | Dependency blocker preventing completion. |
| **`BLOCKED_BY`** | `BLOCKS` | `ISSUE` -> `ISSUE` | Dependent item waiting on prerequisite. |
| **`RELATES_TO`** | `RELATES_TO` | Any -> Any | Non-blocking topical association. |
| **`DUPLICATES`** | `DUPLICATED_BY` | `ISSUE` -> `ISSUE` | Identifies redundant work items. |
| **`DUPLICATED_BY`**| `DUPLICATES` | `ISSUE` -> `ISSUE` | Original issue retained for resolution. |
| **`PARENT_OF`** | `CHILD_OF` | `ISSUE` -> `ISSUE`, `DOC` -> `DOC` | Hierarchical parent-child composition. |
| **`CHILD_OF`** | `PARENT_OF` | `ISSUE` -> `ISSUE`, `DOC` -> `DOC` | Sub-task or child page relationship. |
| **`PROMOTED_TO`** | `PROMOTED_FROM`| `STICKY` -> `DOC` | Captures origin of promoted documentation. |
| **`PROMOTED_FROM`**| `PROMOTED_TO` | `DOC` -> `STICKY` | Points back to source ideation sticky. |
| **`MENTIONS`** | `REFERENCED_IN`| `ISSUE`/`DOC` -> Any | Inline `@mention` or object tag reference. |
| **`REFERENCED_IN`**| `MENTIONS` | Any -> `ISSUE`/`DOC` | Backlink tracking mention occurrences. |
| **`ATTACHED_TO`** | `DERIVED_FROM` | Media -> `ISSUE`/`DOC` | Asset or diagram attachment. |
| **`DERIVED_FROM`** | `ATTACHED_TO` | `ISSUE`/`DOC` -> Media | Traceability to original media asset. |

---

## Invalid Object Link Auditor and Purger

In active development environments, soft deletes, project migrations, and permission adjustments can produce invalid relationships. Rather than allowing broken links to silently corrupt views or leak references, 👍kanban runs an automated **Invalid Object Link Auditor** (`database/auditor/`).

### The 7-Class Invalid Link Detection Matrix

The auditor continuously scans the `object_links` table, categorizing anomalies into 7 strict `InvalidLinkReason` violation classes:

```mermaid
flowchart LR
    Scan["Auditor Background Worker"] --> Check{"Analyze object_links"}
    Check --> C1["1. DANGLING_SOURCE"]
    Check --> C2["2. DANGLING_TARGET"]
    Check --> C3["3. SOFT_DELETED_ENDPOINT"]
    Check --> C4["4. ARCHIVED_POLICY_VIOLATION"]
    Check --> C5["5. TYPE_MATRIX_VIOLATION"]
    Check --> C6["6. CROSS_WORKSPACE_LEAK"]
    Check --> C7["7. PERMISSION_SEVERED"]
    
    C1 --> Remediate["Remediation Action"]
    C2 --> Remediate
    C3 --> Remediate
    C4 --> Remediate
    C5 --> Remediate
    C6 --> Remediate
    C7 --> Remediate
    
    Remediate --> ScanRep["POST /api/v1/admin/object-links:audit"]
    Remediate --> PurgeRep["POST /api/v1/admin/object-links:purge"]
```

1. **`DANGLING_SOURCE`:** The source object ID does not exist in the active universal object spine.
2. **`DANGLING_TARGET`:** The target object ID does not exist or has been hard-deleted.
3. **`SOFT_DELETED_ENDPOINT`:** One or both endpoints reference an object soft-deleted beyond the retention window.
4. **`ARCHIVED_POLICY_VIOLATION`:** The link connects an active entity to an archived entity in violation of project archiving policy.
5. **`TYPE_MATRIX_VIOLATION`:** The relation violates the registered link type matrix allowlist.
6. **`CROSS_WORKSPACE_LEAK`:** The source and target objects belong to different workspaces, violating multi-tenant isolation.
7. **`PERMISSION_SEVERED`:** The link endpoints span access boundaries where caller or entity permissions have been severed.

### Audited Purging and Two-Stage Remediation

Platform administrators can inspect and remediate graph health through administrative APIs and the visual studio at `/admin/link-auditor`:
- **Audit Scan:** `POST /api/v1/admin/object-links:audit` traverses `object_links` and returns summary counts by invalidity reason.
- **Audited Purge:** `POST /api/v1/admin/object-links:purge` accepts `audit_ids` (1 to 200 UUIDs) and mandatory `reason` (10 to 500 characters), returning `purged_count` and emitting immutable `INVALID_OBJECT_LINK_PURGED` events in the hash-chained `activity_records` ledger.

```bash
# Run link audit integrity scan via REST API
curl -X POST https://kanban.example.com/api/v1/admin/object-links:audit \
  -H "Authorization: Bearer <ADMIN_TOKEN>"

# Execute audited purge of corrupted links with mandatory reason (>=10 chars)
curl -X POST https://kanban.example.com/api/v1/admin/object-links:purge \
  -H "Authorization: Bearer <ADMIN_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"audit_ids": ["0192e4a1-0000-7000-8000-000000000001"], "reason": "Monthly maintenance cycle"}'
```

All purged links are written to the immutable `audit_ledger` with the operator ID, timestamp, and the exact violation class, ensuring forensic traceability.

![Delete Blast Radius Warning Modal](images/20-delete-blast-radius.png)

---

## Admin Link Auditor Studio (`/admin/link-auditor`)

While CLI commands provide automated pipeline hooks, workspace and server administrators have access to a full forensic UI studio at `/admin/link-auditor`.

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Workspace / Server Admin (AAL2)
    participant Studio as Link Auditor Studio (/admin/link-auditor)
    participant Drawer as Inspect Link Drawer
    participant Modal as 2-Stage Purge Modal
    participant Engine as Auditor Engine & DB

    Admin->>Studio: Navigate to /admin/link-auditor
    Studio->>Engine: Run Integrity Scan across object_links
    Engine-->>Studio: Return breakdown counts & keyset-paginated invalid links
    Admin->>Studio: Click "Inspect" on flagged link
    Studio->>Drawer: Open Inspect Link Drawer (source, target, violation rationale)
    Admin->>Studio: Click "Purge Selected Links"
    Studio->>Modal: Open 2-Stage Purge Confirmation Modal
    Modal->>Admin: Require typed confirmation & reason
    Admin->>Modal: Submit cryptographic confirmation
    Modal->>Engine: Atomic DELETE invalid links & INSERT audit_ledger
    Engine-->>Studio: Links purged: real-time table update
```

![Invalid Object Link Auditor Studio](images/46-admin-link-auditor.png)

### 1. Seven-Class Breakdown Cards
The top of the studio displays real-time counts across the 7 anomaly classes:
- **Dangling Source:** Source entity does not exist in the universal object graph.
- **Dangling Target:** Target entity does not exist or has been permanently removed.
- **Soft-Deleted Endpoint:** Endpoint entity is marked soft-deleted while link remains active.
- **Archived Policy Violation:** Link connects an active entity to an archived entity in violation of project archiving policy.
- **Cross-Workspace Leak:** Link crosses workspace boundaries without multi-tenant grant.
- **Type Matrix Violation:** Link connects object kinds prohibited by the universal type matrix.
- **Permission Severed:** Access boundary severed between linked entities.

### 2. Inspect Link Drawer
Clicking **Inspect** on any flagged row opens a detailed forensic drawer displaying full endpoint metadata, entity timestamps, link creation provenance, and specific violation details:

![Inspect Link Drawer](images/47-admin-link-auditor-inspect-drawer.png)

### 3. Audited Purge Modal
To prevent accidental data loss, purging invalid links requires two-stage administrative confirmation:
- Displays exact count of affected links and affected entity keys.
- Requires entering an explicit audit reason that is permanently recorded in the ledger.
- Executes atomically inside a PostgreSQL transaction, recording SHA-256 hash-chained entries in `audit_ledger`.

![Audited Purge Modal](images/48-admin-link-auditor-purge-modal.png)

---

## PostgreSQL Issue Copy and Subtree Graph Synthesis

Cloning work items, hierarchical sub-tasks, and attachments is governed by an atomic, security-definer PostgreSQL and service layer workflow (`kanban/services/issue_copy.py` and `p3_08_issue_copy.up.sql`):

1. **Authorization Gate:**
   - Requires `Capability.VIEW` (0x01) on the source issue and `Capability.EDIT` (0x04) on the target project. Missing permissions fail closed with 404 or 403.
2. **Subtree Traversal and Fail-Closed Pruning:**
   - Invokes `issues_get_copy_subtrees(p_root_id uuid)` (`SECURITY DEFINER`, `ltree` depth `<= 6`).
   - Evaluates caller capability on each descendant node (`app_has_object_capability(r.id, 1)`).
   - If an intermediate or leaf sub-issue lacks `VIEW` permission, the function prunes that node and its descendants fail-closed, aggregating pruned counts into `skipped.restricted_sub_issues` without leaking unauthorized metadata.
3. **Safety Caps:**
   - Enforces `MAX_READABLE_ISSUES_LIMIT = 200` to prevent unbounded memory allocation and database timeouts during tree replication.
4. **Agent-Safe Sequence Allocation:**
   - Calls `allocate_issue_sequences(p_project_id, p_count, false)` (`p4_24_agent_safe_sequences.up.sql`) to allocate contiguous sequence numbers atomically.
   - Any skipped sequences are recorded with an immutable `SEQUENCE_SKIPPED` ledger event.
5. **Atomic Savepoint Registration:**
   - Executes inside an atomic nested transaction (`session.begin_nested()`).
   - Cloned issues and sub-issues invoke `register_object(CAST('issue' AS object_kind), ...)` to bind spine records.
   - Copies attachments when requested (`include_attachments=true`), links relates-to edges (`link_as_relates_to=true`), and emits `ISSUE_CREATED` and `ISSUE_COPIED` activity records.


---

## State Deletion and Dependency Remapping

<a id="state-deletion"></a>

Deleting a workflow state or label carries significant blast radius across active tickets, automation pipelines, and filtered dashboards. Rather than allowing cascade deletions to orphan references or create dangling graph edges, the platform enforces atomic pre-delete reverse-auditing and safe dependency remapping via the Pre-Delete Reverse-Audit Modal (`DeleteAuditModal`, `KB-P3-AUDIT-23`).

### 1. Pre-Delete Reverse-Audit Inspection

Before deletion can be authorized, the administrative client requests an audit impact evaluation from `/api/v1/projects/:key/states/:id/audit-impact`. The auditor calculates the exact blast radius:

- **Active Issues:** Count and sample keys of all active work items assigned to the target state.
- **Automation Hooks:** Inspection of workflow automation hooks referencing the target state as either source (`from_state_id`) or destination (`to_state_id`), distinguishing enabled from disabled hooks.
- **In-Flight Executions:** Active transitions executing in the background runtime.
- **Historical Executions:** Past execution records requiring referential preservation.
- **Saved Views:** Project and user filter views referencing the state in query criteria.

### 2. Non-Bypassable Hard Deletion Blocks

Deletion is strictly blocked under three safety invariants:
- **`DEFAULT_STATE`:** The state is configured as the default intake state for new issues in the project. Another state must be designated as default prior to deletion.
- **`LAST_STATE_IN_GROUP`:** The state is the sole member of its workflow group (e.g. `backlog`, `unstarted`, `started`, `completed`, `cancelled`). Deleting it would leave the group unpopulated.
- **`TRANSITION_IN_FLIGHT`:** Background workflow transition helpers or AI agent gates are currently executing against issues in this state. Deletion is deferred until pending jobs complete.

### 3. Dependency Remapping Rules

When dependencies exist, deletion requires explicit remapping to an eligible target replacement state:
- **Issue Reassignment:** All issues currently in the target state are atomically reassigned to the chosen replacement state within the same project. If issues exist, selecting a replacement state is mandatory.
- **Filter Saved Views:** Queries and saved filter configurations referencing the deleted state are inspected, ensuring dashboards and project boards do not encounter broken query predicates.
- **Workflow Hook Migration:** Administrators can toggle the `Migrate workflow automation hooks` option (`migrate_hooks: true`). When enabled, inbound and outbound hook transition rules are remapped to the replacement state. If unmigrated, active hooks must be reassigned or disabled before state deletion can proceed.
- **Audited Ledger Trail:** The state deletion and all accompanying reassignments execute inside an atomic PostgreSQL transaction, emitting structured activity records to the immutable audit ledger.
