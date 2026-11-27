# [Guide] Three-Surface Model Context Protocol (MCP) Server Architecture

## Overview

The Model Context Protocol (MCP) allows Large Language Models (LLMs) and autonomous engineering agents to interact with development platforms. However, conventional tracker integrations (such as legacy Jira REST bridges and generic CRUD wrappers) expose raw REST endpoints 1:1 as MCP tools. This naive approach results in 70 to 120 bloated tools consuming 15,000 to 25,000 context tokens before the agent begins reasoning, causing catastrophic context exhaustion and multi-turn thrashing.

👍kanban rejects the CRUD-wrapper pattern. Instead, it implements an **Intent-Driven Architecture** organized into **three isolated streamable surfaces** (`2025-06-18` protocol specification), exposing exactly 25 cohesive tools (10 `/mcp/agent`, 3 `/mcp/docs`, 12 `/mcp/admin`) designed specifically for autonomous agent cognition.

---

## Scope Tiers
### The Three Isolated MCP Surfaces

```mermaid
flowchart TD
    subgraph Hub["👍kanban Multi-Surface MCP Server"]
        Agent["/mcp/agent - 10 Execution & QA Tools - Token budget: <= 1,850 tokens - Zero Admin / Delete permissions"]
        Docs["/mcp/docs - 3 Knowledge & Spec Tools - Token budget: <= 1,350 tokens - Search, Create, Update Docs"]
        Admin["/mcp/admin - 12 Lifecycle & Ops Tools - Token budget: <= 2,800 tokens - Mandatory AAL2 Protection - 2-Stage Destructive Confirmation"]
    end

    subgraph Agents["Target Consumers"]
        CodingAgents["Autonomous Coding & QA Agents (Cursor, Claude Code, Antigravity, Codex)"]
        DocAgents["Documentation & Knowledge Bots"]
        AdminOperators["DevOps & Administrative Operators"]
    end

    CodingAgents --> Agent
    DocAgents --> Docs
    AdminOperators --> Admin
```

![MCP Access Studio and Key Minting Modal](images/slice3-mcp-access-studio-mint-modal.png)

![MCP Config Snippet and Client Setup Modal](images/slice3-mcp-config-snippet-modal.png)

### 1. `/mcp/agent` (10 Execution and QA Tools)
Dedicated to autonomous software development, testing, and QA agents (such as Claude Code, Antigravity, and Cursor).
- **Security Constraint:** Strictly limited by the caller's role. Contains zero administrative, destructive, or project-deletion capabilities.
- **Token Efficiency:** The entire tool manifest consumes only 1,759 tokens, comfortably fitting within the strict 1,850-token specification ceiling.
- **Intent Consolidation:** Replaces multi-step CRUD sequences with atomic actions like `begin_work` (claims ticket, starts sprint, links active cycle, posts plan), `complete_work` (verifies blockers, records QA proof, marks done), and `update_workpad` (persists intermediate progress).

### 2. `/mcp/docs` (3 Knowledge and Specification Tools)
Dedicated to technical documentation, architecture research, and specification authoring.
- **Capabilities:** Document creation, markdown search, and content updates (`search`, `create`, `update`).
- **Token Efficiency:** Tool manifest utilizes under 800 tokens against a 1,350-token budget ceiling.

### 3. `/mcp/admin` (12 Governance and Lifecycle Tools)
Dedicated to platform administrators and privileged automation operators.
- **Capabilities:** Project provisioning, member and group access binding, workflow transition helper configuration, AI runner setup, and system health checks.
- **AAL2 Protection:** Every invocation requires Authenticator Assurance Level 2 credentials.
- **Two-Stage Destructive Safety:** Dangerous operations (`destructive_lifecycle`) require a two-stage process: first requesting a blast-radius preview and receiving a short-lived cryptographic confirmation token, then explicitly confirming execution with that token.

---

## Token Optimization and Serializer Architecture

