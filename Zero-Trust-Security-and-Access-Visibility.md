# [Informational] Zero-Trust Security Architecture and Explicit Access Visibility

## Overview

Security is Priority 0 in 👍kanban. Rather than relying on fragile application-level checks or leaky implicit permissions, 👍kanban implements an uncompromising zero-trust architecture. Every request, query, and agent invocation is authenticated, scoped, and strictly evaluated against mathematical access invariants.

Key security pillars:
1. **Hardware-Enforced Database RLS:** PostgreSQL `FORCE ROW LEVEL SECURITY` is enabled across 100% of tenant tables.
2. **Zero-Context Fail-Closed Execution:** Unbound database sessions return zero rows.
3. **Explicit Access Visibility:** Every ticket, doc, and sticky renders an explicit sharing manifest with zero cross-tenant enumeration.
4. **Agent On-Behalf-Of (OBO) Key Scoping:** Agent permissions are computed strictly as the mathematical intersection of the calling user's permissions and the API key's scope.
5. **Explicit CredentialBoundary Key Scoping Defense:** Enforces strict project, workspace, and global boundaries via PostgreSQL FORCE RLS and MCP pre-dispatch tool clamping.

---

## Authentication

Account authentication enforces minimum entropy requirements (minimum 12 characters for standard users, 14 characters for Server Admins). Authentication cards support local password credentials, WebAuthn Passkeys, TOTP two-factor authentication, LDAPS/Active Directory, and multi-card OIDC/OAuth providers. Sessions are cryptographically sealed with monotonic idle and absolute timeout expirations.

---

## Universal Access Control Model

👍kanban unifies human users, user groups, and autonomous agent service-principals under a single Universal Object Graph access model.

### Effective Resource Access (ERA) Evaluation

Access to any resource (`Project`, `Issue`, `Doc`, `Sticky`, `View`) is determined dynamically:

```mermaid
flowchart TD
    User["Principal (Human / Agent)"] --> Inherited["Inherited RBAC (Workspace & Project Roles)"]
    User --> Direct["Direct Resource ACLs (Allow & Deny Masks)"]
    Inherited --> Combined["Effective User Access = (Inherited ∪ Allow) \ Deny"]
    
    subgraph AgentOBO["Agent On-Behalf-Of Clamping"]
        Combined --> Intersect{"Intersection (∩)"}
        KeyScope["API Key Scope Constraints - Allowed surfaces, projects, tools"] --> Intersect
        AgentGrant["Explicit Agent Grant"] --> Intersect
        Intersect --> Effective["Final Effective Agent Permission"]
    end
```

Where:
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
- **SCOPE_CAPABILITY_MAP:** Maps OAuth/API key scopes to capabilities:
  * `session`: `Capability.ALL` (`0xFF`)
  * `read`, `agent:read`, `docs:read`, `admin:read`: `Capability.VIEW` (`0x01`)
  * `comment`: `Capability.VIEW | Capability.COMMENT` (`0x03`)
  * `write`: `Capability.VIEW | Capability.COMMENT | Capability.EDIT | Capability.TRANSITION | Capability.LINK` (`0x1F`)
  * `agent:write`: `Capability.VIEW | Capability.COMMENT | Capability.EDIT | Capability.TRANSITION | Capability.LINK` (`0x1F`)
  * `docs:write`: `Capability.VIEW | Capability.COMMENT | Capability.EDIT | Capability.LINK` (`0x17`)
  * `admin:write`: `Capability.ALL` (`0xFF`)
- **Agent OBO Key Intersection:** When an autonomous agent acts on behalf of a user using an API key, the effective permission is clamped:
  ```
  AgentEffectiveAccess = UserPermissions INTERSECT KeyScopeConstraints
  ```
  An agent cannot escalate privileges beyond the user who generated the key, nor can it exceed the explicit scope configured on the key.

### Monotonic CredentialBoundary Enforcement

All issued credentials (MCP API keys, personal user tokens, and OAuth 2.1 access tokens) enforce a strict, monotonic privilege ceiling via the `CredentialBoundary` kernel:

- **Monotonic Clamping:** An issued key can only narrow privileges, never expand them. The effective capability bitmask of any token is computed as:
  ```
  TokenEffectiveCapability = IssuerActiveCapability BITWISE-AND KeyCapabilityMask
  ```
- **Read-Only Scoping:** When minting a read-only token (`capability_mask = 1`, `VIEW` only), the system emits strictly read-only scopes (`${surface}:read`). Write scopes (`${surface}:write`) are completely withheld. Any incoming API or MCP invocation carrying a write payload is rejected at the route gateway before reaching application logic.
- **Allowed CIDRs (Optional Network Pinning):** Administrators and users can bind keys to explicit IPv4 or IPv6 CIDR subnets (e.g., `192.168.1.0/24, 2001:db8::/32`). Invocations from client IP addresses outside the allowlist receive an immediate `403 Forbidden` (`FORBIDDEN_CIDR`).

---

## PostgreSQL FORCE ROW LEVEL SECURITY (100% Coverage)

Every tenant table in PostgreSQL enforces Row-Level Security:

```sql
ALTER TABLE issues ENABLE ROW LEVEL SECURITY;
ALTER TABLE issues FORCE ROW LEVEL SECURITY;
```

### The Fail-Closed Context Invariant

PostgreSQL sessions authenticate as the unprivileged database role `kanban_app`. This role is stripped of `SUPERUSER` and `BYPASSRLS`. To query or mutate tenant data, the application server must establish an explicit session context within a transaction:

```sql
SET LOCAL app.current_principal_id = '01932e6b-7341-789a-bc01-123456789abc';
SET LOCAL app.current_workspace_id = '01932e6b-7341-789a-bc01-def012345678';
```

