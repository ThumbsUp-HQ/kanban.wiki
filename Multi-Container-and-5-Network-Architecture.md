# Multi-Container Architecture and 5-Network Isolation

Security teams should not have to choose between a five-minute local evaluation and a compartmentalized production deployment. 👍kanban scales cleanly from a single turnkey container running PostgreSQL over an internal Unix socket up to a five-network Docker Compose stack where custom script sandboxes have zero route to the database or the internet.

---

## Overview

The 👍kanban platform supports two operational deployment topologies built from the same Apache-2.0 codebase:
1. **Turnkey Standalone Mode (`docker run`):** A zero-dependency single container bundling the React 19 UI, FastAPI server, and PostgreSQL 16 over an internal Unix domain socket (`listen_addresses = ''`). Ideal for rapid evaluation, air-gapped workstations, and single-host team instances.
2. **Multi-Container Production Stack (`docker compose`):** A hardened five-network container mesh separating ingress, application control plane, PostgreSQL storage, sandboxed script execution, and outbound LLM providers.

Both deployment modes enforce a strict permissive Apache-2.0 dependency policy with zero `GPL`, `AGPL`, `LGPL`, or `SSPL` runtime packages.

---

## Monorepo Code Organization

The platform source tree is divided into four modular Python and TypeScript packages:

```text
kanban/
|-- kanban/                  # FastAPI web server, REST API, WebSocket hub, content pipelines
|   |-- api/v1/              # Versioned API routes (332 paths, 439 operations, 469 schemas, OpenAPI 3.1.0)
|   |-- auth/                # Multi-card authentication studio, AAL2 step-up, CSRF
|   |-- content/             # Canonical Markdown normalizer, Unicode guards, hidden-DOM pruner
|   |-- realtime/            # Distributed WebSocket hub, connection manager, event router
|   `-- web/                 # React 19 single-page application (SPA) with Vite and Tailwind
|-- database/                # Universal Object Graph, PostgreSQL schemas, and migrations
|   |-- migrations/          # 131 Alembic single-head migrations (kanban_migrator)
|   |-- models/              # 101 SQLAlchemy 2.0 ORM models with FORCE ROW LEVEL SECURITY
|   `-- auditor/             # Universal object link integrity auditor and purger
|-- mcp/                     # Three-surface Model Context Protocol server (25 tools total)
|   |-- surfaces/agent/      # /mcp/agent (10 execution and QA tools)
|   |-- surfaces/docs/       # /mcp/docs (3 knowledge tools: search, create, update)
|   |-- surfaces/admin/      # /mcp/admin (12 governance and lifecycle tools)
|   `-- yaml_out.py          # InlineSafeDumper YAML serializer for token efficiency
`-- agent/                   # Autonomous AI runtime and orchestration engine
    |-- providers/           # Pluggable LLM clients (OpenAI, Ollama, Gemini)
    |-- runners/             # Local CLI pipe harnesses (agy -p, codex exec -s read-only -) and mTLS runners
    `-- sparkle/             # Inline cursor completion (FIM) and ghost-text engine
```

---

## Standalone Single-Container Deployment (`docker run`)

In standalone mode, one container packages the full stack with zero external dependencies:

```bash
docker run -d \
  --name thumbs-up-kanban \
  -p 127.0.0.1:8080:8080 \
  -v kanban_data:/var/lib/kanban/data \
  adamoutler/thumbs-up-kanban:latest
```

### Internal Unix-Socket Architecture

```mermaid
flowchart TD
    subgraph Standalone["Single Docker Container (adamoutler/thumbs-up-kanban:latest)"]
        Supervisor["PID-1 Process Supervisor (tini / Python supervisor)"]
        App["FastAPI Application Server (Port 8080 HTTP and WS)"]
        PG["Embedded PostgreSQL 16 Engine - Unix Socket (/var/run/postgresql/.s.PGSQL.5432, zero TCP)"]
        Storage["Volume Persistence Probe (/var/lib/kanban/data)"]
        
        Supervisor --> App
        Supervisor --> PG
        App -->|"Unix Domain Socket"| PG
        PG --> Storage
    end
```

Inside the standalone container:
- **PID-1 Process Supervisor:** Coordinates startup, health monitoring, and graceful shutdown of PostgreSQL and the ASGI application server.
- **Embedded PostgreSQL 16:** Listens strictly on a local Unix domain socket (`/var/run/postgresql/.s.PGSQL.5432`) with TCP disabled (`listen_addresses = ''`), eliminating network-level database exposure.
- **Volume Persistence Probe:** On boot, the container verifies `/var/lib/kanban/data` is backed by a persistent mount and warns the administrator if running on ephemeral container storage.
- **Status and Health Panel:** Available at `/admin/standalone`, displaying socket latency, storage capacity, sandbox availability, encrypted backup controls, and single-click export to a production Compose bundle.

![System Storage, Backups, and Deployment modal showing healthy persistent volume mount and built-in WebAssembly sandbox](images/04-standalone-status-panel.png)

### Workspace Home and Initial State

Once initialization completes, users land on Workspace Home with immediate access to projects, tickets, stickies, and workspace configuration.

![Workspace Home displaying the Platform Core, Infra & SRE, Reality Checker Demo, and Security Hardening project cards with quick links to Work Items, Board, Stickies, Docs, Settings, and Custom Fields](images/05-workspace-home.png)

---

## Multi-Container Production Architecture (`docker compose`)

For multi-node or high-isolation production deployments, 👍kanban separates workloads across five isolated Docker networks:

```mermaid
flowchart TD
    Proxy["Reverse Proxy (Caddy :443 / Nginx)"] -->|"app_net: 8000"| App["👍kanban App Container (FastAPI, Uvicorn UID 65532)"]
    Runners["Distributed Agent Runners"] -->|"mTLS: 8444"| App
    
    App -->|"data_net: 5432"| PG["PostgreSQL 16 DB (FORCE RLS, pgvector, ltree)"]
    App -->|"sandbox_net: IPC"| Sandbox["Sandbox Runtime (Wasmtime, nsjail, zero data_net route)"]
    App -->|"egress_llm_net: 443"| AI["External AI Providers (OpenAI, Gemini, Ollama)"]
    App -.->|"app_net"| InternalMCP["Private /internal/v1/mcp/* (zero edge routing)"]