Autonomous agents run faster and make fewer mistakes when data payloads are clean, predictable, and compact.

```mermaid
flowchart LR
    Request["Agent Invocation - e.g. read_ticket(identifier='KAN-42')"] --> Auth["Auth & Scope Check"]
    Auth --> Resolver["EntityResolver - Translate KAN-42 to UUID"]
    Resolver --> DB["PostgreSQL Engine - FORCE RLS Active"]
    DB --> LODFilter["LOD Filter - summary / standard / full"]
    LODFilter --> Dumper["InlineSafeDumper - Strip nulls, compact YAML"]
    Dumper --> Response["Streamable Response - (-35% Tokens vs JSON)"]
```

### `InlineSafeDumper` Compact YAML Output
While standard MCP servers return formatted JSON, 👍kanban uses a specialized YAML serializer (`mcp/yaml_out.py`):
- Compact, human-readable YAML representation.
- Strips null values, empty strings, and default boolean flags.
- Automatically redacts sensitive fields (passwords, tokens, keys).
- **Result:** Reduces payload size by 35% compared to raw JSON, saving thousands of tokens per conversation.

### `EntityResolver` Human-Readable Identifiers
Agents reason far better about human identifiers (`KAN-42`, `CORE-101`, `infra-docs`) than opaque UUIDs (`01932e6b-7341-789a-bc01-123456789abc`). The `EntityResolver` automatically translates between human keys and internal database UUIDs at the MCP boundary.

### Level-of-Detail (`lod`) Filtering
Search and read tools support a progressive disclosure parameter:
- `lod: "summary"`: Returns identifier, title, state, and priority (~40 tokens).
- `lod: "standard"`: Returns summary plus description and primary assignees (~200 tokens).
- `lod: "full"`: Returns complete object graph, all comments, activity history, and access manifests.

---

## MCP Access Studio and Key Management

Users and administrators configure MCP integrations through the visual Access Studio at `/settings/mcp` and `/admin/mcp`.

![MCP Access Studio and Key Minting Modal](images/slice3-mcp-access-studio-mint-modal.png)

### Studio Features
- **Granular Tool Toggles:** Enable or disable individual MCP tools per key or per surface.
- **Hierarchical Scopes and Scope Badges:** Restrict tokens to `Global`, `Workspace`, `Project`, or `Personal` scopes with distinct visual badges indicating authorization level.
- **Capability Bitmasks:** Enforce monotonic capability boundaries between `0` (deny-all) and `255` (full privileges).
- **CIDR Restrictions:** Limit key invocation to specific IP subnets (e.g. `127.0.0.1/32`, `10.0.0.0/8`).
- **RFC 8628 Device Flow (`/activate`):** Fast terminal onboarding allowing agents to authenticate via browser activation code.
- **Copyable Configuration Snippets:** Real-time generation of configuration snippets for Claude Desktop, Google Antigravity (`agy`), Cursor, and OpenAI Codex.

![MCP Access Studio Scope Badges](images/59-mcp-scope-badge.png)

![MCP Mint Key and Client Snippets Modal](images/58-mcp-client-snippets-mint.png)

![Connect OAuth App Modal](images/slice3-connect-oauth-modal.png)

---

## OAuth 2.1 & PKCE
### Admin OAuth 2.1 Governance Studio (`/admin/oauth`)

In addition to static API keys, 👍kanban provides an enterprise OAuth 2.1 authorization server with mandatory PKCE (Proof Key for Code Exchange with `S256` challenge), accessible at `/admin/oauth`.

