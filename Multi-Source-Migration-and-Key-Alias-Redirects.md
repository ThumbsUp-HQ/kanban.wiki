# [Guide] End-to-End Multi-Source Migration, Key Alias Redirects, and Cross-Project Merge Guide

Comprehensive operator and engineering guide for multi-source migration from Jira, GitHub Issues, Linear, and Plane, legacy issue key alias redirection, cross-project merge mode, and canonical portable workspace bundle governance.

---

## 1. Overview and Lossless Migration Philosophy

Migrating issue tracking infrastructure between legacy platforms often introduces severe data loss: rich-text formatting degrades into corrupted markup, custom field hierarchies fracture, media attachments break into dead hyperlinks, and historical issue keys (`JIRA-101`, `PROJ-42`, `GH-89`, `ENG-42`) vanish, destroying institutional knowledge and breaking permalinks across pull requests, git commits, and documentation.

👍kanban resolves these challenges through an end-to-end, multi-source migration pipeline engineered under three core principles:
1. **Canonical Markdown Normalization:** Ingests proprietary document trees (such as Atlassian Document Format or raw HTML) and converts them into standardized, sanitized UTF-8 Markdown with strict UTF-16 lone surrogate rejection (`0xD800 <= ord(c) <= 0xDFFF`).
2. **Deterministic Key Alias Routing** (`IssueKeyAlias`): Retains every historical issue key from upstream systems in a dedicated alias catalog, providing automatic HTTP 308 permanent redirection across REST API and web interfaces.
3. **Lossless Media Attachment Streaming:** Streams binary assets directly from legacy object stores through HMAC-signed media shields, preventing SSRF attacks and broken image references.

```mermaid
graph TD
    Sources["Source Platforms (Plane, Jira, GitHub, Linear, Portable)"] --> Ingestion["Streaming Ingestion & Sanitization Engine"]
    Ingestion --> MarkdownConv["Canonical Markdown Converter (ADF/HTML -> GFM)"]
    Ingestion --> MediaStream["HMAC Media Proxy Attachment Storage"]
    Ingestion --> AliasRouter["IssueKeyAlias Catalog (308 Redirection Engine)"]
    Ingestion --> RLSInsert["PostgreSQL FORCE RLS Transactional Insertion"]
    RLSInsert --> UniversalGraph["Universal Object Graph (Issues, Stickies, Docs, Links)"]
```

![Migration Import Studio Multi-Source Tabs](images/slice4-imports-multi-source-tabs.png)

---

## 2. Multi-Source Importer Architecture & Source Options

The migration subsystem in `kanban/importer/` and `/api/v1/admin/imports` provides modular ingestion drivers tailored to each platform export format:

### Supported Importers Capability Matrix

| Source Tracker | Input Format | Converted Entities | Custom Fields & Mapping | Attachment Ingestion |
| :--- | :--- | :--- | :--- | :--- |
| **Plane Workspaces** | Native JSON export bundle / API dump | Workspaces, Projects, States, Issues, Cycles, Modules, Comments, Members | 1:1 Universal Object Graph restoration | S3/MinIO media streamed through media shield |
| **Jira Cloud & Server/DC** | JSON export bundle / REST dump | Issues, Subtasks, Comments, Worklogs, Links | Full ADF/HTML to CommonMark conversion, user mapping | Extracted and routed through HMAC media shield |
| **GitHub Issues** | Issues JSON export / REST API dump | Issues, PR references, Milestones, Labels | Milestones mapped to Cycles; Labels mapped to ProjectLabels | Downloaded and cryptographically hashed |
| **Linear** | Linear JSON export / CSV archive | Issues, Cycles, Modules, Relations, Triage states | State taxonomy normalization; relations mapped to object_links | Assets fetched with token authorization |
| **Portable Bundle** | Canonical `.tar.gz` archive (`downloadPortableExport`) | Full workspace spine, entities, docs, pages, stickies | Preserves exact Universal Object Graph schema | Complete asset package with SHA-256 checksums |

![Migration Import Studio - Desktop Light](images/slice4-imports-1440x900-light.png)

### Setting-by-Setting Technical Reference

