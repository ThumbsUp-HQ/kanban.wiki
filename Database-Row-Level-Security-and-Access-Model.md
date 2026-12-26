# How Permissions and Database Row-Level Security Work

Most web applications rely on middleware `if` checks where a single forgotten filter leaks another team's tickets or documents. 👍kanban enforces `FORCE ROW LEVEL SECURITY` directly inside PostgreSQL across 100% of tenant tables, so unbound database queries return zero rows, AI agent tokens are clamped by monotonic capability bitmasks, and unauthorized lookups return timing-normalized `404` responses.

---

## Overview

Security is Priority 0 in 👍kanban. Every request, query, and autonomous agent invocation is authenticated, scoped, and evaluated against database-enforced invariants rather than trusting application-layer filtering alone:
1. **Database-Enforced PostgreSQL RLS:** `FORCE ROW LEVEL SECURITY` is enabled across 100% of tenant tables under an unprivileged `kanban_app` database role.
2. **Fail-Closed Session Context:** Unbound database sessions return zero rows and permit zero writes.
3. **Explicit Access Visibility:** Every ticket, doc, and sticky exposes a live sharing manifest showing who can view or edit it without enabling cross-tenant enumeration.
4. **Agent On-Behalf-Of (OBO) Key Scoping:** Agent permissions equal the mathematical intersection of the calling user's permissions and the API key's scope constraints.
5. **Monotonic `CredentialBoundary` Enforcement:** Enforces strict project, workspace, and global boundaries via PostgreSQL `FORCE RLS` and MCP pre-dispatch tool clamping.

---

## Authentication

Account passwords enforce minimum length and complexity checks (minimum 12 characters for standard users, 14 characters for Server Admins) hashed with Argon2id plus a server-side pepper (`KB_AUTH_PEPPER`). Supported sign-in cards include local passwords, WebAuthn Passkeys, TOTP two-factor authentication, LDAPS/Active Directory, and multi-card OIDC/OAuth providers. Sessions enforce monotonic idle and absolute timeout expirations.

---

## Universal Access Control Model

👍kanban unifies human users, nested user groups, and autonomous agent service principals under a single Universal Object Graph access model.

### Effective Resource Access (ERA) Evaluation

Access to any resource (`Project`, `Issue`, `Doc`, `Sticky`, `View`) is computed dynamically at request time:

```mermaid
flowchart TD
    User["Principal (Human / Agent)"] --> Inherited["Inherited RBAC (Workspace and Project Roles)"]
    User --> Direct["Direct Resource ACLs (Allow and Deny Masks)"]
    Inherited --> Combined["Effective User Access = (Inherited U Allow) minus Deny"]
    
    subgraph AgentOBO["Agent On-Behalf-Of Clamping"]
        Combined --> Intersect{"Intersection"}
        KeyScope["API Key Scope Constraints - Allowed surfaces, projects, tools"] --> Intersect
        AgentGrant["Explicit Agent Grant"] --> Intersect
        Intersect --> Effective["Final Effective Agent Permission"]
    end
```

- **Roles:** `Owner`, `Admin`, `Member`, `Guest`.
- **Authoritative 8-Bit Capability Bitmask** (`Capability(IntFlag)`):
  * `VIEW` (`0x01` / `1`): Read ticket summary, description, and metadata.
  * `COMMENT` (`0x02` / `2`): Add comments to discussions and activity feeds.
  * `EDIT` (`0x04` / `4`): Mutate scalar fields, tags, and assignments.
  * `TRANSITION` (`0x08` / `8`): Move card state across workflow stages.
  * `LINK` (`0x10` / `16`): Create or sever typed object links.
  * `SHARE` (`0x20` / `32`): Modify access audience and direct object sharing.
  * `ADMIN` (`0x40` / `64`): Manage permissions, scripted fields, and audit settings.
  * `DELETE` (`0x80` / `128`): Soft-trash or permanently purge entities.
  * `ALL` (`0xFF` / `255`): Full administrative capability mask.
- **`SCOPE_CAPABILITY_MAP`:** Maps OAuth and API key scopes to capabilities:
  * `session`: `Capability.ALL` (`0xFF`)
  * `read`, `agent:read`, `docs:read`, `admin:read`: `Capability.VIEW` (`0x01`)
  * `comment`: `Capability.VIEW | Capability.COMMENT` (`0x03`)
  * `write`: `Capability.VIEW | Capability.COMMENT | Capability.EDIT | Capability.TRANSITION | Capability.LINK` (`0x1F`)
  * `agent:write`: `Capability.VIEW | Capability.COMMENT | Capability.EDIT | Capability.TRANSITION | Capability.LINK` (`0x1F`)
  * `docs:write`: `Capability.VIEW | Capability.COMMENT | Capability.EDIT | Capability.LINK` (`0x17`)
  * `admin:write`: `Capability.ALL` (`0xFF`)
