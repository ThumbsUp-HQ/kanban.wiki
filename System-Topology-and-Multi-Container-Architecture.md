# [Architectural] System Topology and Multi-Container Architecture

## Overview

The 👍kanban platform is designed for operational flexibility and security hardening. It supports two primary deployment topologies:
1. **Standalone Single-Container Mode (`docker run`):** A zero-dependency, turnkey distribution where the web application, FastAPI backend, and PostgreSQL 16 database run within a single container using an embedded Unix socket. Ideal for evaluation, air-gapped workstations, and single-host developer instances.
2. **Multi-Container Production Stack (`docker compose`):** An enterprise-grade, five-network isolated container mesh designed for high availability, least-privilege service boundaries, and strict network compartmentalization.

Both deployment modes are built upon a clean monorepo architecture and adhere to a strict Apache-2.0 pure licensing mandate with zero AGPL, GPL, or SSPL runtime dependencies.

---

## Monorepo Code Organization

The platform source code is organized into modular packages:

```
kanban/
|-- kanban/                  # FastAPI web server, REST API, WebSocket hub, content pipelines
|   |-- api/v1/              # Versioned API routes (275 endpoints, 366 operations, 384 schemas, OpenAPI 3.1.0)
|   |-- auth/                # Multi-card authentication studio, session management, CSRF
|   |-- content/             # Canonical Markdown normalizer, Unicode guards, hidden-DOM pruner
|   |-- realtime/            # Distributed WebSocket hub, connection manager, event router
|   `-- web/                 # React 19 single-page application (SPA) with Vite and Tailwind
|-- database/                # Universal Object Graph, PostgreSQL schemas, and migrations
|   |-- migrations/          # Alembic schema migrations (kanban_migrator)
|   |-- models/              # SQLAlchemy 2.0 models with FORCE ROW LEVEL SECURITY
|   `-- auditor/             # Universal object link integrity auditor and purger
|-- mcp/                     # Three-surface Model Context Protocol server (25 tools total)
|   |-- surfaces/agent/      # /mcp/agent (10 execution & QA tools)
|   |-- surfaces/docs/       # /mcp/docs (3 knowledge & doc tools: search, create, update)
|   |-- surfaces/admin/      # /mcp/admin (12 governance & lifecycle tools)
|   `-- yaml_out.py          # InlineSafeDumper YAML serializer for token efficiency
`-- agent/                   # Autonomous AI runtime and orchestration engine
    |-- providers/           # Pluggable LLM clients (OpenAI, Ollama, Gemini)
    |-- runners/             # Local CLI pipe harnesses (agy -p, codex -p) and mTLS runners
    `-- sparkle/             # Inline cursor completion (FIM) and ghost-text engine
```

---

## Standalone Single-Container Deployment (`docker run`)

In standalone mode, a single Docker container encapsulates the complete stack without requiring external database provisioning.

```bash
docker run -d \
  --name thumbs-up-kanban \
  -p 8921:8921 \
  -v kanban_data:/var/lib/kanban/data \
  thumbs-up-kanban:latest
```

### Internal Unix-Socket Architecture

```mermaid
flowchart TD
    subgraph Standalone["Single Docker Container (thumbs-up-kanban:latest)"]
        Supervisor["PID-1 Process Supervisor (tini / Python supervisor)"]
        App["FastAPI Application Server<br/>(Port 8921 HTTP & WS)"]
        PG["Embedded PostgreSQL 16 Engine<br/>Unix Domain Socket (/var/run/postgresql/.s.PGSQL.5432)<br/>listen_addresses='' (Zero TCP Exposure)"]
        Storage["Volume Persistence Probe<br/>Mount: /var/lib/kanban/data"]
        
        Supervisor --> App
        Supervisor --> PG
        App -->|Unix Domain Socket| PG
        PG --> Storage
    end
```

Inside the standalone container:
- **PID-1 Process Supervisor:** Manages the graceful startup, monitoring, and shutdown of both PostgreSQL and the ASGI application server.
- **Embedded PostgreSQL 16:** Listens strictly on a local Unix domain socket (`/var/run/postgresql/.s.PGSQL.5432`). TCP networking for PostgreSQL is disabled (`listen_addresses = ''`), preventing network-level database intrusion.
- **Volume Persistence Probe:** On startup, the container verifies that `/var/lib/kanban/data` is mounted to a persistent volume. If an ephemeral container filesystem is detected, the UI displays a dismissible amber warning banner alerting the operator to attach persistent storage before creating production data.
- **Status and Health Panel:** Accessible at `/admin/standalone`, this panel reports database uptime, socket latency, storage utilization, and single-click export to multi-container Compose bundles.

![Standalone Status Panel](images/04-standalone-status-panel.png)

### Workspace Home and Initial State

Once the container finishes initialization, users land on the clean, breathable Workspace Home. The workspace view provides instant access to projects, work items, stickies, and system configuration.

![Workspace Home](images/05-workspace-home.png)

---

## Multi-Container Production Architecture (`docker compose`)

For production environments, 👍kanban deploys as a multi-container stack compartmentalized across five isolated Docker networks.

```mermaid
flowchart TD
    Proxy["Reverse Proxy (Caddy / Nginx)"] -->|edge_net: 8921| App["👍kanban App Container (FastAPI)<br/>- Uvicorn ASGI workers (UID 65532)<br/>- Multi-Card Auth & AAL2 Middleware<br/>- WebSocket Hub & Markdown Pipelines"]
    Runners["Distributed Agent Runners"] -->|mTLS: 8444| App
    
    App -->|data_net: 5432| PG["PostgreSQL 16 DB<br/>- FORCE RLS (100%)<br/>- pgvector + ltree<br/>- Isolated data_net"]
    App -->|sandbox_net: IPC| Sandbox["Sandbox Execution Runtime<br/>- Wasmtime runtime<br/>- nsjail runner<br/>- Zero data_net route"]
    App -->|egress_llm_net: 443| AI["External AI Providers<br/>- OpenAI, Gemini<br/>- Local Ollama"]
    App -.->|internal_net| InternalMCP["Private /internal/v1/mcp/*<br/>- Runner task dispatch<br/>- Zero edge routing"]