Each migration operation is configured through specific parameters submitted to the dedicated endpoints (`POST /api/v1/admin/imports/plane`, `POST /api/v1/admin/imports/jira`, `POST /api/v1/admin/imports/github`, `POST /api/v1/admin/imports/linear`):

1. **Source Bundle Payload (`bundle_data` or `bundle_name`):**
   The raw JSON export payload (uploaded or pasted) or file path in imports storage. Each source handler validates expected JSON schemas, maps native statuses to canonical workflow state categories, and extracts textual fields through safe CommonMark converters.

2. **Target Workspace Slug (`workspace_slug`):**
   Identifies the target workspace tenant within PostgreSQL. If specified, the importer attaches entities to this existing workspace; if omitted, the caller's active workspace is used.

3. **Target Project Key (`project_key`):**
   Identifies the destination project prefix (e.g. `KAN`, `JIRA`, `GH`, `LIN`). All imported issues receive sequential sequence IDs under this project key while recording their upstream keys in `issue_key_aliases`.

4. **Dry-Run Validation Flag (`dry_run`):**
   Controls transaction execution mode. When set to `true`, the server processes the payload inside a database savepoint, computes entity count diffs, verifies referential links, and returns an `ImportDiffReport` without committing data. When set to `false`, the operation executes inside an atomic database transaction that rolls back completely if any validation error occurs.

5. **User Mapping Specification (`user_map`):**
   A JSON object providing explicit mappings from source usernames, emails, or account IDs to canonical 👍kanban user accounts. Format: `{"source_username_or_email": "canonical_email_or_handle"}`. Unmapped principals fall back to system defaults.

---

## 3. Legacy Key Alias Routing and HTTP 308 Permalinks

To preserve external hyperlinks in pull requests, commit messages, Slack threads, and external documentation, 👍kanban implements persistent key aliasing.

### Schema and Model Architecture

The `issue_key_aliases` table records historical keys across all imported projects:

```sql
CREATE TABLE issue_key_aliases (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id UUID NOT NULL REFERENCES workspaces(id) ON DELETE CASCADE,
    project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    issue_id UUID NOT NULL REFERENCES issues(id) ON DELETE CASCADE,
    legacy_key VARCHAR(64) NOT NULL,
    source_platform VARCHAR(32) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT clock_timestamp(),
    CONSTRAINT uq_issue_key_aliases_legacy_key UNIQUE (workspace_id, legacy_key)
);
```

### HTTP Redirection Flow (`kanban/api/v1/issues.py:211-218`)

When a user, browser, or external API client requests an issue using an obsolete key (`GET /api/v1/issues/{issue_key}`):
1. The resolver queries `issues` by current key (`project.key + '-' + sequence_id`).
2. If not found, it queries `issue_key_aliases` by `legacy_key` within the caller's authorized workspace.
3. If an alias match exists, the response header `X-Kanban-Canonical-Key: {canonical_key}` is populated.
4. For API clients (where `Accept` is `application/json` or does not request HTML), the REST API returns `200 OK` JSON with the complete issue payload.
5. For browser navigation (where `Accept` includes `text/html` and not `application/json`), the server returns `HTTP 308 Permanent Redirect` with `Location: /projects/{project_key}/issues/{canonical_key}`.

```mermaid
sequenceDiagram
    participant Browser as Web Browser (Accept: text/html)
    participant APIClient as API Client (Accept: application/json)
    participant API as FastAPI Issue Router (/api/v1/issues/{key})
    participant DB as PostgreSQL (issues & issue_key_aliases)

    Browser->>API: GET /api/v1/issues/JIRA-101 (Accept: text/html)
    API->>DB: Query issue_key_aliases ('JIRA-101' -> 'KAN-1')
    API-->>Browser: HTTP 308 Permanent Redirect (Location: /projects/KAN/issues/KAN-1)

    APIClient->>API: GET /api/v1/issues/JIRA-101 (Accept: application/json)
    API->>DB: Query issue_key_aliases ('JIRA-101' -> 'KAN-1')
    API-->>APIClient: HTTP 200 OK (X-Kanban-Canonical-Key: KAN-1, JSON payload)
```

