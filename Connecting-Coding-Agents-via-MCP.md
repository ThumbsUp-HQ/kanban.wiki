# Connecting Coding Agents via MCP

Most issue trackers bolt on the Model Context Protocol (MCP) by wrapping 70 to 120 raw REST endpoints 1:1. Before your coding agent reads its first ticket, that tool list burns 15,000 to 25,000 context tokens, crowds out your code, and tempts the model into multi-step CRUD mistakes.

👍kanban takes the opposite approach. Its coding surface (`/mcp/agent`) exposes just **10 focused tools** under a 2,450-token schema ceiling (~2,378 tokens measured), uses plain ticket keys like `KAN-42` instead of UUIDs, returns compact YAML that cuts response size by ~35% compared to JSON, and gives coding sessions **zero delete or admin tools**.

---

## 60-Second Copy-Paste Setup (Claude, Cursor, Codex, Antigravity, Gemini)

Open **Personal MCP Keys & Connected Apps** at `/settings/mcp` and click **Connect OAuth App** (or **+ Mint MCP Key** if you prefer a static Bearer token). Pick your project or workspace scope, choose the **Agent Surface (`/mcp/agent`)**, and copy the snippet for your tool.

![Connect OAuth Application Modal with CLI and IDE Snippets](images/slice3-connect-oauth-modal.png)

### Claude Code & Claude Desktop
For Claude Code CLI, run the generated command:

```bash
claude mcp add --transport http kanban https://kanban.example.com/mcp/agent/w/engineering/p/KAN
```

For Claude Desktop, add this block to `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "kanban": {
      "url": "https://kanban.example.com/mcp/agent/w/engineering/p/KAN"
    }
  }
}
```

### Cursor & VS Code
In Cursor (**Settings > Features > MCP**) or VS Code MCP settings, add the server URL with OAuth 2.1 enabled:

```json
{
  "mcpServers": {
    "kanban": {
      "url": "https://kanban.example.com/mcp/agent/w/engineering/p/KAN",
      "auth": "oauth",
      "scopes": ["agent:read", "agent:write"]
    }
  }
}
```

### OpenAI Codex CLI
Register via CLI or add the block to your Codex MCP config:

```bash
codex mcp add kanban https://kanban.example.com/mcp/agent/w/engineering/p/KAN --auth oauth
```

```json
{
  "mcpServers": {
    "kanban": {
      "url": "https://kanban.example.com/mcp/agent/w/engineering/p/KAN",
      "auth": "oauth",
      "scopes": ["agent:read", "agent:write"]
    }
  }
}
```

### Google Antigravity (`agy`)
Add 👍kanban using a scoped Bearer key minted in `/settings/mcp`:

```bash
agy mcp add --header "Authorization: Bearer <your-mcp-key>" kanban https://kanban.example.com/mcp/agent/w/engineering/p/KAN
```

Or paste the JSON entry directly:

```json
{
  "mcpServers": {
    "kanban": {
      "serverUrl": "https://kanban.example.com/mcp/agent/w/engineering/p/KAN",
      "headers": {
        "Authorization": "Bearer <your-mcp-key>"
      }
    }
  }
}
```

### Google Gemini Connected Apps
1. In `gemini.google.com`, open **Settings > Connected Apps > Add Custom MCP Server**.
2. Set the MCP Server URL to `https://kanban.example.com/mcp/agent/w/engineering/p/KAN` (Streamable HTTP).
3. Approve the OAuth 2.1 PKCE (`S256`) consent prompt when redirected to 👍kanban.

> [!TIP]
> Want your coding agent to learn your team's ticket rules, branch/QA conventions, and local `.agents/skills/` workflow automatically? Open **Project Settings > Advanced > AI & Agents** (or `/settings/mcp`) and paste the generated `/llms.txt` onboarding prompt into your agent.

![Agent Onboarding Prompt Card for Local Repository Setup](images/slice2-onboarding-1440x900-light.png)

---

## Scope Tiers
### The Three Isolated MCP Surfaces

Instead of mixing coding, documentation, and destructive server administration into one bloated endpoint, 👍kanban splits its **25 tools** across three isolated streamable HTTP endpoints (`2025-06-18` MCP specification):

```mermaid
flowchart TD
    subgraph Hub["👍kanban Isolated MCP Endpoints"]
        Agent["/mcp/agent - 10 Coding & QA Tools - <= 2,450 token budget - Zero delete/admin tools"]
        Docs["/mcp/docs - 3 Docs & Sticky Tools - <= 1,350 token budget - Search, Create, Diff-Patch"]
        Admin["/mcp/admin - 12 Admin & Ops Tools - Requires AAL2 - 2-Stage Delete Confirmation"]
    end

    subgraph Agents["Who Connects Where"]
        CodingAgents["Coding & QA Agents (Claude Code, Cursor, Codex, Antigravity, Gemini)"]
        DocAgents["Documentation & Spec Agents"]
        AdminOperators["Platform & DevOps Admins"]
    end

    CodingAgents --> Agent
    DocAgents --> Docs
    AdminOperators --> Admin
```

