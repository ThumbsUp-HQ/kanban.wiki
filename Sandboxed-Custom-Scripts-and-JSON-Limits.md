# Sandboxed Custom Scripts and JSON Payload Limits

Custom calculated fields and extensible APIs often become the fastest path to server-side request forgery, privilege escalation, or denial-of-service freezes. 👍kanban isolates custom formulas and WebAssembly modules behind AAL2 cryptographic approvals, zero-network sandboxes (`Wasmtime` and `nsjail`), AST complexity caps, and iterative ASGI JSON size and depth guards.

---

## Overview

Modern teams need dynamic ticket metadata: computed SLA countdowns, risk badges, and release readiness scores. Permitting custom logic and arbitrary JSON payloads without hard boundaries exposes five attack vectors:
1. **Unapproved Logic & Binary Tampering:** Swapping an approved Wasm binary or script definition after admin sign-off.
2. **Re-entrant Privilege Escalation:** Invoking `test-execute`, `dry-run`, or `/mcp/*` endpoints recursively from inside a custom script.
3. **AST CPU & Memory Exhaustion:** Freezing Python workers via giant exponentiation (`999999 ** 999999`), sequence multiplication, or deep syntax trees.
4. **JSON Payload Bombs:** Exhausting server memory or overflowing stacks with deeply nested arrays (`[[[[...]]]]`), thousands of keys, or UTF-16 lone surrogates.
5. **Browser Prototype Pollution & DOM XSS:** Polluting JavaScript prototypes via `__proto__` or `constructor` keys in parsed payloads.

👍kanban neutralizes all five layers from the ASGI edge down to PostgreSQL triggers and browser sanitizers.

---

## Admin-Only Definition Security Gate

Only verified Server Administrators or Project Administrators with active Authenticator Assurance Level 2 (AAL2) verification can create, edit, or delete custom field scripts:
- **Route Protection:** All custom field definition endpoints under `/api/v1/projects/{project_id}/custom-fields` declare `Depends(require_admin_aal2)`.
- **Immutable Script Signatures:** Saving a scripted field records a canonical SHA-256 manifest digest (`manifest_sha256`). Any out-of-band tampering immediately invalidates execution.

---

## The Custom Fields Studio

Administrators manage custom fields visually at `/projects/:key/settings/custom-fields`.

![Custom Fields Studio listing scripted fields and escalation status badges](images/slice5-custom-fields-studio-desktop-1440x900-light.png)

### Studio Capabilities
- **Field Types:** String, Integer, Float, Boolean, Date, Multi-Select, and Computed Script (Safe Formula, Tier A WebAssembly, or Tier B nsjail).
- **Execution Engine Selection:** Pick between fast in-process WebAssembly (`Wasmtime`) or isolated Linux container execution (`nsjail`).
- **Execution Badging:** Computed fields display a subtle status badge on the ticket properties rail showing evaluation status and latency.
- **Pre-Commit Test Execution:** Test draft script logic against real sample ticket payloads before saving to production.

![Custom Fields Editor configured for Tier A WebAssembly sandboxed execution](images/slice5-custom-fields-editor-tier-a-desktop-1440x900-light.png)

---

## Test-Execute Sandbox Modal

Before deploying a scripted field to active boards, administrators validate behavior inside an interactive test runner:

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Project Admin (AAL2)
    participant Studio as Custom Fields Studio
    participant Modal as Test-Execute Modal
    participant Sandbox as Wasm / nsjail Sandbox

    Admin->>Studio: Author script source (e.g. risk calculation)
    Admin->>Studio: Click Test-Execute
    Studio->>Modal: Open Test-Execute Modal with sample ticket JSON
    Admin->>Modal: Click Run Test
    Modal->>Sandbox: Execute script against sample properties
    Sandbox-->>Modal: Return evaluated output, execution time, stdout logs
    Modal-->>Admin: Render live output pill preview (e.g. ELEVATED)