- **Agent OBO Key Intersection:** When an autonomous agent acts on behalf of a user with an API key, effective permission is clamped:
  ```text
  AgentEffectiveAccess = UserPermissions INTERSECT KeyScopeConstraints
  ```
  An agent cannot escalate privileges beyond the user who minted the key, nor exceed the explicit constraints on the key itself.

### Monotonic CredentialBoundary Enforcement

All issued credentials (MCP API keys, personal user tokens, and OAuth 2.1 access tokens) enforce a monotonic privilege ceiling via the `CredentialBoundary` kernel:

- **Monotonic Clamping:** An issued key can only narrow privileges, never expand them. Effective token capability is computed as:
  ```text
  TokenEffectiveCapability = IssuerActiveCapability BITWISE-AND KeyCapabilityMask
  ```
- **Read-Only Scoping:** Minting a read-only token (`capability_mask = 1`, `VIEW` only) emits strictly read-only scopes (`${surface}:read`) and withholds write scopes (`${surface}:write`). Mutating payloads are rejected at the route gateway before reaching application logic.
- **Allowed CIDRs (Optional Network Pinning):** Administrators and users can bind keys to IPv4 or IPv6 CIDR subnets (such as `192.168.1.0/24` or `2001:db8::/32`). Invocations outside the allowlist fail immediately with `403 Forbidden` (`FORBIDDEN_CIDR`).

---

## PostgreSQL FORCE ROW LEVEL SECURITY (100% Coverage)

Every tenant table in PostgreSQL enables and forces Row-Level Security:

```sql
ALTER TABLE issues ENABLE ROW LEVEL SECURITY;
ALTER TABLE issues FORCE ROW LEVEL SECURITY;
```

### The Fail-Closed Context Invariant

PostgreSQL application connections authenticate as the unprivileged database role `kanban_app`, which is stripped of `SUPERUSER` and `BYPASSRLS`. To read or mutate tenant data, the server establishes an explicit session context inside a transaction:

```sql
SET LOCAL app.current_principal_id = '01932e6b-7341-789a-bc01-123456789abc';
SET LOCAL app.current_workspace_id = '01932e6b-7341-789a-bc01-def012345678';
```

If any query runs without binding this transaction context, RLS policies evaluate to false: **zero rows are returned, and zero mutations succeed**.

---

## Explicit Access Visibility and Sharing Manifests

SaaS trackers often bury sharing rules across nested admin pages, leading to accidental over-sharing. In 👍kanban, every resource view exposes a sharing pill that opens the live **Effective Access** inspector:
- **Explicit Principals:** Lists all users, groups, and autonomous agents with direct grants or explicit denies.
- **Inherited Scope:** Displays parent project and workspace inheritance paths.
- **Auditable Effective Mask:** Shows exact capability levels (`Admin`, `Edit`, `Comment`, `Gate`, `Explicit DENY`) for each principal.

![Effective Access modal showing direct users, groups, active workflow runners, and explicit deny overrides on KAN-1](images/17-access-visibility-inspector.png)

### Anti-Enumeration and Timing Defense

To prevent unauthorized actors from probing object IDs or usernames:
- **Identical RFC 7807 `404` Responses:** Accessing an unauthorized resource returns the exact same `404 Not Found` (`NOT_FOUND`) response as a non-existent resource.
- **25ms Timing Floor:** Resource lookups enforce a synthetic `25ms` timing floor to neutralize side-channel timing attacks that infer existence from index lookup latency.

---

## Explicit CredentialBoundary Key Scoping Defense

Autonomous LLMs require deterministic, unbypassable boundary enforcement rather than fragile session-state heuristics. 👍kanban guarantees boundary isolation through **Explicit CredentialBoundary Key Scoping**:

```mermaid
sequenceDiagram
    autonumber
    actor Agent as Autonomous Agent
    participant Gateway as MCP Gateway
    participant DB as PostgreSQL (FORCE RLS)
    participant ProjA as Project A (Allowed Scope)
    participant ProjB as Project B (Restricted Scope)

    Note over Agent,Gateway: API Key Scoped to Project A (kb_agt_*)
    Agent->>Gateway: read_ticket(key='PROJ-A-1')
    Gateway->>DB: Query Ticket (RLSContext credential_boundary)
    DB-->>Gateway: Row Verified and Delivered (HTTP 200)
    Gateway-->>Agent: Ticket Markdown Delivered

    Note over Agent: Agent attempts cross-project inspection
    Agent->>Gateway: read_ticket(key='PROJ-B-1')
    Gateway->>DB: Query Ticket (RLSContext credential_boundary)
    DB-->>Gateway: RLS Filters Out Row (Zero Rows / 404 Not Found)
    Gateway-->>Agent: 404 Not Found (Entity Not Visible)
```