| Endpoint | Tools | Schema Size | Who Uses It | Safety Boundary |
| :--- | :---: | :--- | :--- | :--- |
| `/mcp/agent` | 10 | ~2,378 tokens (<= 2,450 cap) | Coding, testing, and QA agents | Read/write tickets, comments, links, workpads, and workflow moves. Zero admin or delete tools. |
| `/mcp/docs` | 3 | ~993 tokens (<= 1,350 cap) | Documentation and knowledge bots | `search`, `create`, and `update` (including surgical diff-patching) across Docs, Pages, and Stickies. |
| `/mcp/admin` | 12 | ~6,167 tokens | DevOps and workspace admins | Requires AAL2 step-up auth plus two-stage cryptographic confirmation for destructive operations. |

See [MCP Tools and Commands](MCP-Tools-and-Commands) for the complete parameter reference across all 25 tools.

---

## How 👍kanban Saves Context Tokens

Agents burn fewer tokens and make fewer mistakes when responses are short, predictable, and free of UUID noise:

```mermaid
flowchart LR
    Request["Agent Call: read_ticket(identifier='KAN-42')"] --> Auth["Auth & Scope Check"]
    Auth --> Resolver["EntityResolver: Map KAN-42 to UUID"]
    Resolver --> DB["PostgreSQL FORCE RLS Query"]
    DB --> LODFilter["Detail Level: low / summary / standard / full"]
    LODFilter --> Dumper["InlineSafeDumper: Compact YAML (-35% vs JSON)"]
    Dumper --> Response["Streamable HTTP Response"]
```

- **Plain Human Keys (`EntityResolver`):** Pass `KAN-42`, `CORE-101`, or doc slugs instead of 36-character UUIDs. The server resolves keys to internal UUIDs automatically.
- **Compact YAML (`InlineSafeDumper`):** Responses use compact YAML (`mcp/yaml_out.py`) that strips null values, empty arrays, and sensitive fields, shrinking payloads by ~35% compared to raw JSON.
- **Progressive Detail Levels (`lod`):** Start with `lod: "low"` or `lod: "summary"` when scanning boards (~40 tokens per item), use `lod: "standard"` when picking up a task, and request `lod: "full"` only when you need complete activity history and access metadata.

---

## MCP Access Studio and Key Management

Manage API keys, scope boundaries, and connected OAuth applications in one place at `/settings/mcp` (or `/admin/mcp` for workspace-wide governance).

![Personal MCP Keys & Connected Apps Studio](images/13-mcp-access-studio.png)

### Key Features
- **Personal Keys vs. Service Bot Keys:** Personal keys inherit and narrow your own user permissions. Service Bot keys provide dedicated automation identities scoped to a project, workspace, or server.
- **Scope Tiers & Visual Badges:** Confine any key to a **Single Project**, **Entire Workspace**, or **Server / Global** scope. Scope badges and capability masks render directly in the Active MCP Keys table.
- **Monotonic Credential Boundaries:** Keys can only narrow access using capability masks (`0` deny-all to `255` full capability), per-tool toggles, and allowed IPv4/IPv6 CIDR subnets (such as `127.0.0.1/32` or `10.0.0.0/8`). PostgreSQL `FORCE ROW LEVEL SECURITY` enforces the same boundary across both `/mcp/*` and `/api/v1/*`.
- **Write-Once Secret Reveal:** Newly minted keys (`kb_agt_...`, `kb_doc_...`, `kb_adm_...`) are shown once alongside ready-to-paste client configs and never echoed again.

![Active MCP Keys with Scope Tier Badges](images/59-mcp-scope-badge.png)

![Mint New MCP Access Key Modal](images/slice3-mcp-access-studio-mint-modal.png)

![MCP Access Key & Config Snippet Modal](images/58-mcp-client-snippets-mint.png)

### Minting a Scoped API Key
1. Open `/settings/mcp` and click **+ Mint MCP Key**.
2. Enter a descriptive label (for example `KAN Project Agent Key`), choose **Personal User** or **Service Bot**, and pick **Single Project**, **Entire Workspace**, or **Server / Global**.
3. Select the target surface (`/mcp/agent`, `/mcp/docs`, or `/mcp/admin`) and an expiration preset (30, 60, 90 days, 1 year, or Unlimited with risk acknowledgment).
4. Optionally expand **Advanced Capability & Network Restrictions** to set a CIDR allowlist, lower the capability bitmask, or turn off specific tools.
5. Click **Mint Key** and copy either the raw key or the generated client snippet.

### Terminal & SSH Device Login (`/activate`)
When an agent runs inside a headless terminal or over SSH without a local browser, it uses the RFC 8628 device authorization flow. Open `/activate` (or click **Enter Device Code ->** in the Connect OAuth modal) and type the 8-consonant code (`XXXX-XXXX` format, excluding vowels and digits to avoid typos) shown in your terminal.