```mermaid
flowchart TD
    subgraph OAuthGovernance["OAuth 2.1 & PKCE Architecture"]
        ClientApp["Third-Party Client / IDE Agent (Cursor, Claude Desktop, Antigravity)"]
        AuthServer["👍kanban OAuth 2.1 Server (/admin/oauth)"]
        TokenEndpoint["Token Minting Endpoint (/oauth/token)"]
        AdminAudit["Audit & Revocation Stream"]

        ClientApp -->|1. Authorization Code Request + code_challenge S256| AuthServer
        AuthServer -->|2. User Authenticates & Approves Scopes| ClientApp
        ClientApp -->|3. POST /oauth/token + code_verifier| TokenEndpoint
        TokenEndpoint -->|4. Cryptographic S256 Verification| TokenEndpoint
        TokenEndpoint -->|5. Mint Scoped Bearer JWT + Refresh Token| ClientApp
        TokenEndpoint -->|6. Append Registration & Issuance Record| AdminAudit
    end
```

![OAuth Client Governance Studio Bulk Purge](images/slice3-oauth-governance-bulk-purge.png)

![OAuth Client Governance Studio Paginated 500 Clients](images/slice3-oauth-governance-paginated-500.png)

![Admin OAuth Client Governance Studio](images/42-admin-oauth-governance.png)

### Key OAuth Governance Capabilities
1. **Registered OAuth 2.1 Clients:** View, register, and manage client applications with designated redirect URIs, client types (`public` or `confidential`), and authentication methods (`none`, `client_secret_post`, `client_secret_basic`, `private_key_jwt`).
2. **Mandatory PKCE (`S256`):** Disallows plain code challenges, protecting public clients against authorization code interception attacks.
3. **State Parameter Ceiling (`MAX_STATE_LEN = 4096`):** Supports large serialized state objects (up to 4,096 characters) required by cloud AI assistants like Google Gemini.
4. **Granular Scopes:** Scopes are scoped strictly (`agent:read`, `agent:write`, `docs:read`, `docs:write`, `admin:read`, `admin:write`, `admin:destructive`).
5. **Immediate Client Revocation & Bulk Purge:** Administrators can revoke compromised OAuth clients or execute single-transaction bulk purges (`POST /api/v1/admin/oauth-clients/bulk-delete`) to remove hundreds of stale Dynamic Client Registration (DCR) clients without disrupting active client sessions.

---

## Step-by-Step Integration Guides

### Guide A: Connecting Gemini App, Claude, Cursor & CLI via OAuth 2.1

#### 1. Google Gemini Connected Apps
1. Open the 👍kanban MCP Access Studio (`/settings/mcp`) and click **Connect OAuth App**.
2. Select the **Gemini App** tab to view your MCP OAuth Resource URL (e.g. `https://kanban.example.com/mcp/agent`).
3. In Google Gemini (gemini.google.com), navigate to **Settings > Connected Apps > Add Custom MCP Server**.
4. Enter the Resource URL and complete the OAuth 2.1 PKCE authorization flow in the browser popup.

#### 2. Claude Desktop & Claude Code
1. In the **Connect OAuth App** modal, select the **Claude Code** tab.
2. For Claude Code CLI, run the auto-generated command:
   ```bash
   claude mcp add --transport http kanban https://kanban.example.com/mcp/agent
   ```
3. For Claude Desktop, add the server configuration to `claude_desktop_config.json`:
   ```json
   {
     "mcpServers": {
       "kanban": {
         "url": "https://kanban.example.com/mcp/agent"
       }
     }
   }
   ```

#### 3. Cursor & VS Code
1. In Cursor, open **Settings > Features > MCP**.
2. Add a new MCP server with Server Type `SSE` (or HTTP) and URL `https://kanban.example.com/mcp/agent`.
3. When prompted, complete the OAuth 2.1 authorization in your default browser.

#### 4. Antigravity & OpenAI Codex CLI
1. For Google Antigravity CLI, run:
   ```bash
   agy mcp add kanban https://kanban.example.com/mcp/agent --auth oauth
   ```
2. For OpenAI Codex CLI, run:
   ```bash
   codex mcp add kanban https://kanban.example.com/mcp/agent --auth oauth
   ```

---

### Guide B: Minting Scoped MCP API Keys

