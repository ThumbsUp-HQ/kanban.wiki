# [Architectural] Zero-Trust Service Auth, Headless Workload OIDC, and CredentialBoundary Enforcement Guide

Authoritative architectural reference and implementation guide for internal HKDF-HMAC service authentication, headless CI/CD workload identity federation (RFC 8693), and monotonic CredentialBoundary Row-Level Security isolation.

---

## 1. Zero-Trust Security Philosophy: The Hostile Wire

In traditional enterprise software, internal service-to-service communication is frequently treated with implicit trust: once an HTTP request crosses the outer perimeter firewall, backend services assume callers are authentic based on unvalidated network location or spoofable HTTP headers (`X-Forwarded-For`, `X-Client-Cert`).

👍kanban rejects this perimeter security model under Security Priority #0. Every packet is treated as originating from a hostile wire:
1. **Zero Implicit Trust:** No service endpoint trusts caller identity based on IP address, internal Docker network topology, or unverified HTTP headers.
2. **Cryptographic Proof of Identity:** Every inter-service invocation must present verifiable cryptographic proof: either an HMAC-SHA256 signature derived via HKDF from a hardware-backed master key, or a verified mutual TLS (mTLS) client certificate extracted from the raw TLS handshake.
3. **Least Privilege by Default:** Ephemeral tokens issued to autonomous agents and automated workloads are constrained by monotonic capability bitmasks (`CredentialBoundary`) enforced directly inside the PostgreSQL database engine via Row-Level Security (RLS) Grand Unified Configuration (GUC) variables.

```mermaid
graph TD
    Workload["Headless Workload (GitHub Actions, GitLab CI, K8s)"] --> OIDCExchange["RFC 8693 Token Exchange (POST /oauth/token)"]
    OIDCExchange --> JWKS["SSRF-Safe OIDC Discovery & JWKS Verification"]
    JWKS --> ReplayCheck["Atomic PostgreSQL JTI Replay Guard (workload_jti_replays)"]
    ReplayCheck --> EphemeralToken["Ephemeral Scoped MCP Token (kb_eat_*)"]
    EphemeralToken --> BoundaryCheck["CredentialBoundary Bitmask Gate"]
    BoundaryCheck --> RLSContext["PostgreSQL Session Context (SET LOCAL app.credential_boundary)"]
    RLSContext --> ForceRLS["PostgreSQL FORCE ROW LEVEL SECURITY Filter"]
```

---

## 2. Role-Bound HKDF-HMAC Internal Service Authentication

Ticket `KAN-63` establishes hardened inter-service authentication (`kanban/security/service_auth.py`) governing direct communication between background runners, sync daemons, and application servers.

### HKDF Key Derivation

Subkeys are derived on demand from the system master key encryption key (`master_kek`) using HMAC-based Extract-and-Expand Key Derivation Function (HKDF-SHA256, RFC 5869):

$$\text{Subkey} = \text{HKDF-Expand}(\text{Extract}(\text{master\_kek}, \text{salt}), \text{"internal-service-v2/"} \parallel \text{principal}, 32)$$

This derivation ensures:
- Cryptographic isolation between service roles (`runner`, `relay`, `auditor`, `migrator`).
- A compromise of an individual service subkey does not compromise the root `master_kek` or other subsystem keys.

### Canonical Request Envelope Signing

When a service invokes an internal API endpoint, it packages and signs a canonical request envelope:

$$\text{Signature} = \text{HMAC-SHA256}\left(\text{Subkey}, \text{Timestamp} \parallel \text{Principal} \parallel \text{Method} \parallel \text{Path} \parallel \text{SHA256}(\text{Body})\right)$$

The receiving endpoint validates the signature according to strict security invariants:
- **Timestamp Skew Limit:** Requests with timestamps drifting more than 300 seconds from the server clock are immediately rejected (`CLOCK_DRIFT_EXCEEDED`), neutralizing replay attacks.
- **Constant-Time Verification:** Signatures are compared using constant-time string comparison (`hmac.compare_digest`), eliminating timing side-channel attacks.
- **Header Tampering Defense:** The canonical envelope binds the HTTP method, URI path, and SHA-256 digest of the request body, preventing reverse-proxy header injection or request modification in flight.

### ASGI TLS Scope Client Certificate Extraction

For mutual TLS (mTLS) client validation, 👍kanban never trusts raw HTTP headers such as `X-SSL-Client-Cert` or `X-KB-Service-Principal`, which can be injected by untrusted intermediaries. Instead, the service authenticator extracts certificate attributes directly from the ASGI connection scope:

```python
# Verifiable TLS scope extraction in kanban/security/service_auth.py
client_cert = scope.get("client_cert")
if not client_cert:
    raise ServiceAuthError("Missing verified mTLS client certificate in ASGI scope")

cert = x509.load_der_x509_certificate(client_cert)
common_name = cert.subject.get_attributes_for_oid(x509.NameOID.COMMON_NAME)[0].value
```

---

## 3. Headless Workload Identity Federation (RFC 8693)

Ticket `KAN-74` implements headless Workload Identity Federation and RFC 8693 OAuth 2.0 Token Exchange, eliminating the need to store long-lived static API secrets or passwords inside CI/CD repositories.

### The RFC 8693 Token Exchange Flow

External automated workloads (e.g. GitHub Actions runners, GitLab CI jobs, Kubernetes pods) obtain short-lived, permission-scoped tokens using their native OpenID Connect (OIDC) identity tokens:

