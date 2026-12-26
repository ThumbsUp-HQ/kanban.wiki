# Network Isolation and STRIDE Threat Model

Enterprise security review boards need verifiable proof of how every network hop, secret, and subprocess is isolated before approving a self-hosted tool. This architecture reference maps 👍kanban's five isolated container networks, `A1` through `A6` cryptographic asset controls, `E1` through `E8` entry-point trust boundaries, and verified STRIDE mitigations.

---

## Overview

Security is Priority 0 in 👍kanban. Rather than relying on perimeter firewalls or enterprise-only add-ons, 👍kanban enforces defense-in-depth across every layer of the stack:
1. Every input is hostile.
2. Every external dependency is untrusted.
3. Every component boundary fails closed.
4. PostgreSQL Row-Level Security (`FORCE RLS`) is the authorization bedrock.
5. Sensitive operations leave immutable forensic audit trails.

---

## 1. Network Trust Boundaries and System Architecture

The platform partitions execution across five distinct container network trust boundaries:

```text
[ External Wire / Browsers / Agents ]
                 |
                 v
        +------------------+
        |   1. edge_net    |  TLS 1.3 termination, CSRF validation, WebAuthn Relying Party
        +------------------+
                 |
                 v (Unix socket / HTTP)
        +------------------+
        |   2. app_net     |  Uvicorn (UID 65532, setpriv drop), FastAPI, RLS session binding
        +------------------+
          |              |
          | (Unix socket)| (nsjail CLI / IPC)
          v              v
+------------------+   +------------------+
|   3. data_net    |   |  4. sandbox_net  |  Tier B nsjail containers, network-isolated,
| PostgreSQL Unix  |   |                  |  MS_RDONLY repo mounts, secret whiteouts
| socket, FORCE RLS|   +------------------+
+------------------+
          |
          v (Outbound TLS via Outbound Secret Scrubber)
+------------------+
|5. egress_llm_net |  OpenAI, Gemini, Ollama API egress
+------------------+
```

### System-Wide Trust Boundary Architecture

```mermaid
flowchart TD
    subgraph E1["E1: Edge Reverse Proxy (Caddy :443 / :8444)"]
        Edge443["Public Port :443 - TLS 1.3, CSP, Rate Limits"]
        Edge8444["Dedicated Port :8444 - mTLS Runner PoP"]
    end

    subgraph E2["E2: Primary Web and REST ASGI App (create_app)"]
        PublicAPI["Public and Auth Routes - /api/v1/auth, /oauth"]
        TenantAPI["Tenant REST Routes - /api/v1/issues, /docs"]
        AdminAPI["Admin Routes - /api/v1/admin/* with require_admin_aal2"]
    end

    subgraph E3["E3: Dedicated Internal Service ASGI App (create_internal_app)"]
        InternalIntrospect["/internal/v1/mcp/introspect"]
        InternalEphemeral["/internal/v1/mcp/ephemeral-tokens/*"]
    end

    subgraph E4["E4: Realtime Multiplexers and Runner Channels"]
        WebSockets["/ws - Max 16 conns/user, Origin Check"]
        SSEStream["/sse - Last-Event-ID, EventSource"]
        RunnerWS["/api/v1/agent-runners/ws - mTLS Hardware PoP"]
    end

    subgraph E5["E5: 3-Surface MCP Gateway (create_mcp_app, 25 Tools Total)"]
        MCPAgent["/mcp/agent - 10 Execution and QA Tools"]
        MCPDocs["/mcp/docs - 3 Knowledge Tools: search, create, update"]
        MCPAdmin["/mcp/admin - 12 Tools, 2-Stage Confirmation"]
    end

    subgraph E6["E6: Sandboxes and Agent Harnesses"]
        WasmRunner["TierAWasmRunner - Wasmtime Runtime"]
        NsjailRunner["TierBNsjailRunner - Linux User Namespaces"]
        EgressProxy["TokenInjectingEgressProxy - Secret Scrubber"]
        PdfSanitizer["PDF Sanitizer Subprocess"]
    end

    subgraph E7["E7: Media Proxy and Importers/Exporters"]
        MediaProxy["/api/v1/media-proxy - HMAC, DNS-Pinned SSRF Defense"]
        Attachments["/api/v1/projects/{p}/attachments - CAS Storage"]
        AdminMigrations["/api/v1/admin/imports/* and /exports/portable"]
    end

    subgraph E8["E8: Operator and Agent CLIs"]
        KanbanCtl["kanban-ctl - Admin and DB Migrations"]
        KanbanAgent["kanban-agent - CLI Pipe and Workflow Harness"]
        LlmsCatalog["/llms.txt - Capability and Skills Catalog"]
    end

    subgraph Storage["PostgreSQL 16 Universal Object Graph"]
        RLSSession["kanban_app - FORCE ROW LEVEL SECURITY, NOBYPASSRLS"]
        AuditLedger["Immutable Activity and Audit Ledger - Crypto-Shredded"]
    end

    Edge443 --> PublicAPI
    Edge443 --> TenantAPI
    Edge443 --> AdminAPI
    Edge443 --> WebSockets
    Edge443 --> SSEStream
    Edge443 --> MCPAgent
    Edge443 --> MCPDocs
    Edge443 --> MCPAdmin
    Edge443 --> MediaProxy
    Edge443 --> Attachments
    Edge8444 --> RunnerWS

    TenantAPI --> Storage
    AdminAPI --> Storage
    MCPAgent --> Storage
    MCPDocs --> Storage
    MCPAdmin --> Storage
    InternalIntrospect --> Storage
    InternalEphemeral --> Storage
    WebSockets --> Storage

    MCPAgent -.-> E3
    TenantAPI -.-> WasmRunner
    TenantAPI -.-> NsjailRunner
    TenantAPI -.-> EgressProxy
    Attachments -.-> PdfSanitizer
```

