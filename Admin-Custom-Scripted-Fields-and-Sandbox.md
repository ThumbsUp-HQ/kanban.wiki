# [Architectural] Admin Custom Scripted Fields and Sandboxed Execution

## Overview

Modern software development requires dynamic metadata: calculated story points, security compliance flags, release readiness scores, and SLA countdowns. However, permitting custom scripts to run inside a project management system has historically introduced catastrophic security vulnerabilities, including server-side request forgery (SSRF), infinite loops, and arbitrary code execution.

👍kanban resolves this through **Admin-Only Custom Scripted Fields** evaluated inside a hardened, multi-tier isolation sandbox with cryptographic privilege escalation controls.

---

## Admin-Only Definition Security Gate

To protect the platform from unauthorized logic injection:
- **Admin-Only Gate:** Only verified Server Administrators or Project Administrators possessing Authenticator Assurance Level 2 (AAL2) credentials can create, modify, or delete custom field scripts.
- **Route Protection:** All custom field endpoints under `/api/v1/projects/{project_id}/custom-fields` declare explicit dependencies on `require_admin_aal2`.
- **Immutable Script Signatures:** When a script is saved, a SHA-256 cryptographic digest is generated and recorded. Any unauthorized database tampering immediately invalidates script execution.

---

## The Custom Fields Studio

Administrators manage custom fields through the visual studio at `/projects/KAN/settings/custom-fields`.

![Custom Fields Studio and Escalation Banner](images/slice5-custom-fields-studio-desktop-1440x900-light.png)

### Studio Capabilities
- **Field Types:** String, Integer, Float, Boolean, Date, Multi-Select, and Dynamic Computed Script.
- **Execution Engine Selection:** Choose between lightweight WebAssembly (Wasmtime) or isolated containerized scripts (nsjail).
- **Execution Badging (🧪):** Computed fields render a subtle test tube (`🧪`) glyph on the ticket properties rail, showing real-time computation status and latency.
- **Pre-Commit Test Execution:** Test custom script logic against sample payloads in real time before committing field definitions to the database.

![Custom Fields Editor Tier A](images/slice5-custom-fields-editor-tier-a-desktop-1440x900-light.png)

---

## Test-Execute Sandbox Modal

Before saving or deploying a custom scripted field to production tickets, administrators can validate script logic in an interactive test execution modal:

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Project Admin (AAL2)
    participant Studio as Custom Fields Studio
    participant Modal as Test-Execute Modal
    participant Sandbox as Wasm / nsjail Sandbox

    Admin->>Studio: Author script source (e.g. CVSS calculation)
    Admin->>Studio: Click "Test-Execute"
    Studio->>Modal: Open Test-Execute Modal with sample ticket JSON
    Admin->>Modal: Click "Run Test"
    Modal->>Sandbox: Execute script against sample properties
    Sandbox-->>Modal: Return evaluated output, execution time (<2ms), stdout logs
    Modal-->>Admin: Render live severity pill preview (e.g. "8.8 High")
```

![Custom Fields Pre-Commit Test Execution Modal](images/53-custom-fields-test-execute.png)

The Test-Execute modal displays execution duration, memory consumption, output formatting, and sandboxed stdout logs. This guarantees that syntax errors, infinite loops, or unexpected outputs are caught before fields impact active workflows.

---

## Multi-Tier Execution Sandbox Architecture

When a work item is created or updated, active custom field scripts are executed within an isolated multi-tier sandbox:

```mermaid
flowchart TD
    Update["Work Item Updated: State / Properties Changed"] --> Dispatcher["Sandbox Dispatcher (kanban/sandbox/)"]
    
    Dispatcher -->|Lightweight Math / String Formats| TierA["Tier A: Wasmtime Engine - In-process WebAssembly - Sub-millisecond execution (<1ms) - Zero OS syscall capability - Memory capped at 16 MB"]
    Dispatcher -->|Complex Logic / Scripts| TierB["Tier B: nsjail Container Jail - Linux namespaces (CLONE_NEWNET) - Read-only root filesystem - CPU timeout: 5 sec, Memory: 512 MB"]
    
    TierA --> Verify["Verify Computed Value vs Pydantic Schema"]
    TierB --> Verify
    Verify --> Store["Recorded in work item properties JSONB"]
