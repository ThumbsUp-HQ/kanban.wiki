# REST API, Webhooks, and OpenAPI Guide

Integrate internal dashboards, CI pipelines, and bidirectional sync bots against a self-hosted OpenAPI 3.1.0 backend that never drifts from production code. Built-in offline Swagger UI (`/api/docs`) and ReDoc (`/api/redoc`) eliminate third-party CDN dependencies, while `ETag` optimistic concurrency, scoped Bearer tokens, and structured RFC 7807 error responses prevent silent data overwrites and guesswork debugging.

---

## Overview

Software projects that manually maintain static wiki pages for hundreds of REST endpoints suffer from documentation drift: code evolves, parameters change, and static docs fall behind.

👍kanban uses an **In-Code OpenAPI Single Source of Truth** architecture:
- All REST endpoints declare Pydantic models, FastAPI docstrings, summaries, response schemas, and parameter constraints directly in Python source (`kanban/api/v1/*.py`).
- The canonical OpenAPI 3.1.0 specification is generated automatically by FastAPI at `/api/openapi.json` (with `/openapi.json` redirecting HTTP `307`) and exported in-repo at `kanban/web/openapi.json` (`332` paths, `439` operations, `469` schemas, regenerated via `python -m kanban.tools.export_openapi kanban/web/openapi.json`).
- Interactive documentation is served directly from the application server at `/api/docs` (offline Swagger UI with local `/api/docs/docs.css` and zero external CDNs) and `/api/redoc` (ReDoc).
- The React frontend generates its strictly typed TypeScript SDK directly from the exported schema (`pnpm --dir kanban/web run gen:api` producing `kanban/web/src/api/schema.gen.ts`).

```mermaid
flowchart LR
    subgraph Backend["FastAPI Backend Source"]
        Pydantic["Pydantic Schemas and Field Validators"]
        Routes["332 FastAPI Paths - kanban/api/v1/*.py"]
    end

    subgraph SchemaGen["Canonical OpenAPI Export"]
        OpenAPI["OpenAPI 3.1.0 JSON - /api/openapi.json"]
    end

    subgraph Frontend["TypeScript Client and UI"]
        TSGen["openapi-typescript - pnpm run gen:api"]
        SDK["Type-Safe Client SDK - src/api/schema.gen.ts"]
        UI["React 19 SPA - Board, Drawer, Studios"]
    end

    Pydantic --> Routes
    Routes -->|"Automatic Introspection"| OpenAPI
    OpenAPI -->|"Code Generation"| TSGen
    TSGen --> SDK
    SDK --> UI
```

---

## Documentation and Schema Endpoints

When running 👍kanban in either standalone mode or multi-container production mode, developers and integrators can inspect live API contracts at:

| Endpoint / File | Interface | Purpose |
| :--- | :--- | :--- |
| **`/api/docs`** | Swagger UI | Interactive API explorer served with local `/api/docs/docs.css`, strict CSP headers, and zero external CDNs. |
| **`/api/redoc`** | ReDoc | Responsive endpoint and schema reference rendered directly from the app server. |
| **`/api/openapi.json`** | Raw OpenAPI 3.1.0 JSON | Machine-readable FastAPI schema (`332` paths, `439` operations, `469` schemas). |
| **`/openapi.json`** | HTTP `307` Redirect | Redirects `GET` and `HEAD` requests to `/api/openapi.json`. |
| **`kanban/web/openapi.json`** | In-Repo JSON Snapshot | Version-controlled OpenAPI specification validated in CI. |
| **`kanban/web/src/api/schema.gen.ts`** | Generated TypeScript SDK | Strictly typed request parameters, payloads, and response schemas. |
| **`kanban/api/v1/*.py`** | In-Code Python Source | Authoritative FastAPI route docstrings, tags, and Pydantic `Field` constraints. |

---

## REST API Architectural Principles