```

![Standalone to Production Compose Export](images/27-standalone-compose-export.png)

![System Settings and Production Diagnostics](images/26-system-settings.png)

### The 5-Network Isolation Matrix

To prevent lateral movement and enforce zero-trust network boundaries, container communication is segregated into five distinct networks:

| Network Name | Connected Services | Allowed Ingress / Egress | Security Rationale |
| :--- | :--- | :--- | :--- |
| **`edge_net`** | Reverse proxy, Web application | External HTTP/S (8921) & Runner mTLS (8444) | Shields backend application from direct exposure; terminates TLS and dedicated mTLS. Blocks external `/internal/v1/mcp/*`. |
| **`app_net`** | Web application, Redis / cache (optional) | Inter-service caching, session distribution, internal MCP | Segregates application control plane; isolates `/internal/v1/mcp/*` routes from external edge ingress. |
| **`data_net`** | Web application, PostgreSQL 16 | PostgreSQL TCP (port 5432) | Strictly internal. The database has zero external routing or internet gateway. |
| **`sandbox_net`** | Web application, Custom Script runner | Unix socket / IPC pipe | Completely air-gapped. Scripts have zero route to `data_net` or the internet. |
| **`egress_llm_net`** | Web application, LLM egress gateway | Outbound HTTPS to pinned AI API endpoints | Limits external outbound traffic exclusively to configured LLM APIs. |

### Monotonic CredentialBoundary Across Container Mesh

Across all service boundaries in the multi-container topology, security tokens enforce monotonic `CredentialBoundary` constraints:
- **Capability Bitmask Ceiling:** Tokens cannot exceed the active permissions of the issuing principal. A key minted with `capability_mask = 1` (`VIEW` only) emits strictly `${surface}:read` scopes and cannot perform mutating operations across any network boundary.
- **CIDR Subnet Pinning:** Invocations carry optional `allowed_cidrs` constraints, rejecting requests originating from non-whitelisted IP addresses before requests reach application or database layers.

### Process Hardening and Least Privilege

Every container in the production stack enforces strict Linux security controls:
- **Non-Root Execution:** Runs under dedicated unprivileged system users (`UID 65532`, `GID 65532`).
- **Capability Dropping:** Drops all Linux capabilities on initialization (`--cap-drop=ALL`).
- **No New Privileges:** Enforces `setpriv --no-new-privs` to prevent setuid privilege escalation.
- **Read-Only Root Filesystem:** Container root filesystems are mounted read-only (`read_only: true`), with writable space restricted to tmpfs mounts for `/tmp` and `/run/kanban` (`STOR-07`).

### Persistent Storage Volume Contracts (`STOR-01`..`STOR-08`)

All stateful data uses `KB_DATA_DIR=/var/lib/kanban/data/*` (and `/var/lib/kanban-runner` for enrolled mTLS runners) with zero `/tmp` production defaults:
- `STOR-01` (`/var/lib/kanban/data`, `kanban_data`): Standalone persistent root.
- `STOR-02` (`/var/lib/kanban/data/attachments`, `attachments_data`): Content-addressed `sha256/aa/bb/<64hex>` blobs for attachments, icons, and avatars.
- `STOR-03` (`/var/lib/kanban/data/git-mirrors`, `git_mirrors_data`): Bare git mirrors shared between `kanban-api` and `agent-runtime`.
- `STOR-04` (`/var/lib/kanban/data/backups`, `backups_data`): Encrypted `.kbbak`/`.kbkp` snapshots.
- `STOR-05` (`/var/lib/kanban/data/imports`, `imports_data`): Staged external import bundles.
- `STOR-06` (`/var/lib/kanban/data/secrets/keyring.json`): Root symmetric keys (`MASTER_KEK`, `KB_AUTH_PEPPER`, `SESSION_HMAC_KEY`), carried over on DB restore without regeneration.
- `STOR-07` (`/run/kanban`, `tmpfs`): Ephemeral runtime sockets, `standalone_status.json`, and `setup_token`.
- `STOR-08` (`/var/lib/kanban-runner`, `runner_state_data`): Remote mTLS `agent-runner` enrollment state.

---

## Supply Chain Integrity and Permissive Licensing

In strict accordance with enterprise governance requirements:
- **Pure Apache-2.0:** All platform source code, libraries, and build targets are licensed under Apache-2.0.
- **Zero Viral Licenses:** The dependency tree is continuously audited in CI to reject any runtime dependencies with copyleft licenses (GPL, AGPL, LGPL, SSPL).
- **Pinned Dependencies:** All Python dependencies (`pyproject.toml`) and JavaScript packages (`package.json`) are cryptographically locked with exact hashes.
