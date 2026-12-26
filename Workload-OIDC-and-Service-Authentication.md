# Passwordless CI/CD OIDC and Service Authentication

Long-lived API keys stored inside CI/CD variables are a leading source of supply-chain credential leaks and rotation overhead. 👍kanban federates GitHub Actions, GitLab CI, and Kubernetes workloads through short-lived RFC 8693 OIDC token exchange with atomic PostgreSQL replay protection, while internal services authenticate via role-bound HKDF-HMAC request signatures and verified mTLS certificates.

---

## 1. Zero-Trust Security Philosophy: The Hostile Wire

In traditional enterprise software, internal service-to-service communication is often treated with implicit trust: once traffic crosses an outer firewall, backend services assume callers are authentic based on IP allowlists or spoofable HTTP headers (`X-Forwarded-For`, `X-Client-Cert`).

👍kanban rejects perimeter-only trust under Security Priority #0. Every packet is treated as arriving over a hostile wire:
1. **Zero Implicit Trust:** No service endpoint trusts caller identity based on IP address, Docker network placement, or unverified HTTP headers.
2. **Cryptographic Proof of Identity:** Every inter-service invocation presents verifiable cryptographic proof: an HMAC-SHA256 signature derived via HKDF from the root key, or a verified mutual TLS (mTLS) client certificate extracted directly from the TLS handshake.
3. **Least Privilege by Default:** Ephemeral tokens issued to autonomous agents and automated workloads are clamped by monotonic capability bitmasks (`CredentialBoundary`) enforced directly inside PostgreSQL via Row-Level Security (RLS) session variables.

```mermaid
graph TD
    Workload["Headless Workload (GitHub Actions, GitLab CI, K8s)"] --> OIDCExchange["RFC 8693 Token Exchange (POST /oauth/token)"]
    OIDCExchange --> JWKS["SSRF-Safe OIDC Discovery and JWKS Verification"]
    JWKS --> ReplayCheck["Atomic PostgreSQL JTI Replay Guard (workload_jti_replays)"]
    ReplayCheck --> EphemeralToken["Ephemeral Scoped MCP Token (kb_eat_*)"]
    EphemeralToken --> BoundaryCheck["CredentialBoundary Bitmask Gate"]
    BoundaryCheck --> RLSContext["PostgreSQL Session Context (SET LOCAL app.credential_boundary)"]
    RLSContext --> ForceRLS["PostgreSQL FORCE ROW LEVEL SECURITY Filter"]
```

---

## 2. Role-Bound HKDF-HMAC Internal Service Authentication

Hardened inter-service authentication (`kanban/security/service_auth.py`) governs direct communication between background runners, sync daemons, and application servers.

### HKDF Key Derivation

Subkeys are derived on demand from the system master key encryption key (`master_kek`) using HMAC-based Extract-and-Expand Key Derivation Function (HKDF-SHA256, RFC 5869):

$$\text{Subkey} = \text{HKDF-Expand}(\text{Extract}(\text{master\_kek}, \text{salt}), \text{"internal-service-v2/"} \parallel \text{principal}, 32)$$

This derivation ensures:
- Cryptographic isolation between service roles (`runner`, `relay`, `auditor`, `migrator`).
- Compromise of an individual service subkey does not compromise `master_kek` or adjacent subsystem keys.

### Canonical Request Envelope Signing

When a service invokes an internal API endpoint, it packages and signs a canonical request envelope:

$$\text{Signature} = \text{HMAC-SHA256}\left(\text{Subkey}, \text{Timestamp} \parallel \text{Principal} \parallel \text{Method} \parallel \text{Path} \parallel \text{SHA256}(\text{Body})\right)$$

The receiving endpoint validates every signature against three strict invariants:
- **Timestamp Skew Limit:** Requests drifting more than `300` seconds from the server clock are rejected immediately (`CLOCK_DRIFT_EXCEEDED`), neutralizing replay windows.
- **Constant-Time Verification:** Signatures are compared with `hmac.compare_digest`, eliminating timing side-channel leaks.
- **Header Tampering Defense:** The canonical envelope binds HTTP method, URI path, and the SHA-256 digest of the request body so intermediaries cannot alter routing or payload fields in flight.

### ASGI TLS Scope Client Certificate Extraction

For mutual TLS (mTLS) client validation, 👍kanban never trusts raw HTTP headers such as `X-SSL-Client-Cert` or `X-KB-Service-Principal`, which can be spoofed by untrusted intermediaries. Instead, the service authenticator extracts certificate attributes directly from the ASGI connection scope:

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