---

## 2. Complete Asset Inventory Matrix (A1 - A6)

| Asset ID | Asset Name & Code Location | Classification | Cryptographic & Storage Protection | Lifecycle & Destruction | Blast Radius Mitigation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **A1** | **Root Cryptographic Keyring**<br/>`kanban/security/envelope.py`<br/>`kanban/security/service_auth.py`<br/>`kanban/settings.py` | Critical System Secret | `MASTER_KEK` / `KB_MASTER_KEK_B64` loaded from env or `0600` keyring file. HKDF-SHA256 derivation for subkeys (`kanban/internal-service-auth/v1`, `media-proxy/url`). `KB_AUTH_PEPPER` for Argon2id. | Ephemeral in-process memory. Key rotation supported via key versioning (`kid`). Backup encryption keys (`KBBAK1`) separate. | Compromise of KEK allows offline decryption of wrapped DEKs; mitigated by HSM/KMS envelope wrapping, zero disk persistence of plaintext DEKs, and separate HMAC peppers. |
| **A2** | **Envelope-Encrypted Tenant Secrets**<br/>`kanban/security/envelope.py`<br/>`database/models/auth.py` | High Tenant Secret | AES-256-GCM authenticated encryption per record using unique Data Encryption Keys (DEKs) wrapped by `MASTER_KEK`. Protects OAuth client secrets, LDAP bind passwords, AI provider keys, mTLS enrollment tokens, and webhook secrets. | Re-encrypted on key rotation. Instant crypto-shredding upon tenant workspace deletion by destroying record DEKs. | Compromise of a single DEK exposes only that specific secret record; adjacent tenant records remain encrypted under independent DEKs. |
| **A3** | **User Authentication & AAL2 Credentials**<br/>`database/models/auth.py`<br/>`kanban/auth/guards.py`<br/>`kanban/auth/mfa/` | High Identity Asset | Passwords hashed with Argon2id (`m=64MiB`, `t=3`, `p=4`) plus server pepper. WebAuthn Passkeys with hardware COSE public keys and monotonic signature counters (`rp.name = "👍kanban"`, strict ASCII FQDN `rp.id`). TOTP seeds encrypted under AES-256-GCM. OAuth 2.1 authorization codes (`S256` PKCE). | Sessions expire on idle timeout or explicit logout. AAL2 elevation valid for max 900 seconds (`ADMIN_AAL2_MAX_AGE_SECONDS`). Recovery codes single-use hashed. | Account takeover bounded by mandatory AAL2 for all `/api/v1/admin/*` routes; stolen password cannot execute administrative actions without second factor. |
| **A4** | **Scoped MCP API Keys & Ephemeral Tokens**<br/>`database/models/mcp_api_key.py`<br/>`kanban/security/boundary.py` | High Delegated Credential | Tokens hashed with SHA-256 (`token_hash`). Monotonic `Capability(IntFlag)` bitmask ceiling (`0x01`..`0xFF`), `SCOPE_CAPABILITY_MAP`, allowed project scope, tool allowlists, and optional `allowed_cidrs`. PostgreSQL `FORCE RLS` key-scoping (`app_credential_projects()`). | Short-lived ephemeral tokens (TTL <= 15m) tied to specific execution ID; instant revocation via `revoke_ephemeral_tokens_by_execution`. | Monotonic clamp ensures leaked token cannot exceed caller authority or configured CIDR/tool boundaries; explicit key scoping blocks cross-project exfiltration. |
| **A5** | **Universal Object Graph & Tenant Content**<br/>`database/models/` (101 ORM models)<br/>`kanban/attachments/pdf.py`<br/>`kanban/security/push_protection.py` | Confidential Tenant Asset | Canonical UTF-8 Markdown only. Strict lone-surrogate rejection (`INVALID_UTF8_SURROGATE`). Pre-persistence Shannon-entropy secret push protection. Quarantined CAS attachment storage. Subprocess active-content PDF sanitizer. Lease concurrency fencing. | Soft-delete with tombstoning followed by cryptographic purge via Invalid Object Link Auditor. Workload OIDC federation. DNS-pinned SSRF transport. | Cross-tenant bleed prevented by 100% PostgreSQL `FORCE ROW LEVEL SECURITY`. Anti-enumeration timing floors (25ms) normalize unreadable vs non-existent objects. |
| **A6** | **Authorization Graph & Forensic Audit Ledger**<br/>`database/models/audit_ledger.py`<br/>`database/session.py`<br/>`kanban/security/audit_crypto_shred.py` | Integrity & Compliance Asset | PostgreSQL Row-Level Security policies (`FORCE RLS`, `NOBYPASSRLS`). Effective Resource Access (`ERA`) cache. Append-only `audit_ledger` and `activity` streams with cryptographic event hashing and tenant-scoped crypto-shredding keys. | Immutable append-only ledger. Right-to-be-forgotten / GDPR compliance implemented via targeted DEK shredding without breaking hash continuity. | Unauthorized log modification prevented by immutable database triggers and append-only constraints; attribution guaranteed by cryptographic principal binding. |

