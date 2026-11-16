# Admin Custom Scripted Fields and Sandboxed Execution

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

![Custom Fields Studio and Escalation Banner](images/14-custom-fields-studio.png)

### Studio Capabilities
- **Field Types:** String, Integer, Float, Boolean, Date, Multi-Select, and Dynamic Computed Script.
- **Execution Engine Selection:** Choose between lightweight WebAssembly (Wasmtime) or isolated containerized scripts (nsjail).
- **Execution Badging (`🧪`):** Computed fields render a subtle test tube (`🧪`) glyph on the ticket properties rail, showing real-time computation status and latency.

---

## Multi-Tier Execution Sandbox Architecture

When a work item is created or updated, active custom field scripts are executed within an isolated multi-tier sandbox:

```
[ Work Item Updated: State / Properties Changed ]
                        |
                        v
+---------------------------------------------------------------+
|                      Sandbox Dispatcher                       |
+---------------------------------------------------------------+
           |                                        |
           v (Lightweight Math / Strings)           v (Complex Logic / Scripts)
+----------------------------------+     +----------------------------------+
|      Tier A: Wasmtime Engine     |     |       Tier B: nsjail Runner      |
|  - In-process WebAssembly        |     |  - Hardened Linux namespace jail |
|  - Sub-millisecond execution     |     |  - Memory capped at 512 MB       |
|  - Zero OS syscall capability    |     |  - CPU execution limit: 5 sec    |
|  - Memory capped at 16 MB        |     |  - Zero network routing          |
+----------------------------------+     +----------------------------------+
                        |                                   |
                        +-----------------+-----------------+
                                          |
                                          v
+---------------------------------------------------------------+
|                  Computed Field Value Returned                |
|  - Value verified against schema definition                   |
|  - Recorded in work item properties JSONB                     |
+---------------------------------------------------------------+
```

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

1. **Ephemeral Project Tokens:** By default, every script executes using an ephemeral API token scoped strictly to the current **Project**. It cannot read data from other projects or workspace settings.
2. **Cryptographic Privilege Escalation:** If a script requires broader access (such as reading data across the entire **Workspace** or querying **Server** configuration):
   - The script must request an escalated token scope.
   - The UI displays an unmissable administrative warning banner detailing the blast radius.
   - The escalation must be signed with cryptographic approval by an administrator possessing authority over that target tier.
   - Scripts can never escalate to Server Admin privileges without explicit multi-factor confirmation.
