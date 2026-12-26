# Welcome to 👍kanban Documentation

Everything your team needs to plan sprints, write engineering docs, and coordinate AI coding agents in one self-hosted workspace, with zero feature or SSO paywalls under Apache-2.0.

---

## Choose Your Starting Path

| If you want to... | Start here | Time |
| :--- | :--- | :--- |
| **Start in 2 Minutes** | [Getting Started with 👍kanban](Getting-Started) - Spin up Docker, claim your admin account, and create your first board | 2 min |
| **Import from Jira, Linear, GitHub, or Plane** | [Importing from Jira, Linear, GitHub Issues, and Plane](Importing-from-Jira-Linear-GitHub-and-Plane) - Dry-run preview, Markdown conversion, and permanent old-key redirects | 5 min |
| **Connect Claude Code, Cursor, Codex, or Gemini** | [Connecting Coding Agents via MCP](Connecting-Coding-Agents-via-MCP) - 60-second MCP setup with compact YAML and project-scoped keys | 2 min |
| **Self-Host for Your Team** | [Self-Hosting with Docker, HTTPS Reverse Proxy, and Encrypted Backups](Self-Hosting-Docker-and-Backups) - Caddy/Nginx HTTPS, AES-256 backups, and Compose scaling | 10 min |

---

## Visual Tour

### Boards, 5 Project Views, and Swimlanes

Switch between **Board**, **Issues** (List), **Table**, **Calendar**, and **Timeline** on the exact same backlog. Slice boards into 2D swimlanes, edit statuses inline in Table view, and trace `BLOCKS` dependency arrows across dates in Timeline view.

| Kanban Board | Inline Table Editing | Dependency Timeline |
| :---: | :---: | :---: |
| ![Kanban Board view showing Backlog, Todo, In Progress, and In Review columns](images/06-board-view.png) | ![Table view with inline State dropdown and Cycle assignment](images/37-table-inline-editing.png) | ![Timeline view with dashed BLOCKS dependency arrows across weeks](images/38-timeline-blocks-arrows.png) |

### Stickies, Nested Docs, and AI Agents

Jot fast notes on color-coded **Stickies** (`Coral`, `Lavender`, `Mint`, `Sky`, `Amber`) and promote mature notes into nested **Docs** with live Mermaid diagrams. Give coding agents scoped MCP keys and enforce read-only AI QA checks before tickets land in `Done`.

| Project Stickies | Nested Docs & Diagrams | Scoped MCP Keys | Automated QA Done Gate |
| :---: | :---: | :---: | :---: |
| ![Workspace Stickies grid showing Coral, Lavender, Mint, Sky, and Amber cards](images/33-stickies-palette-grid.png) | ![Project Docs 3-pane editor with nested pages, Mermaid diagram, and Outline rail](images/11-docs-hierarchy-view.png) | ![MCP Access Key & Config Snippet modal for Claude Code, Cursor, Gemini CLI, Antigravity, and Codex](images/58-mcp-client-snippets-mint.png) | ![Ticket approved to Done by automated Reality-Checker QA gate](images/66-qa-gate-positive-approved-done.png) |

---

## Everyday Shortcuts

Fly through triage and navigation without touching the mouse:

- `Ctrl+K` / `Cmd+K`: Open the global **Command Palette** to jump to any ticket, view, doc, or setting.
- `C`: Open the quick-create ticket modal from anywhere in a project.
- `Shift+W` / `Shift+P`: Switch workspaces or projects in place without losing your view.
- `[`: Collapse or expand the left navigation sidebar.
- `?`: Open the full keyboard shortcuts cheat sheet.

![Global Command Palette showing quick navigation actions and issue search](images/23-command-palette.png)

---

## Why Teams Switch to 👍kanban

| What Matters | Typical SaaS Trackers | 👍kanban (Apache-2.0) |
| :--- | :--- | :--- |
| **SSO, LDAP & Passkeys** | Locked behind Enterprise per-seat add-ons | Google/OIDC, Active Directory/LDAPS, Passkeys, and TOTP included free |
| **AI Coding Agent Context** | 50 to 120+ raw JSON endpoints burning context tokens | 10 focused coding tools returning compact YAML (`>=78%` smaller) |
| **Automated QA Gates** | Webhooks or paid marketplace plugins without repo verification | Built-in instant column rules + background read-only Git QA gates |
| **Boards, Docs & Stickies** | Split across separate paid products (Jira + Confluence) | Unified workspace where Stickies promote to Docs in one click |
| **Data Isolation** | Application-layer checks where bugs can leak rows | Database-enforced PostgreSQL Row-Level Security + `🛡️` Access Inspector |
| **Self-Hosting** | Cloud-only or complex multi-service stacks | Single `docker run` / Compose file up to 5-network production stack |

Looking for the full 50-feature side-by-side breakdown (plus honest non-goals)? Read [Comparing 👍kanban against the others](Feature-Comparison).

---

## Browse All Guides

### 1. Start & Switch
1. [Getting Started with 👍kanban](Getting-Started) - Boot with Docker, claim admin access, create your first board, and connect a coding agent.
2. [Importing from Jira, Linear, GitHub Issues, and Plane](Importing-from-Jira-Linear-GitHub-and-Plane) - Dry-run migrations, clean Markdown conversion, and permanent old-key redirects.
3. [Comparing 👍kanban against the others](Feature-Comparison) - 50-feature capability matrix and honest non-goals.