---

## 3. Complete Entry Point & Trust Boundary Catalog (E1 - E8)

### E1 - Reverse Proxy Boundary
- **Code & Config:** `deploy/caddy/Caddyfile`, `deploy/standalone/Caddyfile`
- **Network Interfaces:** External TCP `:443` (HTTPS / WSS / HTTP/3), External TCP `:8444` (Dedicated Runner mTLS).
- **Security Invariants:**
  - TLS 1.3 mandatory with modern cipher suites.
  - Strict Content-Security-Policy (CSP) with Trusted Types (`require-trusted-types-for 'script'; trusted-types kanban-sanitizer dompurify`).
  - HSTS (`max-age=63072000; includeSubDomains`), `nosniff`, `frame-ancestors 'none'`, and `no-referrer`.
  - Strips all client-supplied internal identity headers (`X-Client-Cert-*`, `X-KB-Service-Principal`, `X-KB-Internal-*`) on port `:443`.
  - Drops external requests to `/internal/*` and `/api/v1/internal/*` with HTTP `404`.
  - Port `:8444` enforces mandatory mutual TLS client certificate verification (`client_auth { mode require }`) forwarding exclusively to runner endpoints.

### E2 - Primary Public Web & REST ASGI Application
- **Code & Config:** `kanban/app.py:create_app`, `kanban/api/v1/`, `kanban/auth/`
- **Endpoints:** `332` OpenAPI 3.1 paths (`439` operations, `469` schemas) across `/api/v1/*`, `/oauth/*`, `/.well-known/*`.
- **Security Invariants:**
  - Explicit dependency-level authentication (`Depends(get_principal)`).
  - Every administrative route under `/api/v1/admin/*` MUST declare `Depends(require_admin_aal2)` (`assert_admin_routes_protected`).
  - RFC 7807 problem details returned for all errors, preventing stack trace or internal state leakage.
  - Rate limiting enforced on authentication, media proxy, webhooks, and search endpoints.
  - `ETag` and `If-Match` optimistic concurrency control on entity mutation endpoints.