1. Navigate to `/settings/mcp` (or `/admin/mcp` for administrative keys).
2. Click **+ Mint MCP Key** to open the creation modal.
3. **Configure Key Metadata:**
   - **Key Name / Label:** Descriptive name (e.g. `CI Bot Runner`).
   - **Role:** Select `Personal` (for user-bound keys) or `Service Bot` (for headless automation).
   - **Scope Tier:** Choose `Project`, `Workspace`, or `Global`. For project keys, select the target project.
   - **Surface:** Select `/mcp/agent` or `/mcp/docs`.
   - **Expiration:** Choose a preset (30, 60, 90 days, 1 year) or `Unlimited` (requires checking the risk acknowledgment checkbox).
   - **Capability Mask:** Select a preset (`Full Admin: 255`, `Standard: 31`, `Read-Only: 1`, `Deny-All: 0`) or configure individual bitmask flags.
   - **CIDR Allowlist:** Optionally specify comma-separated allowed IPv4/IPv6 subnets (e.g. `192.168.1.0/24`).
   - **Tool Toggles:** Deselect specific tools to disable them for this key.
4. Click **Mint Key** and copy the secret token immediately. The raw token is write-only and will never be displayed again.

---

### Guide C: Configuring Headless Workload OIDC (GitHub Actions / GitLab CI / Kubernetes)

1. Open `/admin/mcp` and navigate to the **Workload Identity Federation** section.
2. Click **+ Add Workload Policy** to open the policy creation drawer.
3. Select a provider preset or enter custom settings:
   - **GitHub Actions Preset:** Issuer `https://token.actions.githubusercontent.com`, Subject pattern `repo:my-org/my-repo:ref:refs/heads/main`.
   - **GitLab CI Preset:** Issuer `https://gitlab.com`, Subject pattern `project_path:my-group/my-project:ref_type:branch:ref:main`.
   - **Kubernetes Preset:** Issuer `https://kubernetes.default.svc.cluster.local`, Subject pattern `system:serviceaccount:default:ci-runner`.
4. Configure required claims, target surface (`/mcp/agent`), allowed project scopes, capability mask, and token TTL (`max_ttl_seconds <= 86400`).
5. Save the policy. Headless workloads can now exchange native OIDC tokens for ephemeral MCP tokens via `POST /oauth/token` without static passwords.

---

### Guide D: Governing and Purging OAuth 2.1 Clients

1. Navigate to `/admin/oauth` to access the OAuth Client Governance Studio.
2. **Inspect Clients:** Use filter pills (`All`, `Active`, `Suspended`, `Revoked`) or search by client name or ID.
3. **Manage Lifecycle:**
   - Click **Inspect** to review client registration metadata, redirect URIs, and scopes.
   - Click **Suspend** to temporarily disable token exchange for a client.
   - Click **Revoke** to permanently invalidate a client and all associated refresh tokens.
4. **Single-Transaction Bulk Purge:**
   - To clean up stale Dynamic Client Registration (DCR) clients created during automated testing or evaluation, click **Purge Stale Clients**.
   - Review the count of unused clients (clients without active refresh tokens or grants).
   - Confirm the operation to purge up to thousands of stale clients atomically in a single database transaction.

![Device Activation Page](images/slice3-device-activate-page.png)

### Low-Context Transition Gate Flow (KAN-539)

Flow: `read_ticket`, then `begin_work`, then `transition_ticket(KEY, "Done")` or `complete_work(identifier | identifiers)`.

Architecture: Transition -> Clean-Room Agent Gate -> Done. When a transition agent is attached, the server runs it in a clean room and returns `{passed, comment}` synchronously. The gate records its review comment on the ticket, so callers need no self-attestation boilerplate. `complete_work` accepts a single identifier or a batch list and returns one `{passed, comment}` per ticket.

Self-guiding error codes: `LEASE_STALE` (call `begin_work` again), `GATE_REJECTED` (read the comment, fix, retry), `GATE_TIMEOUT` (retry the same call), `CAPABILITY_MISSING` (token lacks the required scope).