```

![Test Execute panel validating a Wasm risk evaluator against KAN-1 with 15.0 ms latency and truncated logs](images/53-custom-fields-test-execute.png)

The Test-Execute panel displays execution status, millisecond latency, rendered pill formatting, and truncated stdout logs so infinite loops or formatting bugs are caught prior to deployment.

---

## Multi-Tier Execution Sandbox Architecture

When a work item is created or updated, active scripted fields run inside an isolated multi-tier runtime (`kanban/sandbox/`):

```mermaid
flowchart TD
    Update["Work Item Updated - State or Properties Changed"] --> Dispatcher["Sandbox Dispatcher (kanban/sandbox/)"]
    
    Dispatcher -->|"Lightweight Math / Formats"| TierA["Tier A: Wasmtime Engine - Sub-ms, zero OS syscalls, 16 MB cap"]
    Dispatcher -->|"Complex Logic / Scripts"| TierB["Tier B: nsjail Container Jail - CLONE_NEWNET, read-only root, 5s / 512 MB cap"]
    
    TierA --> Verify["Verify Computed Value vs Pydantic Schema"]
    TierB --> Verify
    Verify --> Store["Recorded in work item properties JSONB"]
```

![Ticket properties rail rendering live computed custom field values](images/36-rail-custom-fields.png)

### Tier A: WebAssembly Runtime (`Wasmtime`)
- Executes compiled WebAssembly modules in-process in under a millisecond.
- Zero capability to open network sockets, touch host filesystems, or spawn subprocesses.
- Hard 16 MB memory cap and instruction fuel limits prevent infinite loops.

### Tier B: Hardened Container Jail (`nsjail`)
- Isolates execution inside Linux kernel namespaces (`CLONE_NEWPID`, `CLONE_NEWNET`, `CLONE_NEWNS`).
- Mounts the root filesystem strictly read-only.
- Disables networking completely by default (`CLONE_NEWNET`).
- Enforces cgroup resource limits (`512 MB` RAM, `5-second` wall-clock timeout).

---

## Ephemeral Scoped Tokens and Tiered Privilege Escalation

Custom scripts sometimes need to read broader project or workspace metadata. To block lateral privilege escalation:

```mermaid
sequenceDiagram
    autonumber
    actor Script as Custom Scripted Field
    participant Gate as Authorization Gate
    participant Admin as Server/Workspace Admin (AAL2)
    participant TokenService as Ephemeral Token Minter

    Note over Script,TokenService: Default Execution - Project Scoped
    Script->>Gate: Execute with default Project-scoped ephemeral token
    
    Note over Script,TokenService: Escalation Request - Workspace or Server
    Script->>Gate: Request Escalated Scope (WORKSPACE or SERVER)
    Gate->>Admin: Display Blast Radius Warning Banner
    Admin->>Gate: Cryptographic Signature with AAL2 Confirmation
    Gate->>TokenService: Mint Time-Limited Ephemeral Escalated Token
    TokenService-->>Script: Deliver Ephemeral Token for Execution
```

1. **Ephemeral Project Tokens:** By default, scripts execute with an ephemeral API token restricted strictly to the current **Project** and invoking user permissions.
2. **Cryptographic Privilege Escalation:** Requesting **Workspace** or **Server** scope (or Project/Server Admin service-principal credentials) displays an unmissable blast-radius warning banner and requires explicit AAL2 sign-off by an administrator of that target tier.

![Custom Fields Escalation studio showing dual-control approval banner and pending status](images/slice5-custom-fields-escalation-dual-control-desktop-1440x900-light.png)

![Escalation and Security Approvals panel requiring explicit acknowledgement before approving WORKSPACE scope](images/52-custom-fields-dual-control.png)

### Dual-Control Principle
To enforce SOC 2 and ISO 27001 separation of duties:
- A project administrator can author and request an escalated field.
- A distinct, independent administrator holding target-tier authority must review the blast radius and complete AAL2 step-up verification before activation.
- All escalation grants write SHA-256 manifest digests into `audit_ledger`.

---

## Admin Escalation & Sandbox Approvals

Elevated capabilities such as Tier B (`nsjail`) outbound allowlisted proxies, ephemeral scratch storage, or cross-project/server data queries pass through the **Admin Escalation & Security Approvals** state machine managed by `EscalationApprovalPanel`:

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Project Developer / Admin
    participant Panel as EscalationApprovalPanel (UI)
    participant API as Custom Fields API (/api/v1)
    participant Approver as Distinct Tier Approver (AAL2)
    participant Sandbox as Tier B Sandbox (nsjail)

    Dev->>Panel: Define Tier B script needing egress or workspace scope
    Dev->>Panel: Submit Escalation Request with justification
    Panel->>API: POST /approvals (records manifest SHA-256, status PENDING)
    Note over Panel,Approver: Dual-Control and Scope Matrix Evaluation
    Approver->>Panel: Inspect blast radius, manifest digest, and justification
    Approver->>Panel: Complete AAL2 step-up verification
    Approver->>API: POST /approvals/:id/approve (signs SHA-256 digest)
    API-->>Sandbox: Authorize time-bounded execution token with nsjail flags
    Note over Panel,Sandbox: Script tampering auto-revokes approval immediately
```