```mermaid
sequenceDiagram
    participant CI as GitHub Actions / GitLab CI Runner
    participant IdP as Identity Provider (GitHub / GitLab OIDC)
    participant KB as 👍kanban Token Endpoint (/oauth/token)
    participant DB as PostgreSQL (workload_identity_policies)

    CI->>IdP: Request OIDC ID token (aud: https://kanban.example.com)
    IdP-->>CI: Signed JWT ID token
    CI->>KB: POST /oauth/token (grant_type=token-exchange, subject_token=JWT)
    KB->>IdP: Fetch discovery document & JWKS public keys
    KB->>KB: Verify cryptographic signature (RS256, ES256, EdDSA)
    KB->>DB: Query matching policy for issuer and subject pattern
    KB->>DB: Atomically insert JTI into workload_jti_replays
    DB-->>KB: Insert successful (no conflict)
    KB-->>CI: Short-lived scoped token (kb_eat_*) with CredentialBoundary
```

### Security & Invariant Rules

1. **Strict Cryptographic Algorithm Allowlist:** Only asymmetric signature algorithms (`RS256`, `PS256`, `ES256`, `EdDSA`) are permitted. Symmetric algorithms (`HS256`) and unsigned tokens (`alg="none"`) are rejected with `400 invalid_grant`.
2. **SSRF-Hardened OpenID Discovery:** Provider discovery and JWKS retrieval reuse the secure discovery client, enforcing private IP address blocking (RFC 1918 / RFC 4193), timeout caps, and response size limits.
3. **Atomic Replay Prevention:** Each OIDC JWT carries a unique token identifier (`jti`). The server executes an atomic PostgreSQL insert into `workload_jti_replays` (`ON CONFLICT DO NOTHING`). If the same `jti` is submitted a second time, the transaction aborts with `401 WORKLOAD_TOKEN_REPLAYED`.
4. **Subject Pattern & Claim Filtering:** Workload identity policies define glob patterns for the token subject (`sub`), such as `repo:org/repo:ref:refs/heads/main`, alongside mandatory JSON claim subsets (e.g. `{"environment": "production"}`).

---

## 4. CredentialBoundary Enforcement & RLS Isolation

Tokens issued to automated agents, external workloads, and third-party integrations are governed by the `CredentialBoundary` capability bitmask (tickets `KAN-66` and `KAN-67`).

### Monotonic Capability Bitmasks

The `CredentialBoundary` bitmask restricts the maximum capabilities a token can exercise, regardless of the assigned user role:

| Capability Bit | Bitmask Value | Description & Bound |
| :--- | :--- | :--- |
| `READ_ISSUES` | `0x0001` | Read work items and comments within project scope |
| `WRITE_ISSUES` | `0x0002` | Create and modify issues and work items |
| `TRANSITION_ISSUES`| `0x0004` | Execute workflow state transitions |
| `READ_DOCS` | `0x0008` | Access technical documentation and project stickies |
| `WRITE_DOCS` | `0x0010` | Author and edit documents |
| `EXECUTE_AGENT` | `0x0020` | Invoke autonomous agent helper routines |
| `ADMIN_READ` | `0x0040` | Read non-destructive system diagnostics |

When an incoming request is authenticated:
1. The middleware computes the effective capability set: $\text{Effective} = \text{UserRoleCapabilities} \cap \text{CredentialBoundary}$.
2. The middleware sets PostgreSQL session Grand Unified Configuration (GUC) variables inside the transaction:
   ```sql
   SET LOCAL app.current_principal_id = 'usr_workload_agent';
   SET LOCAL app.credential_boundary = '0x0007';
   ```
3. PostgreSQL Row-Level Security policies evaluate `app.credential_boundary` before returning or mutating records. If the capability bit is missing, PostgreSQL returns zero records or aborts the write with a constraint violation.

---

## 5. Practical Implementation Recipes

### GitHub Actions CI/CD Configuration

To authenticate a GitHub Actions workflow to the 👍kanban Model Context Protocol (MCP) server without storing permanent secrets:

```yaml
name: Automated Agent CI/CD Integration
on:
  push:
    branches: [main]

permissions:
  id-token: write
  contents: read

jobs:
  kanban-sync:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Authenticate to 👍kanban via RFC 8693
        id: auth
        run: |
          # 1. Fetch OIDC ID token from GitHub Actions environment
          ID_TOKEN=$(curl -sLS \
            -H "Authorization: bearer ${ACTIONS_ID_TOKEN_REQUEST_TOKEN}" \
            "${ACTIONS_ID_TOKEN_REQUEST_URL}&audience=https://kanban.example.com" | jq -r .value)

          # 2. Exchange OIDC token for short-lived scoped MCP token
          RESPONSE=$(curl -sLS -X POST "https://kanban.example.com/oauth/token" \
            -H "Content-Type: application/x-www-form-urlencoded" \
            -d "grant_type=urn:ietf:params:oauth:grant-type:token-exchange" \
            -d "subject_token=${ID_TOKEN}" \
            -d "subject_token_type=urn:ietf:params:oauth:token-type:jwt" \
            -d "audience=https://kanban.example.com/mcp/agent")

          TOKEN=$(echo "${RESPONSE}" | jq -r .access_token)
          echo "::add-mask::${TOKEN}"
          echo "mcp_token=${TOKEN}" >> "$GITHUB_OUTPUT"

      - name: Execute Model Context Protocol Tool
        run: |
          curl -sLS -X POST "https://kanban.example.com/mcp/agent/tools/call" \
            -H "Authorization: Bearer ${{ steps.auth.outputs.mcp_token }}" \
            -H "Content-Type: application/json" \
            -d '{
              "name": "read_ticket",
              "arguments": {"identifier": "KAN-42", "lod": "summary"}
            }'
```

---

## 6. Visual Reference and Studio Screenshots

![Model Context Protocol Access Studio](images/13-mcp-access-studio.png)

![OAuth and Workload Governance Studio](images/42-admin-oauth-governance.png)