### 2. Boards, Sprints, Docs & Analytics
1. [Kanban Boards, 5 Project Views, and Swimlanes](Boards-Views-and-Swimlanes) - Drag-and-drop columns, WIP limits, filters, 2D swimlanes, and saved views.
2. [Tickets, Sub-Tasks, Collaborators, and Activity History](Tickets-Subtasks-and-Activity) - Slide-over drawer, fullscreen studio, assignees, blockers, and safe delete.
3. [Sprints (Cycles), Milestones (Modules), and Roadmaps](Cycles-Sprints-and-Modules) - Automatic sprint rollover and milestone progress tracking.
4. [Sticky Notes, Project Docs, and One-Click AI Spec Promotion](Sticky-Notes-and-Project-Docs) - Color-coded stickies, nested doc trees, highlight-to-ticket, and diffs.
5. [Rich Markdown Editor, Live Diagrams, and Inline AI Autocomplete](Markdown-Editor-Diagrams-and-AI-Autocomplete) - Mermaid previews and privacy-safe inline ghost text.
6. [Custom Fields, Formulas, and Computed Badges](Custom-Fields-and-Calculated-Metrics) - Dropdowns, calculated formulas, display pills, and dry-run testing.
7. [Delivery Analytics, Bottlenecks, and Release Forecasting](Delivery-Analytics-and-Forecasting) - Cumulative Flow, Cycle/Lead percentiles, Aging WIP, and ship-date forecasts.
8. [Keyboard Shortcuts and Command Palette](Keyboard-Shortcuts-and-Command-Palette) - Fast keyboard triage and workspace switching.

### 3. AI, Coding Agents & Automated Workflows
1. [Connecting Coding Agents via MCP](Connecting-Coding-Agents-via-MCP) - Setup for Claude Code, Cursor, Codex, Antigravity, Gemini, and CI/CD OIDC.
2. [Using AI Agents and Runners](Using-AI-Agents-and-Runners) - Bring-your-own OpenAI/Gemini or offline Ollama, spending caps, claims, and kill switches.
3. [Automating Workflows and QA Gates](Automating-Workflows-and-QA-Gates) - Instant column rules and read-only AI "Done" gates.
4. [MCP Tools and Commands](MCP-Tools-and-Commands) - Cheat sheet for all 25 coding, docs, and admin tools.

### 4. Self-Hosting, SSO & Admin
1. [Self-Hosting with Docker, HTTPS Reverse Proxy, and Encrypted Backups](Self-Hosting-Docker-and-Backups) - Single-container launch, Caddy/Nginx HTTPS, encrypted `.kbbak` backups, and Compose export.
2. [Single Sign-On (SSO), Active Directory / LDAP, Passkeys, and 2FA](SSO-LDAP-Passkeys-and-2FA) - OIDC, LDAPS group sync, hardware Passkeys, TOTP, and lockout protection.
3. [Roles, Team Permissions, and Guest Access](Roles-Permissions-and-Guest-Access) - Built-in tiers, guest isolation, custom role builder, and `🛡️` Access Inspector.
4. [Workspace, Project, and Admin Settings Guide](Workspace-Project-and-Admin-Settings) - Visual map of workspace, project, personal, and server settings.
5. [System Health Checks, Troubleshooting, and Database Integrity](System-Health-and-Troubleshooting) - Live DB/WebSocket diagnostics and broken-link scanner.

### 5. Under the Hood: Security, API & Internals
1. [REST API, Webhooks, and OpenAPI Guide](REST-API-and-OpenAPI-Guide) - OpenAPI 3.1 endpoints, `/api/docs`, ETags, and RFC 7807 errors.
2. [How Permissions and Database Row-Level Security Work](Database-Row-Level-Security-and-Access-Model) - PostgreSQL `FORCE RLS`, timing-normalized `404`s, and explicit `DENY` rules.
3. [Network Isolation and STRIDE Threat Model](Security-Architecture-and-Threat-Model) - Five isolated container networks, CSP, key hierarchy, and threat mitigations.
4. [Passwordless CI/CD OIDC and Service Authentication](Workload-OIDC-and-Service-Authentication) - Short-lived OIDC workload tokens with replay protection.
5. [How Agent Leases, Workpads, and Secret Scanning Work](How-Agent-Leases-and-Secret-Scanning-Work) - Ticket leases, private workpads, rework circuit breakers, and entropy secret blocking.
6. [Multi-Container Architecture and 5-Network Isolation](Multi-Container-and-5-Network-Architecture) - Scaling from standalone single-container to compartmentalized Compose.
7. [How Connected Tickets, Docs, and Link Auditing Work](Object-Graph-and-Link-Auditing-Architecture) - Unified object graph and automated 7-class link auditing.
8. [Real-Time Board Sync and WebSocket Resilience](Real-Time-Updates-and-WebSockets) - `/ws` and `/sse` fallback with reconnect replay.
9. [Markdown Sanitization, Paste Protection, and Image Proxy](Markdown-Sanitization-and-Media-Security) - Paste-jacking pruning, sandboxed SVG/Mermaid, and SSRF-safe media proxy.
10. [Sandboxed Custom Scripts and JSON Payload Limits](Sandboxed-Custom-Scripts-and-JSON-Limits) - Wasmtime/`nsjail` execution limits and iterative JSON depth/size guards.