```

![Custom Fields on Ticket Properties Rail](images/36-rail-custom-fields.png)

### Tier A: WebAssembly Runtime (Wasmtime)
- Runs compiled WebAssembly modules in-process.
- Provides sub-millisecond execution times.
- Zero capability to open sockets, access the filesystem, or spawn processes.
- Memory allocation strictly capped at 16 MB with instruction count fuel limits.

### Tier B: Hardened Container Jail (nsjail)
- Utilizes Linux kernel namespaces (`CLONE_NEWPID`, `CLONE_NEWNET`, `CLONE_NEWNS`).
- Root filesystem mounted strictly read-only.
- Network access completely disabled (`CLONE_NEWNET`).
- Hard resource limits enforced via cgroups (512 MB RAM, 5-second wall clock timeout).

---

## Ephemeral Scoped Tokens and Tiered Privilege Escalation

Custom scripts often need to query project metadata (such as counting open bugs or reading cycle end dates). To prevent privilege leakage:

```mermaid
sequenceDiagram
    autonumber
    actor Script as Custom Scripted Field
    participant Gate as Authorization Gate
    participant Admin as Server/Workspace Admin (AAL2)
    participant TokenService as Ephemeral Token Minter

    Note over Script,TokenService: Default Execution: Project Scoped
    Script->>Gate: Execute with default Project-scoped ephemeral token
    
    Note over Script,TokenService: Escalation Request: Workspace or Server
    Script->>Gate: Request Escalated Scope (WORKSPACE or SERVER)
    Gate->>Admin: Display Unmissable Blast Radius Warning Banner
    Admin->>Gate: Cryptographic Signature with AAL2 Confirmation
    Gate->>TokenService: Mint Time-Limited Ephemeral Escalated Token
    TokenService-->>Script: Deliver Ephemeral Token for Execution
```

1. **Ephemeral Project Tokens:** By default, every script executes using an ephemeral API token scoped strictly to the current **Project**. It cannot read data from other projects or workspace settings.
2. **Cryptographic Privilege Escalation:** If a script requires broader access (such as reading data across the entire **Workspace** or querying **Server** configuration), the script must request an escalated token scope. The UI displays an unmissable administrative warning banner detailing the blast radius, and the escalation must be signed with cryptographic approval by an administrator possessing authority over that target tier. Scripts can never escalate to Server Admin privileges without explicit multi-factor confirmation.

![Custom Fields Dual Control Escalation Studio](images/slice5-custom-fields-escalation-dual-control-desktop-1440x900-light.png)
![Custom Fields Dual Control Escalation Flow](images/52-custom-fields-dual-control.png)

### Dual-Control Principle:
To satisfy enterprise SOC 2 and ISO 27001 separation of duties, escalating a custom scripted field to workspace-wide or server-wide scope requires dual-control authorization:
- A project administrator can author and propose the escalation.
- A distinct, independent administrator holding target tier authority must review the blast radius warning banner and supply fresh Authenticator Assurance Level 2 (AAL2) credentials to activate the escalated token scope.
- All escalation grants are logged with SHA-256 cryptographic digests in the immutable audit ledger.

---

## Admin Escalation & Sandbox Approvals

Security governance mandates that custom scripted fields run in the most restrictive sandbox possible. However, certain enterprise integrations and calculated fields require elevated capabilities, such as Tier B (`nsjail`) containerized execution needing outbound network egress or local filesystem access, or scripts querying data across workspace and server boundaries.

These operations cannot execute under default project permissions and must pass through the **Admin Escalation & Security Approvals** lifecycle managed by `EscalationApprovalPanel`.

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Project Developer / Admin
    participant Panel as EscalationApprovalPanel (UI)
    participant API as Custom Fields API (/api/v1)
    participant Approver as Distinct Tier Approver (AAL2)
    participant Sandbox as Tier B Sandbox (nsjail)

    Dev->>Panel: Define Tier B script needing egress / filesystem access
    Dev->>Panel: Submit Escalation Request with justification
    Panel->>API: POST /approvals (records manifest SHA-256, status: PENDING)
    Note over Panel,Approver: Dual-Control & Scope Matrix Evaluation
    Approver->>Panel: Inspect blast radius, manifest digest & justification
    Approver->>Panel: Verify Authenticator Assurance Level 2 (AAL2) step-up
    Approver->>API: POST /approvals/:id/approve (signs SHA-256 digest)
    API-->>Sandbox: Authorize time-bounded execution token with nsjail flags
    Note over Panel,Sandbox: Script tampering auto-revokes approval immediately
```

