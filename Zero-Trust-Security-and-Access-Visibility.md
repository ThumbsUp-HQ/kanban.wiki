# [Informational] Zero-Trust Security Architecture and Explicit Access Visibility

## Overview

Security is Priority 0 in 👍kanban. Rather than relying on fragile application-level checks or leaky implicit permissions, 👍kanban implements an uncompromising zero-trust architecture. Every request, query, and agent invocation is authenticated, scoped, and strictly evaluated against mathematical access invariants.

Key security pillars:
1. **Hardware-Enforced Database RLS:** PostgreSQL `FORCE ROW LEVEL SECURITY` is enabled across 100% of tenant tables.
2. **Zero-Context Fail-Closed Execution:** Unbound database sessions return zero rows.
3. **Explicit Access Visibility:** Every ticket, doc, and sticky renders an explicit sharing manifest with zero cross-tenant enumeration.
4. **Agent On-Behalf-Of (OBO) Key Scoping:** Agent permissions are computed strictly as the mathematical intersection of the calling user's permissions and the API key's scope.
5. **MCP Read-Taint High-Water Mark Defense:** Prevents autonomous agents from exfiltrating sensitive data read from higher-privilege scopes into lower-privilege write targets.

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
        KeyScope["API Key Scope Constraints<br/>(Allowed surfaces, projects, tools)"] --> Intersect
        AgentGrant["Explicit Agent Grant"] --> Intersect
        Intersect --> Effective["Final Effective Agent Permission"]
    end
```

Where:
- **Roles:** `Owner`, `Admin`, `Member`, `Guest`.
- **Authoritative 8-Bit Capability Bitmask (`Capability(IntFlag)`):**
  * `VIEW` (`0x01` / `1`): Read ticket summary, description, and metadata.
  * `COMMENT` (`0x02` / `2`): Add comments to discussions and activity feeds.
  * `EDIT` (`0x04` / `4`): Mutate scalar fields, tags, and assignments.
  * `TRANSITION` (`0x08` / `8`): Move card state across workflow stages.
  * `LINK` (`0x10` / `16`): Create or sever typed object links.
  * `SHARE` (`0x20` / `32`): Modify access audience and direct object sharing.
  * `ADMIN` (`0x40` / `64`): Manage permissions, scripted fields, and audit settings.
  * `DELETE` (`0x80` / `128`): Soft-trash or permanently purge entities.
  * `ALL` (`0xFF` / `255`): Full administrative capability mask.
- **`SCOPE_CAPABILITY_MAP`:** Maps OAuth/API key scopes to capabilities:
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

## MCP Read-Taint High-Water Mark Defense

Autonomous LLMs can be tricked by prompt injection into reading confidential documents and writing excerpts into public tickets. 👍kanban prevents this through **Read-Taint Tracking**:

```mermaid
sequenceDiagram
    autonumber
    actor Agent as Autonomous Agent
    participant Gateway as MCP Gateway Taint Engine
    participant PrivateDoc as Confidential Doc (Tier: PRIVATE)
    participant PublicTicket as Public Ticket (Tier: PUBLIC)

    Agent->>Gateway: read_doc(id='confidential_spec')
    Gateway->>PrivateDoc: Fetch Document
    PrivateDoc-->>Gateway: Return Content
    Gateway->>Gateway: Elevate Agent Session High-Water Mark to PRIVATE
    Gateway-->>Agent: Deliver Markdown Payload

    Note over Agent: Later in conversation...
    Agent->>Gateway: update_ticket(id='public_bug', body=...)
    Gateway->>Gateway: Check Destination Scope (PUBLIC) vs High-Water Mark (PRIVATE)
    Gateway-->>Agent: 403 Forbidden (CROSS_SCOPE_TAINT_CONFIRMATION_REQUIRED)
```

![Agent Kill Switch and Immediate Session Revocation](images/18-agent-kill-switch.png)

When an agent reads a resource with an elevated confidentiality label, its session high-water mark increases. Any subsequent write operation to a lower-privilege target is halted immediately with an error requiring human operator confirmation.

---

## STRIDE Threat Mitigation Matrix

| Threat Category | Potential Attack Vector | 👍kanban Architectural Defense |
| :--- | :--- | :--- |
| **Spoofing** | Forged session cookies or stolen API tokens | Multi-Card AAL2 enforcement, cryptographic token binding, and WebAuthn Passkeys. |
| **Tampering** | Parameter manipulation or state corruption | PostgreSQL immutable audit ledger and Wasm state transition validators. |
| **Repudiation** | Denying ticket edits or deletions | Cryptographically signed append-only activity ledger recording principal IDs. |
| **Information Disclosure** | Cross-tenant data leakage or ID enumeration | PostgreSQL FORCE RLS on 100% of tables and uniform 404 anti-enumeration responses. |
| **Denial of Service** | Deep query recursion or token exhaustion | Strict limit of 16 WebSocket conns per user, query depth caps, and MCP token budgets. |
| **Elevation of Privilege** | Agent tool escalation or script escape | Sandboxed Wasm/nsjail execution and two-stage destructive confirmation tokens. |
