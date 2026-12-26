# How Connected Tickets, Docs, and Link Auditing Work

Fragmented foreign keys across tickets, documents, and sprints break silently whenever items are deleted, archived, or moved between projects. 👍kanban stores every entity on a unified UUIDv7 object spine with 16 typed, workspace-scoped relationships and an automated Link Auditor that detects, inspects, and purges broken edges with full forensic audit trails.

---

## Overview

Traditional project trackers rely on ad-hoc join tables connecting tickets, documents, and attachments, leading to dangling pointers, orphaned files, and accidental cross-workspace leaks. 👍kanban solves this with the **Universal Object Graph (UOG)**: every major entity inherits from a unified object spine, and every relationship is stored as a typed, bidirectional, audited graph edge.

---

## The Unified Object Spine Architecture

The Universal Object Graph defines 10 canonical object kinds (`ObjectKind` in `database/models/base.py`: `ISSUE`, `STICKY`, `DOC`, `USER`, `PROJECT`, `CYCLE`, `MODULE`, `VIEW`, `PAGE`, `SCM_ARTIFACT`) anchored to the object spine (`database/models/spine.py`):

```mermaid
flowchart TD
    Spine["Universal Object Spine - UUIDv7, entity_kind (10 ObjectKind values), workspace_id, ACLs"]
    
    Spine --> Issue["ISSUE"]
    Spine --> Doc["DOC"]
    Spine --> Sticky["STICKY"]
    Spine --> Cycle["CYCLE"]
    Spine --> Module["MODULE"]
    Spine --> View["VIEW"]
    Spine --> Page["PAGE"]
    Spine --> Project["PROJECT"]
    Spine --> User["USER"]
    Spine --> ScmArtifact["SCM_ARTIFACT"]
```

![Object Graph popover on KAN-1 showing outbound BLOCKS link and one-click link copying](images/19-link-graph-popover.png)

### Key Spine Invariants
1. **Monotonic UUIDv7 Identifiers:** All objects use UUIDv7 keys, delivering temporal ordering, B-tree index locality, and fast insert throughput in PostgreSQL.
2. **Mandatory Tenant Boundary:** Every spine row requires a `workspace_id`. Cross-workspace objects cannot exist in the spine.
3. **Canonical UTF-8 Markdown Content:** Textual fields store normalized Markdown exclusively.

---

## The 16 Typed Object Relationships

All inter-object edges live in the centralized `object_links` table typed by the canonical `LinkKind` enum (`database/models/base.py`), covering dependency, hierarchy, planning, knowledge promotion, and SCM traceability relationships:

| `LinkKind` Value | Inbound / Inverse | Typical Entity Pairs | Semantic Meaning |
| :--- | :--- | :--- | :--- |
| **`BLOCKS`** | `BLOCKED_BY` | `ISSUE` -> `ISSUE` | Dependency blocker preventing completion. |
| **`BLOCKED_BY`** | `BLOCKS` | `ISSUE` -> `ISSUE` | Dependent item waiting on prerequisite. |
| **`RELATES_TO`** | `RELATES_TO` | Any -> Any | Non-blocking topical association. |
| **`DUPLICATES`** | `DUPLICATES` | `ISSUE` -> `ISSUE` | Identifies redundant work items. |
| **`PARENT_OF`** | Parent/child hierarchy | `ISSUE` -> `ISSUE`, `DOC` -> `DOC` | Hierarchical parent-child composition. |
| **`ASSIGNED_TO`** | Assignee edge | `ISSUE` -> `USER` | Links work item to assigned human or service principal. |
| **`IN_CYCLE`** | Cycle membership | `ISSUE` -> `CYCLE` | Associates a work item with a time-boxed sprint cycle. |
| **`IN_MODULE`** | Module membership | `ISSUE` -> `MODULE` | Groups work items into a functional milestone module. |
| **`PROMOTED_TO_DOC`** | `DERIVED_FROM_STICKY` | `STICKY` -> `DOC` | Captures forward promotion from ideation sticky to structured doc. |
| **`VERIFIED_BY_DOC`** | Verification reference | `ISSUE` -> `DOC` | Links an issue to verification documentation. |
| **`DERIVED_FROM_STICKY`** | `PROMOTED_TO_DOC` | `DOC` -> `STICKY` | Points back to source ideation sticky. |
| **`EMBEDS_OBJECT`** | Embedded reference | `DOC`/`ISSUE` -> Any | Tracks embedded UOG object citations. |
| **`GOVERNED_BY_VIEW`** | View governance | `PROJECT`/`ISSUE` -> `VIEW` | Associates saved views and filter governance edges. |
| **`IMPLEMENTED_IN_PR`** | SCM PR provenance | `ISSUE` -> `SCM_ARTIFACT` | Connects a ticket to its implementing pull request. |
| **`REFERENCED_BY_COMMIT`** | SCM commit provenance | `ISSUE` -> `SCM_ARTIFACT` | Tracks commit references citing a ticket key. |
| **`TRACKED_ON_BRANCH`** | SCM branch provenance | `ISSUE` -> `SCM_ARTIFACT` | Links a ticket to its active Git development branch. |