![Connect CLI Device Authorization Page at /activate](images/slice3-device-activate-page.png)

---

## Passwordless CI/CD Access (Workload Identity Federation)

Stop storing long-lived static API keys in CI secrets. Under **Workload Identity Federation (RFC 8693)** on `/settings/mcp` and `/admin/mcp`, GitHub Actions, GitLab CI, and Kubernetes runners exchange short-lived native OIDC JWTs directly for scoped, time-bounded MCP tokens (`POST /oauth/token`).

![Workload Identity Federation Policies for GitHub Actions and Kubernetes](images/slice3-workload-oidc-studio.png)

### Configuring a CI/CD Workload Policy
1. Open `/admin/mcp` (or `/settings/mcp`) and click **+ Add Workload Policy**.
2. Pick a preset or enter custom claims:
   - **GitHub Actions:** Issuer `https://token.actions.githubusercontent.com`, Subject pattern `repo:my-org/my-repo:ref:refs/heads/main`.
   - **GitLab CI:** Issuer `https://gitlab.com`, Subject pattern `project_path:my-group/my-project:ref_type:branch:ref:main`.
   - **Kubernetes:** Issuer `https://kubernetes.default.svc.cluster.local`, Subject pattern `system:serviceaccount:default:ci-runner`.
3. Choose the target surface (`/mcp/agent` or `/mcp/docs`), allowed project scopes, capability mask, and maximum token TTL (`<= 86400` seconds).
4. Save the policy. Your CI job can now request an ephemeral token per run with zero static passwords.

---

## OAuth 2.1 & PKCE
### Admin OAuth 2.1 Governance Studio (`/admin/oauth`)

Cloud assistants and IDE integrations connect through 👍kanban's built-in OAuth 2.1 authorization server with mandatory PKCE (`S256` challenge).

```mermaid
flowchart TD
    subgraph OAuthGovernance["OAuth 2.1 & PKCE Flow"]
        ClientApp["IDE or Cloud Agent (Claude, Cursor, Gemini)"]
        AuthServer["👍kanban OAuth 2.1 Server (/admin/oauth)"]
        TokenEndpoint["Token Endpoint (/oauth/token)"]
        AdminAudit["Audit & Revocation Log"]

        ClientApp -->|1. Auth request + code_challenge S256| AuthServer
        AuthServer -->|2. User signs in & approves scopes| ClientApp
        ClientApp -->|3. POST /oauth/token + code_verifier| TokenEndpoint
        TokenEndpoint -->|4. Verify S256 & mint short-lived JWT| ClientApp
        TokenEndpoint -->|5. Record issuance| AdminAudit
    end
```

- **Mandatory PKCE (`S256`):** Plain code challenges are rejected, protecting public desktop and CLI clients from authorization code interception.
- **Large State Support (`MAX_STATE_LEN = 4096`):** Supports large serialized OAuth state payloads required by cloud platforms such as Google Gemini.
- **Strict Scopes:** Scopes stay separated by surface (`agent:read`, `agent:write`, `docs:read`, `docs:write`, `admin:read`, `admin:write`, `admin:destructive`).
- **One-Click Revocation & Bulk Cleanup:** Inspect, suspend, or revoke any registered OAuth client from `/admin/oauth`, or click **Purge Unused / Revoked Clients** (`POST /api/v1/admin/oauth-clients/bulk-delete`) to clear hundreds of stale Dynamic Client Registration (DCR) test clients in a single database transaction without disrupting active users.

![OAuth 2.1 + PKCE Client Governance Studio](images/42-admin-oauth-governance.png)

![Purging Revoked OAuth 2.1 Clients](images/slice3-oauth-governance-bulk-purge.png)

![Paginated OAuth 2.1 Governance Table](images/slice3-oauth-governance-paginated-500.png)

---

## Daily Agent Workflow and Transition Gates

Coding agents follow a four-step loop on `/mcp/agent`:

1. `read_ticket(identifier="KAN-42")` to inspect requirements and acceptance criteria.
2. `begin_work(identifier="KAN-42", plan_markdown="...")` to claim a 15-minute lease, move the card to `In Progress`, and record the plan.
3. `update_workpad(identifier="KAN-42", body_markdown="...")` to log test runs and intermediate notes without spamming human comments.
4. `complete_work(identifier="KAN-42", summary_markdown="...", verification_proof={...})` or `transition_ticket(identifier="KAN-42", to_state="Done")` to close the ticket.

If a [Workflow QA Gate](Automating-Workflows-and-QA-Gates) is attached to `Done`, the server runs the clean-room reviewer automatically, records its `{passed, comment}` review on the ticket, and returns self-guiding error codes if something needs fixing:

- `LEASE_STALE`: Another agent or timeout claimed the ticket; call `begin_work` again.
- `GATE_REJECTED`: Read the reviewer comment, fix the missing work or tests, and retry.
- `GATE_TIMEOUT`: The upstream AI reviewer hit its deadline; retry the call.
- `CAPABILITY_MISSING`: Your key lacks the required scope or capability bit.