### E3 - Dedicated Internal Service ASGI Application
- **Code & Config:** `kanban/app.py:create_internal_app`, `kanban/api/internal/`
- **Endpoints:** `/internal/v1/mcp/introspect`, `/internal/v1/mcp/ephemeral-tokens`, `/internal/v1/mcp/ephemeral-tokens/by-execution/{id}/revoke`.
- **Security Invariants:**
  - Completely isolated from edge routing (zero reverse-proxy exposure; dropped with `404` at Caddy).
  - Enforces `verify_internal_service_auth` on 100% of routes: validates `X-KB-Internal-Timestamp` (clock skew <= 300s) and `X-KB-Internal-Signature` (HMAC-SHA256 computed with HKDF-derived key `kanban/internal-service-auth/v1`).
  - Used strictly for inter-service communication between MCP server containers and core API.

### E4 - Realtime Multiplexers & Runner Channels
- **Code & Config:** `kanban/api/ws.py`, `kanban/api/sse.py`, `kanban/api/v1/remote_runners.py`
- **Endpoints:** `/ws`, `/api/v1/ws`, `/sse`, `/api/v1/agent-runners/ws`.
- **Security Invariants:**
  - `/ws` and `/sse`: Enforce origin validation against `settings.allowed_origins` and authenticated session resolution. Connection pool capped at 16 concurrent WebSockets per user (`WS_CLOSE_CONNECTION_LIMIT`). Frame size capped at 64 KiB (`WS_CLOSE_FRAME_TOO_LARGE`).
  - `/api/v1/agent-runners/ws`: Dedicated distributed runner channel. Authenticates peer mTLS certificate fingerprint, verifies non-revoked runner registration, and executes cryptographic challenge Proof-of-Possession (PoP) before accepting runner workloads.

### E5 - 3-Surface Model Context Protocol (MCP) Gateway
- **Code & Config:** `mcp/app.py:create_mcp_app`, `mcp/protocol/handler.py`, `mcp/surfaces/`
- **Surfaces & Endpoints (25 Tools Total):**
  - `/mcp/agent` (and scoped sub-routes `/w/{workspace}/p/{project}`): `10` cohesive execution and QA tools (`search_tickets`, `read_ticket`, `create_ticket`, `update_ticket`, `begin_work`, `transition_ticket`, `complete_work`, `add_comment`, `link_objects`, `update_workpad`) kept compact (~1,760 tokens).
  - `/mcp/docs` (and scoped sub-routes): `3` surgical knowledge tools (`search`, `create`, `update`).
  - `/mcp/admin` (and scoped sub-routes): `12` intent-based administrative governance tools requiring 2-stage destructive confirmation.
  - `/.well-known/oauth-protected-resource/*`: RFC 9728 discovery metadata.
- **Security Invariants:**
  - `McpAuthMiddleware`: Validates Bearer API keys and ephemeral tokens via internal introspection.
  - `CredentialBoundary`: Clamps tool availability and data access to key capability mask and allowed projects, enforced natively at both MCP dispatch and PostgreSQL `FORCE ROW LEVEL SECURITY`.