### The Approval Lifecycle

Every privilege escalation follows a deterministic state machine:

1. **`Default` (No Approval Needed):** Standard Tier A (Wasmtime) fields running with default Project scope and Invoking User credentials run without administrative escalation.
2. **`Pending Approval`:** When elevated scope (`WORKSPACE`, `SERVER`) or elevated credentials (`PROJECT_ADMIN_SP`, `SERVER_ADMIN_SP`) are requested, the field transitions to `PENDING`. Execution is blocked until an authorized administrator reviews the request.
3. **`Pending Second Approver`:** High-impact configurations (such as Server-wide scope or Server Admin service-principals) enforce multi-party authorization. The request requires approval from a second distinct administrator before activation.
4. **`Approved`:** Once an administrator holding the required authority tier verifies their AAL2 credentials, signs the manifest SHA-256 hash, and acknowledges any elevated service-principal warnings, the field is activated.
5. **`Revoked`:** If any administrator or developer alters the script source code, configuration schema, or target scope, the manifest SHA-256 digest no longer matches. The system immediately auto-revokes approval, reverting status to `REVOKED` and halting execution until re-approved.

### Cryptographic Signature & Integrity Requirements

To prevent privilege escalation via database manipulation or unauthorized script mutation:

- **Manifest SHA-256 Binding:** Every approval request is cryptographically bound to the SHA-256 digest of the script source and field definition (`manifest_sha256`). Approval applies strictly to that exact binary hash.
- **AAL2 Re-Authentication:** Approvers cannot rely on existing session cookies alone. Approving an escalation triggers an interactive WebSudo AAL2 challenge requiring WebAuthn/Passkey or TOTP re-authentication.
- **Anti-Tamper Auto-Revocation:** At runtime, the sandbox dispatcher re-computes the script SHA-256 hash before container invocation. If a discrepancy is detected between the database record and the approved signature, execution aborts with a `MANIFEST_MISMATCH` alert.
- **Audit Ledger Logging:** All approval requests, reviews, approvals, and auto-revocations are recorded in the immutable audit ledger with administrator identity, timestamp, IP address, and SHA-256 digest.

### Tier B (`nsjail`) Network and Filesystem Policies

Tier B scripts run in hardened Linux namespaces (`CLONE_NEWPID`, `CLONE_NEWNET`, `CLONE_NEWNS`). When an escalation is approved:

| Sandbox Capability | Default Execution | Approved Escalated Execution |
| :--- | :--- | :--- |
| **Network Egress** | Disabled (`CLONE_NEWNET`) | Explicit allowlisted egress proxies with mTLS authentication |
| **Filesystem Access** | Read-only root mount | Isolated ephemeral scratch mount (`/tmp`) cryptographically shredded on completion |
| **Credential Mode** | Invoking user token | Project Admin Service Principal or Server Admin Service Principal (Dual-Control) |
| **Target Scope** | Project-only metadata | Workspace or Server metadata with rate-limiting and audit tracking |