### The Approval Lifecycle

1. **`Default` (No Approval Needed):** Standard Tier A (`Wasmtime`) or Safe Formula fields running with Project scope and Invoking User credentials require no escalation.
2. **`Pending Approval`:** Escalated scopes (`WORKSPACE`, `SERVER`) or elevated credentials (`PROJECT_ADMIN_SP`, `SERVER_ADMIN_SP`) pause execution in `PENDING` until an authorized approver reviews the request.
3. **`Pending Second Approver`:** Server-wide scope or Server Admin service principals require a second distinct administrator sign-off.
4. **`Approved`:** After AAL2 verification and blast-radius acknowledgement, the signed `manifest_sha256` activates execution.
5. **`Revoked`:** Any edit to script source, output schema, egress allowlist, Wasm binary, or target scope invalidates `manifest_sha256`, automatically transitioning status to `REVOKED` and halting execution until re-approved.

### Cryptographic Signature & Integrity Requirements

- **Manifest SHA-256 Binding:** Every approval binds cryptographically to `manifest_sha256` covering script source, tier, credential mode, target scope, egress allowlist, output format metadata, and `wasm_module_sha256`.
- **AAL2 Re-Authentication:** Approving an escalation triggers an interactive WebSudo AAL2 challenge (Passkey or TOTP).
- **Anti-Tamper Auto-Revocation:** Before invocation, the dispatcher recomputes the manifest hash; any mismatch aborts immediately with `MANIFEST_MISMATCH`.
- **Audit Ledger Logging:** All requests, approvals, and auto-revocations append immutable entries to `audit_ledger`.

### Tier B (`nsjail`) Network and Filesystem Policies

| Sandbox Capability | Default Execution | Approved Escalated Execution |
| :--- | :--- | :--- |
| **Network Egress** | Disabled (`CLONE_NEWNET`) | Explicit allowlisted egress proxies with mTLS authentication |
| **Filesystem Access** | Read-only root mount | Isolated ephemeral scratch mount shredded on completion |
| **Credential Mode** | Invoking user token | Project Admin or Server Admin Service Principal (Dual-Control) |
| **Target Scope** | Project-only metadata | Workspace or Server metadata with rate limiting and audit logging |

---

## Wasm Module SHA-256 Binding and Manifest Integrity

Under `kanban/custom_fields/manifest.py`, `compute_field_manifest_sha256` includes the compiled binary hash `wasm_module_sha256` inside the canonical signed dictionary:

```python
canonical_manifest = {
    "credential_mode": credential_mode,
    "egress_allowlist": sorted(egress_allowlist),
    "output_format": output_format,
    "output_format_metadata": output_format_metadata,
    "script_source": script_source,
    "target_scope": target_scope,
    "tier": tier,
    "wasm_module_sha256": wasm_module_sha256,
}
```

### PostgreSQL Tamper-Revocation Trigger
When a field definition changes (`spec_changed = True` in `kanban/custom_fields/service.py`), the database trigger `custom_field_manifest_tamper_revoke` automatically revokes active escalations (`status = 'REVOKED'`, `revoked_reason = 'MANIFEST_SHA256_CHANGED'`) so an attacker or editor cannot swap in a modified Wasm binary under an old approval.

---

## Test-Execute Security and Re-entrancy Protection

### Administrative Access Control
`POST /api/v1/projects/{project}/custom-fields/test-execute` enforces `PROJECT_ADMIN` membership with active AAL2 (`CustomFieldDefinitionService.require_admin_and_aal2`). AAL1 callers receive `403 AAL2_REQUIRED`, and unapproved Wasm hashes return `404 WASM_MODULE_NOT_FOUND`.