```mermaid
sequenceDiagram
    autonumber
    actor Client as Client / Agent
    participant FastAPI as FastAPI Router
    participant Auth as Auth and AAL2 Dependency
    participant DB as PostgreSQL (FORCE RLS)
    participant San as Markdown Sanitizer

    Client->>FastAPI: HTTP PATCH /api/v1/issues/{id} (If-Match: ETag)
    FastAPI->>Auth: Validate Session / Bearer Token and AAL2 Level
    alt Invalid Auth or Missing AAL2
        Auth-->>Client: 401 Unauthorized / 403 Forbidden (RFC 7807)
    else Authenticated
        Auth->>DB: BEGIN TX and SET LOCAL app.current_principal_id = :id
        FastAPI->>DB: Check ETag and Select Row under FORCE RLS
        alt ETag Mismatch (Lost Update Detected)
            FastAPI-->>Client: 412 Precondition Failed
        else ETag Matched
            FastAPI->>San: Sanitize Hostile Unicode and HTML
            San-->>FastAPI: Clean Canonical Markdown
            FastAPI->>DB: UPDATE issue and Append Activity Ledger
            DB-->>FastAPI: Commit TX
            FastAPI-->>Client: 200 OK (New ETag, Sanitized Payload)
        end
    end
```

Every REST endpoint in 👍kanban enforces four architectural invariants:

### 1. Consistent RFC 7807 Error Responses
All error responses return structured `application/problem+json` documents (`kanban/api/problems.py`) with a stable machine-readable `code`, correlating `request_id` (`x-request-id` header), and direct troubleshooting metadata (`doc_href`, `help_summary`):

```json
{
  "type": "urn:kanban:problem:LOCKOUT_PREVENTED",
  "title": "Lockout Prevented",
  "status": 409,
  "code": "LOCKOUT_PREVENTED",
  "detail": "Cannot disable the sole remaining active admin authentication card.",
  "request_id": "req_01932e6b7341789abc01123456789abc",
  "doc_href": "/docs/multi-card-authentication-studio#lockout-prevention",
  "help_summary": "Cannot disable or delete the last active administrator authentication card."
}
```

### 2. Multi-Factor Authenticator Assurance Level 2 (AAL2)
Every route under `/api/v1/admin/*` enforces multi-factor verification at the FastAPI dependency layer:

```python
@router.post(
    "/admin/auth/cards/{card_id}/reorder",
    dependencies=[Depends(require_admin_aal2)],
    summary="Reorder Authentication Cards",
    description="Updates sort rank of an authentication card. Enforces AAL2 admin session."
)
async def reorder_auth_card(...): ...
```

Automated security contract tests execute `assert_admin_routes_protected`, failing CI if any route under `/api/v1/admin/*` omits `Depends(require_admin_aal2)`.

### 3. Concurrency Protection with ETag and `If-Match`
To prevent lost updates when engineers or AI agents edit the same ticket concurrently:
- Read endpoints return an `ETag` header derived from the object version.
- Mutation endpoints (`PATCH /api/v1/issues/{id}`, `PUT /api/v1/docs/{id}`) accept an `If-Match` header.
- If the stored database version differs from the client's `If-Match` header, the backend rejects the write with `412 Precondition Failed` (`current_etag` included in the RFC 7807 payload).

### 4. Scoped Bearer Tokens and Fail-Closed Database Isolation
Integrations authenticate with either browser session cookies or scoped `Authorization: Bearer <token>` credentials (`kb_agt_*`, `kb_doc_*`, `kb_adm_*`, `kb_eat_*`) issued from MCP Access Studio or RFC 8693 workload exchange. Route handlers never query PostgreSQL as a superuser: each request binds `SET LOCAL app.current_principal_id` and `CredentialBoundary` context inside an explicit transaction so unprivileged `kanban_app` connections fail closed under `FORCE ROW LEVEL SECURITY`.

---

## Inbound and Outbound Webhooks

👍kanban supports both incoming source-control webhooks and outgoing event subscriptions without exposing internal network targets:

- **Inbound SCM Webhooks (`/api/v1/webhooks/git/*`):** Defined in `kanban/api/v1/webhooks_scm.py`, the inbound receiver handles GitHub (`x-github-event`, `x-github-delivery`), GitLab (`x-gitlab-event`), and Forgejo/Gitea (`x-forgejo-event`, `x-gitea-event`) payloads. It enforces a 1 MiB (`1_048_576` bytes) body limit, verifies provider signatures against envelope-encrypted secrets, rate limits by spoof-resistant client IP (`120` requests / 60s), and links referenced ticket keys (`[A-Z][A-Z0-9_]{1,15}-\d+`) to issue provenance.
- **Administrative Outbound Webhooks (`/api/v1/admin/webhooks`):** Managed in `kanban/api/v1/admin/webhooks.py` behind `Depends(require_admin_aal2)`, outbound subscriptions allow workspace or project-scoped event delivery. Signing secrets are sealed with `MASTER_KEK` envelope encryption, and delivery targets are resolved through `resolve_and_select_pinned_ip` to block SSRF into loopback, RFC 1918, or metadata networks.

---

## Route Module Organization

The `332` REST API paths (`439` operations across `469` schemas) are organized into domain modules under `kanban/api/v1/`:

```
kanban/api/v1/
|-- auth_*.py                # Multi-card auth (cards, identities, ldap, local, mcp_keys, mfa, oidc, session, setup, webauthn)
|-- workspaces.py            # Workspace provisioning, member invitations, workspace theme
|-- projects.py              # Project lifecycle, custom states, member bindings, project_config.py
|-- issues.py                # Work items, quick-create, property updates, sub-tasks, comments.py
|-- issue_*.py               # Issue operations (archive, copy, csv, delete, move, provenance, trees, workflow, workpad)
|-- cycles.py                # Sprint cycles, rollover automation, velocity tracking
|-- modules.py               # Functional modules, completion tracking, feature grouping
|-- docs.py                  # Hierarchical project documentation, ltree traversal, version diffs
|-- stickies.py              # Digital stickies, color categorization, sticky_promo_ai.py smart promotion
|-- custom_fields*.py        # Custom fields, custom_field_approvals.py, custom_field_execution.py
|-- transitions.py           # Workflow transitions, workflow_hooks.py, gate evaluation
|-- search.py                # Hybrid lexical and semantic search endpoints
|-- media_proxy.py           # Cookieless, HMAC-signed external image proxy (GET /api/v1/media-proxy)
|-- oauth.py                 # OAuth 2.0 / OIDC provider endpoints, PKCE, device code authorization
|-- public_shares.py         # Scoped read-only project share tokens (shr_*)
|-- remote_runners.py        # Distributed mTLS runner enrollment and WebSocket dispatch
|-- repo_bindings.py         # Remote git repository bindings and runner pools
|-- webhooks_scm.py          # Inbound GitHub, GitLab, and Forgejo/Gitea SCM webhooks
|-- agent_definitions.py     # Agent definition catalog and validation
|-- admin/                   # Admin-only AAL2 governance modules (Depends(require_admin_aal2))
|   |-- auth_cards.py        # Multi-card auth administration
|   |-- destructive.py       # Blast-radius calculations and 2-stage confirmations
|   |-- link_auditor.py      # Universal Object Graph link audits and purge
|   |-- webhooks.py          # Outbound webhook subscriptions and delivery logs
|   |-- workload_identities.py # RFC 8693 OIDC workload identity policies
|   `-- workspace_settings.py  # Workspace configuration and security controls
`-- system*.py               # Platform summary, status, licensing, health, and CycloneDX 1.5 SBOM
```

---

## Generating Client SDKs and Syncing Schemas

To update the frontend TypeScript client after modifying backend FastAPI route signatures:

```bash
# Step 1: Export latest OpenAPI JSON from the FastAPI application
python -m kanban.tools.export_openapi kanban/web/openapi.json

# Step 2: Regenerate the TypeScript SDK types
pnpm --dir kanban/web run gen:api

# Step 3: Verify TypeScript compilation
pnpm --dir kanban/web run build
```

Automated CI checks keep backend Python routes, `kanban/web/openapi.json`, and `schema.gen.ts` synchronized without manual maintenance.

---

## Administrative API and MCP Key Surfaces

The REST API shares its permission model with the Model Context Protocol (MCP) gateway, exposing token scoping, rotation, and live system health diagnostics in the admin interface.

![Personal MCP Keys and Connected Apps studio showing Project, Workspace, and Global scope tiers](images/13-mcp-access-studio.png)

![Unified Admin Diagnostics and Link Inspector Studio showing subsystem health cards](images/26-system-settings.png)