![Migration Import Studio - Tablet Landscape](images/slice4-imports-1024x768-tablet-landscape.png)
![Migration Import Studio - Tablet Portrait](images/slice4-imports-768x1024-tablet-portrait.png)

---

## 4. Step-by-Step Operator Guides for All 4 Sources

### Guide A: Importing from Plane

1. Generate an export bundle from Plane (`Settings -> Export -> JSON`).
2. In 👍kanban, navigate to `/admin/imports` and select the **Plane** tab.
3. Upload the `.json` bundle file or paste the contents into the JSON editor.
4. Review the detected entity metrics (Projects, States, Issues, Cycles, Modules, Comments).
5. Click **Stage 1: Preview Dry-Run Diff** to verify state mapping and idempotency.
6. Click **Stage 2: Execute Live Import** to commit the migration transaction.

### Guide B: Importing from Jira Cloud or Server

1. Generate a Jira JSON backup or query issues via Jira REST API.
2. Ensure descriptions and comments are formatted as ADF JSON or raw HTML.
3. In 👍kanban, select the **Jira** tab in the Migration Import Studio.
4. Paste the Jira export bundle into the payload box.
5. In the User Mapping field, provide a JSON dictionary mapping Jira account IDs or emails to 👍kanban users:
   ```json
   {
     "557058:ba01fb4a-28e4-4a27-a641-752a71d87e0b": "alice@example.com",
     "bob.builder@jira.local": "bob@example.com"
   }
   ```
6. Click **Stage 1: Preview Dry-Run Diff** to verify ADF conversion to CommonMark.
7. Click **Stage 2: Execute Live Import**. All issues receive canonical `KAN-x` keys, and historical keys (`JIRA-101`) are registered as aliases.

### Guide C: Importing from GitHub Issues

1. Export issues from GitHub using the GitHub REST API (`GET /repos/{owner}/{repo}/issues?state=all`) or `gh` CLI:
   ```bash
   gh issue list --state all --limit 1000 --json number,title,body,state,labels,milestone,comments,assignees > gh-issues.json
   ```
2. In the Migration Import Studio, select the **GitHub Issues** tab.
3. Upload `gh-issues.json`. Milestones automatically map to 👍kanban Sprint Cycles; GitHub labels map to Project Labels.
4. Provide username mapping for GitHub handles to corporate email addresses.
5. Execute **Stage 1: Preview Dry-Run Diff** followed by **Stage 2: Execute Live Import**. Old issue keys (`GH-1`, `GH-2`) redirect seamlessly.

### Guide D: Importing from Linear

1. Export your Linear workspace data via `Settings -> Workspace -> Export -> JSON`.
2. In 👍kanban, select the **Linear** tab.
3. Paste the Linear JSON archive. Linear cycles, project modules, and parent-child relations are automatically recognized.
4. Verify user mappings for Linear team members.
5. Execute **Stage 1: Preview Dry-Run Diff** and **Stage 2: Execute Live Import**. Linear identifiers (`ENG-42`) become permanent aliases.

![Migration Import Studio - Mobile Portrait](images/slice4-imports-390x844-mobile-portrait.png)

![Migration Dry-Run and Validation Results](images/71-plane-migration-dry-run.png)

---

## 5. Portable Workspace Bundles (`.tar.gz`)

For exporting portable, human-readable workspace archives between distinct 👍kanban installations:

1. **Export Procedure:** In `/admin/imports` under the **Portable Workspace Export** section (or via `POST /api/v1/admin/exports/portable`), enter the target workspace slug, toggle **Scrub secrets and sensitive tokens from markdown** (`scrub: true`) if sensitive tokens should be redacted from text and markdown fields, and click **Download Portable Bundle (.tar.gz)**.
2. **Bundle Contents:**
   - `entities.jsonl`: Universal spine of issues, stickies, docs, cycles, and modules.
   - `docs/`: Canonical Markdown documents with intact folder hierarchies.
   - `links.jsonl`: Typed `object_links` representing graph topology.
   - `manifest.json`: Cryptographic SHA-256 manifest and schema version metadata.