### Re-entrancy and Recursion Blocking
To stop custom scripts or workflow hooks from calling privileged execution endpoints recursively, `ScriptDepthGuardMiddleware` (`kanban/api/middleware/script_depth.py`) inspects `X-Kanban-Script-Depth` headers fail-closed. Duplicate headers, non-digit values, or any `depth >= 1` attempting to reach blocked execution paths are rejected with HTTP `409 SCRIPT_RECURSION_BLOCKED`:
- `/api/v1/issues/[^/]+/custom-fields/[^/]+/execute`
- `/api/v1/issues/[^/]+/transitions`
- `/api/v1/issues/[^/]+/(?:transition|begin-work|complete-work)`
- `/api/v1/projects/[^/]+/custom-fields/test-execute`
- `/api/v1/projects/[^/]+/workflow-hooks/dry-run`
- `/mcp(?:/.*)?`

---

## Formula AST Execution Bounds (Denial-of-Service Defense)

Safe formula evaluation (`kanban/custom_fields/executor.py`) enforces static and runtime bounds before and during AST execution:

### Static AST Complexity Checks
`_check_formula_ast_bounds` validates the parsed AST before evaluation:
- **Node Count Limit:** Total AST nodes `<= 64`.
- **Depth Limit:** Maximum AST nesting depth `<= 8`.
- Formulas exceeding either cap return `None` (`test-execute` returns HTTP `200` with `status="ERROR", value=null`).

### Arithmetic and Allocation Bounds
- **Power Operator (`ast.Pow`):** Exponents capped at `<= 64`, base values capped at `abs(base) <= 1_000_000`, and division errors such as `0 ** -1` return `None`.
- **Multiplication Operator (`ast.Mult`):** Sequence repetition (`'A' * 1000000`) is capped at `4096` elements or characters.
- **Attribute Access (`ast.Attribute`):** Python object introspection (`__class__`, `__mro__`, `__subclasses__`) is blocked; only dictionary key lookups (`dict.get` / `dict[...]`) are allowed.

---

## Global ASGI JSON Limits Middleware

`JsonLimitsMiddleware` (`kanban/api/middleware/json_limits.py`) validates inbound payloads at the ASGI boundary before FastAPI or Pydantic buffering:

```mermaid
flowchart TD
    Client["Client / External Agent"] -->|"HTTP / JSON Payload"| JsonMiddleware["JsonLimitsMiddleware (ASGI)"]
    JsonMiddleware -->|"1. Size Check"| SizeCheck{"Within Route Cap?"}
    SizeCheck -->|"No"| R413["413 PAYLOAD_TOO_LARGE"]
    SizeCheck -->|"Yes"| SurrogateCheck{"UTF-16 Lone Surrogates?"}
    SurrogateCheck -->|"Yes"| R422S["422 INVALID_UTF8_SURROGATE"]
    SurrogateCheck -->|"No"| IterativeParser{"Iterative JSON Scanner"}
    IterativeParser -->|"Depth > 32"| R422D["422 JSON_DEPTH_EXCEEDED"]
    IterativeParser -->|"Keys > 5000"| R422K["422 JSON_KEYS_EXCEEDED"]
    IterativeParser -->|"Valid"| Router["FastAPI Router"]
```

### Streaming Body Size Caps
- **Default API Cap:** `2 MiB` (`2,097,152` bytes) for standard JSON endpoints.
- **Icon & Avatar Uploads:** `2 MiB + 64 KiB` (`2,162,688` bytes) for workspace/project icons and `/api/v1/auth/me/avatar`.
- **Attachments & Imports:** `25 MiB` (`26,214,400` bytes) for `/api/v1/(projects|issues)/[^/]+/attachments`, `/api/v1/attachments/upload`, and `/api/v1/admin/imports/*` (plus `/api/v1/admin/import/plane/*`).
- **Encrypted Backup Restores:** `512 MiB + 64 KiB` for `/api/v1/admin/standalone/(restore|backup/verify)`.
- Requests exceeding their route ceiling fail immediately with HTTP `413 PAYLOAD_TOO_LARGE`.

### UTF-16 Lone-Surrogate Rejection
Incoming bodies containing unpaired UTF-16 surrogate code points (`0xD800` through `0xDFFF`) fail immediately with HTTP `422 INVALID_UTF8_SURROGATE`.