---

## Invalid Object Link Auditor and Purger

Soft deletes, project migrations, and permission changes can leave stale or policy-violating edges over time. Instead of silently dropping links or exposing restricted titles, 👍kanban runs an automated **Invalid Object Link Auditor** (`database/auditor/`).

### The 7-Class Invalid Link Detection Matrix

The auditor scans `object_links` and classifies defects into 7 `InvalidLinkReason` categories:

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
6. **`CROSS_WORKSPACE_LEAK`:** Source and target objects belong to different workspaces, violating multi-tenant isolation.
7. **`PERMISSION_SEVERED`:** Link endpoints span access boundaries where caller or entity permissions were severed.

### Audited Purging and Two-Stage Remediation

Administrators inspect and clean graph defects through AAL2-protected APIs and the visual studio at `/admin/link-auditor`:
- **Audit Scan:** `POST /api/v1/admin/object-links:audit` traverses `object_links` and returns breakdown counts by invalidity reason.
- **Audited Purge:** `POST /api/v1/admin/object-links:purge` accepts `audit_ids` (`1` to `200` UUIDs) and a mandatory `reason` (`10` to `500` characters), returning `purged_count` and emitting immutable `INVALID_OBJECT_LINK_PURGED` events into the hash-chained `activity_records` ledger.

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

Every purged link writes operator ID, timestamp, and violation class to `audit_ledger` for compliance review.

![Delete Blast Radius confirmation modal showing affected tickets, sub-tasks, and linked records before deletion](images/20-delete-blast-radius.png)

---

## Admin Link Auditor Studio (`/admin/link-auditor`)

Workspace and Server Administrators can inspect and purge flagged graph edges interactively at `/admin/link-auditor`.

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Workspace / Server Admin (AAL2)
    participant Studio as Link Auditor Studio (/admin/link-auditor)
    participant Drawer as Inspect Link Drawer
    participant Modal as 2-Stage Purge Modal
    participant Engine as Auditor Engine and DB

    Admin->>Studio: Navigate to /admin/link-auditor
    Studio->>Engine: Run Integrity Scan across object_links
    Engine-->>Studio: Return breakdown counts and keyset-paginated invalid links
    Admin->>Studio: Click Inspect on flagged link
    Studio->>Drawer: Open Inspect Link Drawer (source, target, violation rationale)
    Admin->>Studio: Click Purge Selected Links
    Studio->>Modal: Open 2-Stage Purge Confirmation Modal
    Modal->>Admin: Require typed confirmation and reason
    Admin->>Modal: Submit cryptographic confirmation
    Modal->>Engine: Atomic DELETE invalid links and INSERT audit_ledger
    Engine-->>Studio: Links purged - real-time table update