![Effective Access modal displaying the inline Confirm Kill Switch banner to revoke active agent grants on KAN-1](images/18-agent-kill-switch.png)

Every MCP key declares an explicit boundary tier (`project`, `workspace`, or `global`) and an allowed capability bitmask. The backend injects `credential_boundary` directly into the PostgreSQL session via `RLSContext`, ensuring database policies (`app_credential_workspaces()`, `app_credential_projects()`) filter rows natively without stateful taint tracking.

---

## Distributed Runner Dedicated mTLS Port (:8444) and PoP Handshake

Remote execution daemons and test runners never share general HTTP application ingress. Instead, they authenticate through a dedicated mutual TLS port:

- **Dedicated Port `:8444`:** Distributed runners communicate exclusively with the orchestrator over port `:8444`, while standalone HTTP (`:8080`) or TLS reverse-proxy ingress (`:443`) serves human web traffic and REST/MCP calls. Port `:8444` requires client certificate verification on every TLS handshake.
- **Cryptographic Proof-of-Possession (PoP):** During enrollment, the runner generates a local private key and submits a CSR with a 15-minute enrollment token. Every subsequent WebSocket connection verifies a cryptographic PoP challenge before dispatching build workloads.
- **Hardware-Bound Certificate Rotation:** Certificates cannot be silently renewed. Rotating or revoking a runner happens under AAL2 step-up in `/admin/agent-runners`, requiring fresh enrollment.

---

## Private-Only Internal MCP Route Isolation (`/internal/v1/mcp/*`)

Internal agent orchestration, runner dispatch, and token introspection are isolated from external ingress:

- **Zero Edge Routing:** All `/internal/v1/mcp/*` endpoints bind strictly to internal container networks (`app_net`, `data_net`). Reverse proxies (`edge_net`) drop `/internal/*` request paths from external callers with `404`.
- **Internal Service Verification:** Calls across internal MCP routes require valid internal HMAC-SHA256 service signatures (`verify_internal_service_auth`) or verified mTLS client certificates.

---

## STRIDE Threat Mitigation Matrix

For the complete asset inventory (`A1` to `A6`) and entry-point catalog (`E1` to `E8`), see [Network Isolation and STRIDE Threat Model](Security-Architecture-and-Threat-Model).

| Threat Category | Potential Attack Vector | 👍kanban Architectural Defense |
| :--- | :--- | :--- |
| **Spoofing** | Forged session cookies or stolen API tokens | Multi-Card AAL2 enforcement, cryptographic token binding, dedicated `:8444` mTLS PoP, and WebAuthn Passkeys. |
| **Tampering** | Parameter manipulation or state corruption | PostgreSQL immutable audit ledger and Wasm state transition validators. |
| **Repudiation** | Denying ticket edits or deletions | Append-only `audit_ledger` recording actor principal IDs, timestamps, and hash-chained events. |
| **Information Disclosure** | Cross-tenant data leakage or ID enumeration | PostgreSQL `FORCE RLS` on 100% of tables, `/internal/v1/mcp/*` edge isolation, and uniform `404` anti-enumeration responses. |
| **Denial of Service** | Deep query recursion or token exhaustion | Max 16 WebSocket connections per user, JSON depth/key caps, CIDR filtering, and MCP token budgets. |
| **Elevation of Privilege** | Agent tool escalation or script escape | Sandboxed Wasm/nsjail execution, monotonic `CredentialBoundary` ceiling, and two-stage destructive confirmation tokens. |

---

## Public Project Sharing

Workspace Admins and Server Admins (with AAL2 verification) can publish scoped, read-only public share links per project under **Project Settings -> Security -> Public Share**. Each link uses a high-entropy bearer token (`shr_...`) stored with envelope encryption and bound to a per-project `VIEWER` service principal under PostgreSQL `FORCE ROW LEVEL SECURITY`.

- **Role Governance:** Only Workspace Admins or Server Admins can create, edit, or rotate public share presets. Project Admins can inspect active and revoked presets, copy active links, and execute immediate 1-click **Revoke** or **Revoke All** kill switches.
- **Default-Closed Disclosure:** Issue descriptions and static fields default ON; comments, work history, reactions, assignees/people, and attachments default OFF unless explicitly opted in per preset. Workflow gates, emails, principal UUIDs, private saved views, and scripted custom fields are never exposed.
- **Isolated Viewer (`/share/:token`):** Anonymous viewers render inside a dedicated read-only shell that never invokes `/api/v1/auth/me`, `/api/v1/workspaces`, or `/ws`, lands on the preset's configured `default_view`, and returns an unavailable state immediately after revocation.