### E6 - Sandboxes & Agent Harnesses
- **Code & Config:** `kanban/sandbox/`, `agent/harnesses/`, `kanban/attachments/pdf.py`
- **Engines:**
  - `TierAWasmRunner` (`wasm_runner.py`): In-process Wasmtime engine executing validated WebAssembly custom field formulas and transition helpers with strict memory and instruction limits.
  - `TierBNsjailRunner` (`nsjail_runner.py`): Linux user/net namespace container sandbox with zero network access, read-only mounts, and secret whiteout masks over credentials.
  - `TokenInjectingEgressProxy` (`egress_proxy.py`): Managed HTTP outbound proxy injecting ephemeral secrets for third-party tools while scrubbing credentials from responses.
  - `cli_pipe.py`: Zero-shell `execve` stdin/stdout harness executing CLI agents (`agy -p`, `codex exec -s read-only -`) using random nonce delimiters (`<<<UNTRUSTED_TICKET_DATA_{nonce}>>>`).
  - `pdf.py`: Subprocess PDF active-content sanitizer running bounded inspection (timeout <= 3.0s) stripping dangerous PDF objects (`/JS`, `/Launch`, `/OpenAction`).

### E7 - Media Proxy, Attachments & Importers/Exporters
- **Code & Config:** `kanban/api/v1/media_proxy.py`, `kanban/api/v1/attachments.py`, `kanban/api/v1/admin/imports.py`, `kanban/api/v1/admin/exports.py`, `kanban/api/v1/reports.py`
- **Endpoints:** `/api/v1/media-proxy`, `/api/v1/projects/{project_ref}/attachments`, `/api/v1/admin/imports/*`, `/api/v1/admin/exports/portable`, `/api/v1/reports/*`.
- **Security Invariants:**
  - Media Proxy: HMAC-SHA256 signed external image URLs. DNS-pinned cookieless socket transport blocking loopback, RFC 1918, link-local, and cloud metadata (`169.254.169.254`). Maximum pixel decompression limit (`40,000,000` pixels).
  - Attachments: Quarantined Content-Addressable Storage (CAS), SVG disinfection (billion-laughs DAG limits), PDF active-content sanitization, and sandboxed download headers (`default-src 'none'; sandbox; attachment`).
  - Importers & Exporters: Rate-limited, administrative AAL2-only, DefusedXML parsing, CSV formula-injection defense (`=`, `+`, `-`, `@`, `\t`, `\r` escaping).
  - Reports: SSTI-hardened Jinja2 sandbox blocking attribute access (`_`, `mro`, `subclasses`, `globals`, `builtins`).

### E8 - Operator & Agent CLIs
- **Code & Config:** `pyproject.toml`, `kanban/cli/ctl.py`, `agent/cli.py`, `mcp/cli/main.py`, `deploy/standalone/entrypoint.py`
- **Commands:** `kanban-ctl`, `kanban-agent`, `kanban-cli`, `/llms.txt`.
- **Security Invariants:**
  - `kanban-ctl`: Administrative CLI for migrations, diagnostics, and tenant management; drops privileges when possible and refuses dangerous operations without explicit confirmation flags.
  - `kanban-agent`: CLI runner supporting local offline validation (`kanban-agent validate-*`) with deterministic AI response fixtures.
  - Standalone Bootstrap: Generates single-use setup token (`/run/kanban/setup_token`) with 60-minute expiry; enforces UID `65532` capability drop and Unix socket database communication.
  - `/llms.txt`: Machine-readable capability and skills catalog served with strict read-only caching headers.

---

## 4. Comprehensive STRIDE Threat Mitigation Matrix