```

![Invalid Object Link Auditor and Purger studio showing 7 anomaly counters and flagged links](images/46-admin-link-auditor.png)

### 1. Seven-Class Breakdown Cards
The top summary row tracks live counts across all 7 anomaly classes:
- **Dangling Source:** Source entity is missing from the universal object spine.
- **Dangling Target:** Target entity does not exist or was permanently removed.
- **Soft-Deleted Endpoint:** Endpoint entity is soft-deleted while the edge remains active.
- **Archived Policy Violation:** Edge connects an active entity to an archived entity against policy.
- **Cross-Workspace Leak:** Edge crosses workspace boundaries without a multi-tenant grant.
- **Type Matrix Violation:** Edge pairs entity kinds prohibited by the type matrix.
- **Permission Severed:** Access boundary severed between linked entities.

### 2. Inspect Link Drawer
Clicking **Inspect** on any flagged row opens a forensic drawer showing endpoint metadata, timestamps, link provenance, and violation rationale:

![Inspect Link Drawer displaying source and target object details and violation rationale](images/47-admin-link-auditor-inspect-drawer.png)

### 3. Audited Purge Modal
Purging invalid links requires two-stage confirmation:
- Displays exact counts of affected links and entity keys.
- Requires an explicit audit reason recorded permanently in `audit_ledger`.
- Executes inside an atomic PostgreSQL transaction with SHA-256 hash-chained audit entries.

![Audited Purge confirmation modal requiring a mandatory audit reason](images/48-admin-link-auditor-purge-modal.png)

---

## PostgreSQL Issue Copy and Subtree Graph Synthesis

Cloning tickets, nested sub-tasks, and attachments uses an atomic, permission-checked PostgreSQL and service pipeline (`kanban/services/issue_copy.py` and `p3_08_issue_copy.up.sql`):

1. **Authorization Gate:** Requires `Capability.VIEW` (`0x01`) on the source issue and `Capability.EDIT` (`0x04`) on the target project; missing permissions fail closed with `404` or `403`.
2. **Subtree Traversal and Fail-Closed Pruning:** Calls `issues_get_copy_subtrees(p_root_id uuid)` (`SECURITY DEFINER`, `ltree` depth `<= 6`) and evaluates `app_has_object_capability(r.id, 1)` per descendant. Restricted sub-issues are pruned fail-closed and counted in `skipped.restricted_sub_issues` without leaking titles.
3. **Safety Caps:** Enforces `MAX_READABLE_ISSUES_LIMIT = 200` to bound memory and transaction latency during deep tree copies.
4. **Agent-Safe Sequence Allocation:** Calls `allocate_issue_sequences(p_project_id, p_count, false)` (`p4_24_agent_safe_sequences.up.sql`) to skip distracting numbers (`13`, `69`, `88`, `404`, `420`, `666`, `1337`, `1488`) when `skip_loaded_sequence_numbers` is enabled, recording `SEQUENCE_SKIPPED` ledger entries.
5. **Atomic Savepoint Registration:** Executes inside `session.begin_nested()`, registers spine rows via `register_object(CAST('issue' AS object_kind), ...)`, optionally copies attachments and `RELATES_TO` edges, and emits `ISSUE_CREATED` and `ISSUE_COPIED` activity events.

---

## State Deletion and Dependency Remapping

<a id="state-deletion"></a>

Deleting a workflow state or label affects active tickets, automation hooks, and saved views. Rather than letting cascade deletes break filters or orphan hooks, 👍kanban enforces pre-delete reverse-auditing and atomic remapping via `DeleteAuditModal`.

### 1. Pre-Delete Reverse-Audit Inspection

Before deletion, the UI requests `/api/v1/projects/:key/states/:id/audit-impact` to measure the full blast radius:
- **Active Issues:** Count and sample keys of active work items assigned to the state.
- **Automation Hooks:** Enabled and disabled workflow hooks referencing `from_state_id` or `to_state_id`.
- **In-Flight Executions:** Background transitions currently running.
- **Historical Executions:** Past execution records requiring referential integrity.
- **Saved Views:** Project and personal filter views referencing the state.

### 2. Non-Bypassable Hard Deletion Blocks

Deletion fails closed under three safety invariants:
- **`DEFAULT_STATE`:** The state is the project's default intake state. Reassign the default first.
- **`LAST_STATE_IN_GROUP`:** The state is the sole remaining state in its workflow group (`backlog`, `unstarted`, `started`, `completed`, `cancelled`).
- **`TRANSITION_IN_FLIGHT`:** Background workflow transition helpers or AI QA gates are currently executing against issues in this state.

### 3. Dependency Remapping Rules

When dependencies exist, administrators select an eligible replacement state within the project:
- **Issue Reassignment:** All issues in the deleted state move atomically to the replacement state.
- **Saved Filter Views:** Queries referencing the deleted state are inspected so boards and dashboards stay valid.
- **Workflow Hook Migration:** Enabling `migrate_hooks: true` remaps inbound and outbound transition rules to the replacement state; otherwise, active hooks must be reassigned or disabled first.
- **Audited Ledger Trail:** State removal and remapping commit inside one PostgreSQL transaction, writing structured records to `audit_ledger`.
