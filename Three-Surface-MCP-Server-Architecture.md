# [Guide] Three-Surface Model Context Protocol (MCP) Server Architecture

## Overview

The Model Context Protocol (MCP) allows Large Language Models (LLMs) and autonomous engineering agents to interact with development platforms. However, conventional tracker integrations (such as legacy Jira REST bridges and generic CRUD wrappers) expose raw REST endpoints 1:1 as MCP tools. This naive approach results in 70 to 120 bloated tools consuming 15,000 to 25,000 context tokens before the agent begins reasoning, causing catastrophic context exhaustion and multi-turn thrashing.

👍kanban rejects the CRUD-wrapper pattern. Instead, it implements an **Intent-Driven Architecture** organized into **three isolated streamable surfaces** (`2025-06-18` protocol specification), exposing exactly 24 cohesive tools (9 `/mcp/agent`, 3 `/mcp/docs`, 12 `/mcp/admin`) designed specifically for autonomous agent cognition.

---

<a id="scope-tiers"></a>
## The Three Isolated MCP Surfaces

```mermaid
flowchart TD
    subgraph Hub["👍kanban Multi-Surface MCP Server"]
        Agent["/mcp/agent<br/>- 9 Execution & QA Tools<br/>- Token budget: <= 1,850 tokens<br/>- Zero Admin / Delete permissions"]
        Docs["/mcp/docs<br/>- 3 Knowledge & Spec Tools<br/>- Token budget: <= 1,350 tokens<br/>- Search, Create, Update Docs"]
        Admin["/mcp/admin<br/>- 12 Lifecycle & Ops Tools<br/>- Token budget: <= 2,800 tokens<br/>- Mandatory AAL2 Protection<br/>- 2-Stage Destructive Confirmation"]
    end

    subgraph Agents["Target Consumers"]
        CodingAgents["Autonomous Coding & QA Agents<br/>(Cursor, Claude Code, Antigravity, Codex)"]
        DocAgents["Documentation & Knowledge Bots"]
        AdminOperators["DevOps & Administrative Operators"]
    end

    CodingAgents --> Agent
    DocAgents --> Docs
    AdminOperators --> Admin
```

![MCP Access Studio and Key Configuration](images/13-mcp-access-studio.png)

![MCP Level of Detail Tiers Studio](images/21-mcp-lod-tiers-studio.png)

### 1. `/mcp/agent` (9 Execution and QA Tools)
Dedicated to autonomous software development, testing, and QA agents (such as Claude Code, Antigravity, and Cursor).
- **Security Constraint:** Strictly limited by the caller's role. Contains zero administrative, destructive, or project-deletion capabilities.
- **Token Efficiency:** The entire tool manifest consumes only 1,759 tokens, comfortably fitting within the strict 1,850-token specification ceiling.
- **Intent Consolidation:** Replaces multi-step CRUD sequences with atomic actions like `begin_work` (claims ticket, starts sprint, links active cycle, posts plan) and `complete_work` (verifies blockers, records QA proof, marks done).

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
    Request["Agent Invocation<br/>e.g. read_ticket(identifier='KAN-42')"] --> Auth["Auth & Scope Check"]
    Auth --> Resolver["EntityResolver<br/>(Translate KAN-42 to UUID)"]
    Resolver --> DB["PostgreSQL Engine<br/>FORCE RLS Active"]
    DB --> LODFilter["LOD Filter<br/>(summary / standard / full)"]
    LODFilter --> Dumper["InlineSafeDumper<br/>Strip nulls, compact YAML"]
    Dumper --> Response["Streamable Response<br/>(-35% Tokens vs JSON)"]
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

Users and administrators configure MCP integrations through the visual Access Studio at `/admin/mcp` and `/settings/mcp`.

![MCP Access Studio and Key Configuration](images/13-mcp-access-studio.png)

### Studio Features
- **Granular Tool Toggles:** Enable or disable individual MCP tools per key or per surface.
- **Hierarchical Scopes and Scope Badges:** Restrict tokens to `Global`, `Workspace`, or single `Project` scopes with distinct visual badges indicating authorization level.
- **RFC 8628 Device Flow (`/activate`):** Fast terminal onboarding allowing agents to authenticate via browser activation code.
- **Copyable Configuration Snippets:** Real-time generation of configuration snippets for Claude Desktop (`claude_desktop_config.json`), Google Antigravity (`agy`), Cursor, and OpenAI Codex.

![MCP Access Studio Scope Badges](images/59-mcp-scope-badge.png)

![MCP Mint Key and Client Snippets Modal](images/58-mcp-client-snippets-mint.png)

---

<a id="oauth-21--pkce"></a>
<a id="oauth-21-pkce"></a>
## Admin OAuth 2.1 Governance Studio (`/admin/oauth`)

In addition to static API keys, 👍kanban provides an enterprise OAuth 2.1 authorization server with mandatory PKCE (Proof Key for Code Exchange with `S256` challenge), accessible at `/admin/oauth`.

```mermaid
flowchart TD
    subgraph OAuthGovernance["OAuth 2.1 & PKCE Architecture"]
        ClientApp["Third-Party Client / IDE Agent<br/>(Cursor, Claude Desktop, Antigravity)"]
        AuthServer["👍kanban OAuth 2.1 Server (/admin/oauth)"]
        TokenEndpoint["Token Minting Endpoint (/api/v1/oauth/token)"]
        AdminAudit["Audit & Revocation Stream"]

        ClientApp -->|1. Authorization Code Request + code_challenge (S256)| AuthServer
        AuthServer -->|2. User Authenticates & Approves Scopes| ClientApp
        ClientApp -->|3. POST /oauth/token + code_verifier| TokenEndpoint
        TokenEndpoint -->|4. Cryptographic S256 Verification| TokenEndpoint
        TokenEndpoint -->>|5. Mint Scoped Bearer JWT + Refresh Token| ClientApp
        TokenEndpoint -->|6. Append Registration & Issuance Record| AdminAudit
    end
```

![Admin OAuth Client Governance Studio](images/42-admin-oauth-governance.png)

### Key OAuth Governance Capabilities:
1. **Registered OAuth 2.1 Clients:** View, register, and manage client applications with designated redirect URIs and client secrets.
2. **Mandatory PKCE (`S256`):** Disallows plain code challenges, protecting public clients against authorization code interception attacks.
3. **Granular Scopes:** Scopes are scoped strictly (`mcp:read`, `mcp:write`, `agent:execute`, `docs:read`, `admin:full`).
4. **Immediate Client Revocation:** Administrators can revoke compromised OAuth clients or reset client secrets with zero system downtime.