| STRIDE Category | Threat Vector | Affected Asset / Entry Point | Architectural Defense & Invariant | Verification Gate |
| :--- | :--- | :--- | :--- | :--- |
| **Spoofing** | Forged internal service requests to introspect or mint tokens | A1, A4 / E3 (`/internal/*`) | HMAC-SHA256 signature verification (`X-KB-Internal-Signature`, `X-KB-Internal-Timestamp` <= 300s skew) using HKDF domain subkey `kanban/internal-service-auth/v1`. Edge proxy drops `/internal/*` with `404`. | `kanban/tests/security/test_internal_route_isolation.py` |
| **Spoofing** | Stolen or replayed administrative credentials | A3 / E2 (`/api/v1/admin/*`) | Multi-Card AAL2 enforcement: mandatory WebAuthn/Passkey or TOTP second factor within 900s. Passkeys bound to strict ASCII FQDN `rp.id`. Single-use recovery codes. | `kanban/tests/security/test_admin_routes_protected.py` |
| **Spoofing** | Rogue distributed runner impersonation | A2 / E4 (`/api/v1/agent-runners/ws`) | Dedicated port `:8444` with TLS 1.3 client authentication (`client_auth { mode require }`), hardware-bound certificate fingerprint check, and cryptographic challenge Proof-of-Possession. | `kanban/tests/runners/test_remote_runners.py` |
| **Tampering** | Unauthorized mutation of tenant issues or docs | A5 / E2, E5 | PostgreSQL `FORCE ROW LEVEL SECURITY` on 100% of tenant tables. Zero-context fail-closed sessions. `ETag` and `If-Match` optimistic concurrency check. | `database/tests/test_p1_14_rls_catalog.py` |
| **Tampering** | Forged agent transition approvals or CLI injection | A5 / E6 (`cli_pipe.py`) | Zero-shell `execve` argv execution (never `/bin/sh`). Random nonce delimiter wrapping (`<<<UNTRUSTED_TICKET_DATA_{nonce}>>>`). Cryptographic `verdict_nonce` validation. | `agent/tests/cli/test_cli_policy.py` |
| **Tampering** | Committing cleartext secrets into tickets or stickies | A1, A2 / E2, E5 | Pre-persistence Shannon-entropy push protection scanning all incoming Markdown for high-entropy tokens and API keys prior to database write. | `kanban/tests/security/test_push_protection.py` |
| **Repudiation** | Denying ticket modifications or deletion | A6 / E2, E5 | Append-only immutable `audit_ledger` and `activity` streams recording actor principal ID, event type, timestamp, and object links with cryptographic hash chaining. | `kanban/tests/security/test_audit_crypto_shred.py` |
| **Information Disclosure** | Cross-tenant data leakage via ID enumeration | A5 / E2 | Uniform RFC 7807 `404 Not Found` responses for both unauthorized and non-existent entities. Synthetic 25ms timing floors (`timing_floor`) neutralizing timing side-channels. | `kanban/tests/api/test_anti_enumeration.py` |
| **Information Disclosure** | Autonomous agent reading private docs and leaking to public tickets | A4, A5 / E5 (`/mcp/agent`) | Explicit `CredentialBoundary` Key Scoping: project-scoped keys restricted at both MCP dispatch and PostgreSQL `FORCE RLS` row level. | `kanban/tests/security/test_scoped_key_no_read_taint.py` |
| **Information Disclosure** | Outbound AI provider prompts leaking internal secrets | A1, A2 / E6 (`egress_llm_net`) | `OutboundSecretScrubber` scans all payloads leaving the application boundary, redacting API keys, session HMACs, and private PEM blocks. | `kanban/tests/security/test_scrubber.py` |
| **Denial of Service** | Billion-laughs XML attacks or decompression bombs | A5 / E7 (Attachments, PDF) | SVG parser enforces maximum DAG depth <= 5 and max 500 expanded nodes. PDF active-content analyzer caps file size at 25 MiB, Flate expansion ratio at 100x, and decompressed bytes at 100 MiB. | `kanban/tests/attachments/test_pdf.py` |
| **Denial of Service** | WebSocket connection exhaustion or token starvation | A4 / E4 (`/ws`) | Client connection limits (max 16 concurrent WebSockets per user), 64 KiB frame size caps, client IP rate limiting, and token budget enforcers. | `kanban/tests/realtime/test_ws_limits.py` |
| **Elevation of Privilege** | Scoped API key attempting to access unauthorized projects or tools | A4 / E5 | Monotonic `CredentialBoundary` ceiling: bitwise AND between issuer capabilities and token mask; strict project and tool allowlist filtering. | `kanban/tests/security/test_mcp_scopable_keys.py` |
| **Elevation of Privilege** | Custom scripted fields escaping container host | A1 / E6 (Sandboxes) | Tier A Wasmtime sandbox with bounded fuel/memory. Tier B nsjail sandbox with Linux user/net namespaces, read-only mounts, and secret whiteout masks. | `kanban/tests/sandbox/test_nsjail.py` |