```

![Docker Compose Export wizard generating production multi-container YAML and environment templates](images/27-standalone-compose-export.png)

![Unified Admin Diagnostics and Link Inspector Studio monitoring subsystem health](images/26-system-settings.png)

### The 5-Network Isolation Matrix

To prevent lateral movement across services, container communication is segmented into five dedicated networks:

| Network Name | Connected Services | Allowed Ingress / Egress | Security Rationale |
| :--- | :--- | :--- | :--- |
| **`edge_net`** | Reverse proxy, Web application ingress | External HTTP/S (`:80` / `:443`) & Runner mTLS (`:8444`) | Shields backend services from direct exposure; terminates TLS and dedicated mTLS. Drops external `/internal/v1/mcp/*`. |
| **`app_net`** | Web application, Redis / cache (optional) | Inter-service caching, session distribution, internal MCP | Segregates application control plane; isolates `/internal/v1/mcp/*` routes from edge ingress. |
| **`data_net`** | Web application, PostgreSQL 16 | PostgreSQL TCP (port `5432`) | Strictly internal. The database has zero external routing or internet gateway. |
| **`sandbox_net`** | Web application, Custom Script runner | Unix socket / IPC pipe | Completely air-gapped. Scripts have zero route to `data_net` or the internet. |
| **`egress_llm_net`** | Web application, LLM egress gateway | Outbound HTTPS to pinned AI API endpoints | Restricts outbound traffic exclusively to configured LLM APIs. |

### Monotonic CredentialBoundary Across Container Mesh

Across every service hop in the multi-container topology, tokens enforce monotonic `CredentialBoundary` ceilings:
- **Capability Bitmask Ceiling:** Tokens cannot exceed the active permissions of the issuing principal. A key minted with `capability_mask = 1` (`VIEW` only) emits strictly `${surface}:read` scopes and cannot mutate data across any network boundary.
- **CIDR Subnet Pinning:** Invocations enforce optional `allowed_cidrs` filters, rejecting unauthorized client subnets before requests reach application or database layers.

### Process Hardening and Least Privilege

Production containers enforce Linux process hardening:
- **Non-Root Execution:** Services run as unprivileged UID `65532` / GID `65532`.
- **Capability Dropping:** Containers drop all Linux capabilities (`--cap-drop=ALL`).
- **No New Privileges:** Enforces `setpriv --no-new-privs` to block setuid escalation.
- **Read-Only Root Filesystem:** Container root filesystems mount read-only (`read_only: true`), restricting ephemeral writes to tmpfs mounts (`/tmp`, `/run/kanban` under `STOR-07`).

### Persistent Storage Volume Contracts (`STOR-01`..`STOR-08`)

All stateful data is rooted under `KB_DATA_DIR=/var/lib/kanban/data/*` (plus `/var/lib/kanban-runner` for enrolled mTLS runners) with zero `/tmp` production defaults:
- `STOR-01` (`/var/lib/kanban/data`, `kanban_data`): Standalone persistent root.
- `STOR-02` (`/var/lib/kanban/data/attachments`, `attachments_data`): Content-addressed `sha256/aa/bb/<64hex>` blobs for attachments, icons, and avatars.
- `STOR-03` (`/var/lib/kanban/data/git-mirrors`, `git_mirrors_data`): Bare git mirrors shared between `kanban-api` and `agent-runtime`.
- `STOR-04` (`/var/lib/kanban/data/backups`, `backups_data`): Encrypted `.kbbak`/`.kbkp` snapshots.
- `STOR-05` (`/var/lib/kanban/data/imports`, `imports_data`): Staged external import bundles.
- `STOR-06` (`/var/lib/kanban/data/secrets/keyring.json`): Root symmetric keys (`MASTER_KEK`, `KB_AUTH_PEPPER`, `SESSION_HMAC_KEY`), carried over on DB restore without regenerating root keys.
- `STOR-07` (`/run/kanban`, `tmpfs`): Ephemeral runtime sockets, `standalone_status.json`, and `setup_token`.
- `STOR-08` (`/var/lib/kanban-runner`, `runner_state_data`): Remote mTLS `agent-runner` enrollment state.

---

## Supply Chain Integrity and Permissive Licensing

Every dependency in the stack meets enterprise procurement and licensing standards:
- **Pure Apache-2.0:** All platform source code, libraries, and build targets ship under Apache-2.0.
- **Zero Copyleft Runtime Dependencies:** CI audits the dependency graph to reject `GPL`, `AGPL`, `LGPL`, and `SSPL` runtime packages.
- **Pinned Lockfiles:** Python dependencies (`pyproject.toml` / `uv.lock`) and JavaScript packages (`package.json` / `pnpm-lock.yaml`) are locked with exact cryptographic hashes.