Headless Workload Identity Federation implements RFC 8693 OAuth 2.0 Token Exchange, removing static API secrets and passwords from CI/CD repositories.

### The RFC 8693 Token Exchange Flow

External automated workloads (GitHub Actions runners, GitLab CI jobs, Kubernetes pods) exchange their native OpenID Connect (OIDC) ID tokens for short-lived, permission-scoped MCP credentials:

```mermaid
sequenceDiagram
    participant CI as GitHub Actions / GitLab CI Runner
    participant IdP as Identity Provider (GitHub / GitLab OIDC)
    participant KB as 👍kanban Token Endpoint (/oauth/token)
    participant DB as PostgreSQL (workload_identity_policies)

    CI->>IdP: Request OIDC ID token (aud: https://kanban.example.com)
    IdP-->>CI: Signed JWT ID token
    CI->>KB: POST /oauth/token (grant_type=token-exchange, subject_token=JWT)
    KB->>IdP: Fetch discovery document and JWKS public keys
    KB->>KB: Verify cryptographic signature (RS256, ES256, EdDSA)
    KB->>DB: Query matching policy for issuer and subject pattern
    KB->>DB: Atomically insert JTI into workload_jti_replays
    DB-->>KB: Insert successful (no conflict)
    KB-->>CI: Short-lived scoped token (kb_eat_*) with CredentialBoundary
```

### Security & Invariant Rules

1. **Strict Cryptographic Algorithm Allowlist:** Only asymmetric signature algorithms (`RS256`, `PS256`, `ES256`, `EdDSA`) are accepted. Symmetric algorithms (`HS256`) and unsigned tokens (`alg="none"`) fail with `400 invalid_grant`.
2. **SSRF-Hardened OpenID Discovery:** Provider discovery and JWKS retrieval reuse the SSRF-defended discovery client, blocking private IP ranges (RFC 1918 / RFC 4193) with strict timeouts and response size caps.
3. **Atomic Replay Prevention:** Each OIDC JWT includes a unique token identifier (`jti`). The server performs an atomic insert into `workload_jti_replays` (`ON CONFLICT DO NOTHING`). Any duplicate `jti` submission aborts with `401 WORKLOAD_TOKEN_REPLAYED`.
4. **Subject Pattern & Claim Filtering:** Policies enforce glob patterns on the `sub` claim (such as `repo:org/repo:ref:refs/heads/main`) alongside mandatory claim subsets (such as `{"environment": "production"}`).
5. **Token Lifetime Cap:** Issued workload tokens enforce an explicit ceiling (`max_ttl_seconds <= 86400`, default `3600` seconds / 1 hour).

### Workload Identity Policy Specification

Administrators configure policies under `/api/v1/admin/workload-identities` (protected by `require_admin_aal2`):

| Attribute | Type & Validation | Description |
| :--- | :--- | :--- |
| `name` | String (`1` to `120` chars) | Descriptive policy label displayed in admin lists |
| `description` | String or `None` | Optional Markdown description of workload context |
| `issuer` | Strict HTTPS URL (`1` to `500` chars) | OIDC identity provider issuer URL |
| `client_id` | String (`1` to `255` chars) | Expected audience (`aud`) claim in OIDC token |
| `subject_pattern` | Glob or Regex (`1` to `500` chars) | Matching pattern for token `sub` claim |
| `required_claims_json` | JSON Object | Exact claims required in the OIDC JWT payload |
| `surface` | `agent` or `docs` | Target MCP surface granted to the federated token |
| `scopes` | List of Strings | Allowed OAuth scopes (e.g. `["agent:read", "agent:write"]`) |
| `allowed_project_ids` | List of UUIDs or `None` | Restricts token access to specific project IDs |
| `capability_mask` | Integer (`0` to `255`, default `255`) | Monotonic capability ceiling enforced by RLS |
| `allowed_cidrs` | List of CIDR Strings or `None` | Restricts token exchange to specific IP subnets |
| `max_ttl_seconds` | Integer (`60` to `86400`, default `3600`) | Maximum lifespan of issued ephemeral token |
| `is_enabled` | Boolean (`true` / `false`) | Toggles active status of the workload policy |

---

## 4. CredentialBoundary Enforcement & RLS Isolation

Tokens issued to automated agents, external workloads, and third-party integrations are governed by the `CredentialBoundary` capability bitmask.

### Monotonic Capability Bitmasks

The `CredentialBoundary` bitmask caps the maximum capabilities a token can exercise, regardless of the assigned user role:

| Capability Bit | Bitmask Value | Description & Bound |
| :--- | :--- | :--- |
| `NONE` | `0x0000` (`0`) | Zero privilege; all operations rejected with `INSUFFICIENT_CAPABILITY` |
| `VIEW` | `0x0001` (`1`) | Read issues, documents, stickies, and views |
| `COMMENT` | `0x0002` (`2`) | Post comments and feedback |
| `EDIT` | `0x0004` (`4`) | Create and modify issues, documents, and stickies |
| `TRANSITION` | `0x0008` (`8`) | Execute workflow state transitions |
| `LINK` | `0x0010` (`16`) | Create and delete typed object links |
| `SHARE` | `0x0020` (`32`) | Manage object sharing and visibility |
| `ADMIN` | `0x0040` (`64`) | Administrative settings and diagnostics |
| `DELETE` | `0x0080` (`128`) | Permanent deletion of entities |
| `ALL` | `0x00FF` (`255`) | Complete operational privileges |

When an incoming request is authenticated:
1. Middleware computes the effective capability set: $\text{Effective} = \text{UserRoleCapabilities} \cap \text{CredentialBoundary}$.
2. Middleware sets PostgreSQL session Grand Unified Configuration (GUC) variables inside the transaction:
   ```sql
   SET LOCAL app.current_principal_id = 'usr_workload_agent';
   SET LOCAL app.credential_boundary = '0x0007';
   ```
3. PostgreSQL Row-Level Security policies evaluate `app.credential_boundary` before returning or mutating rows. Missing capability bits return zero rows or abort the write.

---

## 5. Practical Implementation Recipes

### Recipe 1: GitHub Actions CI/CD Configuration

Authenticate a GitHub Actions workflow to the 👍kanban MCP server without storing long-lived secrets:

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
          curl -sLS -X POST "https://kanban.example.com/mcp/agent" \
            -H "Authorization: Bearer ${{ steps.auth.outputs.mcp_token }}" \
            -H "Content-Type: application/json" \
            -d '{
              "jsonrpc": "2.0",
              "id": 1,
              "method": "tools/call",
              "params": {
                "name": "read_ticket",
                "arguments": {"identifier": "KAN-42", "lod": "summary"}
              }
            }'
```

### Recipe 2: GitLab CI/CD Configuration

```yaml
kanban-automation:
  stage: test
  id_tokens:
    GITLAB_OIDC_TOKEN:
      aud: https://kanban.example.com
  script:
    - |
      RESPONSE=$(curl -sLS -X POST "https://kanban.example.com/oauth/token" \
        -H "Content-Type: application/x-www-form-urlencoded" \
        -d "grant_type=urn:ietf:params:oauth:grant-type:token-exchange" \
        -d "subject_token=${GITLAB_OIDC_TOKEN}" \
        -d "subject_token_type=urn:ietf:params:oauth:token-type:jwt" \
        -d "audience=https://kanban.example.com/mcp/agent")
      TOKEN=$(echo "${RESPONSE}" | jq -r .access_token)
      curl -sLS -X POST "https://kanban.example.com/mcp/agent" \
        -H "Authorization: Bearer ${TOKEN}" \
        -H "Content-Type: application/json" \
        -d '{"jsonrpc": "2.0", "id": 1, "method": "tools/call", "params": {"name": "search_tickets", "arguments": {"query": "CI Pipeline", "lod": "summary"}}}'
```

### Recipe 3: Kubernetes Projected Service Account Token Configuration

```bash
# Obtain projected service account token from Kubernetes pod volume
K8S_TOKEN=$(cat /var/run/secrets/tokens/kanban-audience)

# Exchange projected token with 👍kanban
RESPONSE=$(curl -sLS -X POST "https://kanban.example.com/oauth/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=urn:ietf:params:oauth:grant-type:token-exchange" \
  -d "subject_token=${K8S_TOKEN}" \
  -d "subject_token_type=urn:ietf:params:oauth:token-type:jwt" \
  -d "audience=https://kanban.example.com/mcp/agent")

ACCESS_TOKEN=$(echo "${RESPONSE}" | jq -r .access_token)
```

---

## 6. Visual Reference and Studio Screenshots

![Workload Identity Federation studio listing active Kubernetes and GitHub Actions OIDC policies](images/slice3-workload-oidc-studio.png)

![Mint New MCP Access Key modal configuring scope tiers and capability masks](images/slice3-mcp-access-studio-mint-modal.png)

![OAuth Client Governance studio showing bulk purge confirmation for inactive clients](images/slice3-oauth-governance-bulk-purge.png)

![OAuth and Workload Governance studio managing registered clients and workload policies](images/42-admin-oauth-governance.png)