If a developer writes a raw query without setting the session context, the RLS policies fail closed: **zero rows are returned, and zero mutations succeed**. Even if an attacker executes SQL injection, they cannot bypass RLS to read cross-tenant data.

---

## Explicit Access Visibility and Sharing Manifests

SaaS platforms often hide sharing rules behind obscure settings menus, leading to accidental leaks. In 👍kanban, every resource view exposes a dynamic `🛡️` sharing pill.

Clicking the sharing pill reveals the **Access Manifest**:
- **Explicit Principals:** Lists all users, groups, and autonomous agents with direct access.
- **Inherited Scope:** Displays parent project and workspace inheritance paths.
- **Auditable Effective Mask:** Shows exact read, write, share, and delete capabilities for each principal.

![Access Visibility Inspector and Sharing Manifest](images/17-access-visibility-inspector.png)

### Anti-Enumeration and Timing Defense

To prevent malicious actors from scanning IDs or usernames:
- **Identical RFC 7807 404 Responses:** Accessing an unauthorized resource returns an identical `404 Not Found` response as a non-existent resource. Unauthorized users cannot determine whether an object exists.
- **25ms Timing Floor:** All resource lookups enforce a synthetic 25ms timing floor to neutralize side-channel timing attacks that measure database index lookups.

---

## Explicit CredentialBoundary Key Scoping Defense

Autonomous LLMs require deterministic, unbypassable boundary enforcement rather than fragile stateful session tracking. 👍kanban guarantees boundary isolation through **Explicit CredentialBoundary Key Scoping**:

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
    DB-->>Gateway: Row Verified & Delivered (HTTP 200)
    Gateway-->>Agent: Ticket Markdown Delivered

    Note over Agent: Agent attempts cross-project inspection
    Agent->>Gateway: read_ticket(key='PROJ-B-1')
    Gateway->>DB: Query Ticket (RLSContext credential_boundary)
    DB-->>Gateway: RLS Filters Out Row (Zero Rows / 404 Not Found)
    Gateway-->>Agent: 404 Not Found (Entity Not Visible)
```

![Agent Kill Switch and Immediate Session Revocation](images/18-agent-kill-switch.png)

Every MCP key declares an explicit boundary tier (`project`, `workspace`, or `global`) and an allowed capability bitmask. The backend passes `credential_boundary` directly into the database session via `RLSContext`, ensuring PostgreSQL `FORCE ROW LEVEL SECURITY` kernel policies (`app_credential_workspaces()`, `app_credential_projects()`) filter rows natively without stateful taint session tracking.

---

## Distributed Runner Dedicated mTLS Port (:8444) and PoP Handshake

Remote execution daemons and test runners never share general HTTP application ingress. Instead, they authenticate through a dedicated mutual TLS port:

- **Dedicated Port :8444:** Distributed runners communicate exclusively with the orchestrator over port `:8444`. Port `:8921` handles human web traffic and general REST/MCP calls, while `:8444` enforces mandatory client certificate exchange.
- **Cryptographic Proof-of-Possession (PoP):** During runner enrollment, the daemon generates a local private key and presents a hardware-bound CSR. Upon successful verification of the short-lived enrollment token (15-minute TTL), the orchestrator signs the client certificate. Every subsequent WebSocket connection requires a cryptographic Proof-of-Possession challenge, verifying the daemon possesses the matching private key before receiving build workloads.
- **Hardware-Bound Certificate Rotation:** Certificates cannot be silently renewed. If a runner certificate expires or requires rotation, the administrator revokes the runner identity in `/admin/agent-runners` (requiring AAL2 step-up verification), mints a fresh enrollment token, and re-enrolls the runner host.

---

## Private-Only Internal MCP Route Isolation (/internal/v1/mcp/*)

Internal agent orchestration, runner dispatch, and distributed tool calls are isolated from external edge routing:

- **Zero Edge Routing:** All `/internal/v1/mcp/*` endpoints are bound strictly to internal container networks (`app_net`, `data_net`). Reverse proxies (`edge_net`) explicitly drop or block `/internal/*` request paths from external ingress.
- **mTLS Verification:** Calls across internal MCP routes require valid internal mTLS certificates or cryptographic service-principal tokens signed by the local authority. Unauthorized external callers cannot reach or probe internal agent pipelines.

---

## STRIDE Threat Mitigation Matrix

For the complete architectural taxonomy, see [[Informational] Security Architecture and STRIDE Threat Model Matrix](Security-and-STRIDE-Threat-Matrix), covering the complete Asset Inventory Matrix (`A1` to `A6`) and Entry Point Catalog (`E1` to `E8`).

| Threat Category | Potential Attack Vector | 👍kanban Architectural Defense |
| :--- | :--- | :--- |
| **Spoofing** | Forged session cookies or stolen API tokens | Multi-Card AAL2 enforcement, cryptographic token binding, dedicated `:8444` mTLS PoP, and WebAuthn Passkeys. |
| **Tampering** | Parameter manipulation or state corruption | PostgreSQL immutable audit ledger and Wasm state transition validators. |
| **Repudiation** | Denying ticket edits or deletions | Cryptographically signed append-only activity ledger recording principal IDs. |
| **Information Disclosure** | Cross-tenant data leakage or ID enumeration | PostgreSQL FORCE RLS on 100% of tables, `/internal/v1/mcp/*` edge isolation, and uniform 404 anti-enumeration responses. |
| **Denial of Service** | Deep query recursion or token exhaustion | Strict limit of 16 WebSocket conns per user, query depth caps, CIDR filtering, and MCP token budgets. |
| **Elevation of Privilege** | Agent tool escalation or script escape | Sandboxed Wasm/nsjail execution, monotonic `CredentialBoundary` ceiling, and two-stage destructive confirmation tokens. |