### Non-Recursive Iterative Structural Validation
For `application/json`, `text/json`, `application/x-json`, and `+json` payloads, an iterative byte/character scanner enforces limits without recursive stack frames:
- **Maximum Nesting Depth:** `MAX_JSON_DEPTH = 32` -> returns HTTP `422 JSON_DEPTH_EXCEEDED`.
- **Maximum Key Count:** `MAX_JSON_KEYS = 5000` -> returns HTTP `422 JSON_KEYS_EXCEEDED`.
- **Non-JSON Passthrough:** Multipart binary streams, SSE, and static assets bypass JSON structural scanning.

---

## Client-Side Safe JSON and Trusted Types

Browser defenses (`kanban/web/`) mirror backend invariants:

### Safe JSON Parsing (`safeJsonParse`)
In `kanban/web/src/utils/safeJson.ts`, `safeJsonParse` strips `__proto__`, `constructor`, and `prototype` keys during `JSON.parse` (used across `draftsStore.ts` and `CustomFieldDefinitionEditor.tsx`) to block client-side prototype pollution:

```typescript
export function safeJsonParse<T = unknown>(text: string): T {
  return JSON.parse(text, (key, value) => {
    if (key === '__proto__' || key === 'constructor' || key === 'prototype') {
      return undefined;
    }
    return value;
  });
}
```

### Unified Trusted Types Policy
In `kanban/web/src/editor/clipboard/trustedTypes.ts`, the `kanban-sanitizer` and `dompurify` Trusted Types policies pass all HTML through `DOMPurify.sanitize(html, { RETURN_TRUSTED_TYPE: false })` before creating `TrustedHTML` objects.

---

## Verification and Audit Matrix

| Security Layer | Implementation File | Verification Test | Expected Defense Behavior |
| :--- | :--- | :--- | :--- |
| **Wasm Hash Binding** | `kanban/custom_fields/manifest.py` | `test_manifest_and_formula_security.py` | Changing `wasm_module_sha256` updates `manifest_sha256` and revokes approvals via `custom_field_manifest_tamper_revoke`. |
| **Admin `test-execute` Gate** | `kanban/api/v1/custom_field_execution.py` | `test_manifest_and_formula_security.py` | Non-admin returns `403 INSUFFICIENT_CAPABILITY`; AAL1 returns `403 AAL2_REQUIRED`; unapproved Wasm returns `404 WASM_MODULE_NOT_FOUND`. |
| **Script Depth Guard** | `kanban/api/middleware/script_depth.py` | `test_script_depth_middleware.py` | Re-entrant execution, transitions, or `/mcp` calls return `409 SCRIPT_RECURSION_BLOCKED`. |
| **AST Node & Depth Bounds** | `kanban/custom_fields/executor.py` | `test_manifest_and_formula_security.py` | Nodes > `64` or depth > `8` return `None` (`status="ERROR", value=null`). |
| **AST Math & Sequence Bounds** | `kanban/custom_fields/executor.py` | `test_safe_formula_unit.py` | `ast.Pow` bounded to `64`; `0 ** -1` returns `None`; sequence mult capped at `4096`; dict-only attributes. |
| **ASGI Size Caps** | `kanban/api/middleware/json_limits.py` | `test_json_limits_middleware.py` | Payloads exceeding route caps (`2 MiB` / `25 MiB` / `512 MiB`) return `413 PAYLOAD_TOO_LARGE`. |
| **ASGI Surrogate Rejection** | `kanban/api/middleware/json_limits.py` | `test_json_limits_middleware.py` | Lone surrogates `0xD800..0xDFFF` return `422 INVALID_UTF8_SURROGATE`. |
| **ASGI JSON Depth / Keys** | `kanban/api/middleware/json_limits.py` | `test_json_limits_middleware.py` | Depth > `32` returns `422 JSON_DEPTH_EXCEEDED`; keys > `5000` return `422 JSON_KEYS_EXCEEDED`. |
| **Client Safe JSON** | `kanban/web/src/utils/safeJson.ts` | `safeJson.test.ts` | Strips `__proto__`, `constructor`, `prototype` keys to stop prototype pollution. |
| **Client Trusted Types** | `kanban/web/src/editor/clipboard/trustedTypes.ts` | `trustedTypes.test.ts` | Enforces `DOMPurify.sanitize` across `createHTML` sinks. |
