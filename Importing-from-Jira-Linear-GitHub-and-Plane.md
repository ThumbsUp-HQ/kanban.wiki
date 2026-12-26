# Importing from Jira, Linear, GitHub Issues, and Plane

Bring your backlog, comments, labels, sprints, and attachments into 👍kanban in minutes with a zero-risk dry-run preview. Messy Atlassian Document Format (ADF) and HTML descriptions convert cleanly into portable Markdown, and every old ticket ID (`JIRA-101`, `ENG-42`, `GH-88`) redirects automatically forever so links in pull requests, commits, and docs never break.

---

## 1. Overview and Lossless Migration Philosophy

Switching issue trackers usually fails in three places: rich-text formatting turns into broken HTML, attachments get left behind on external storage, and historical ticket keys in git commits or PR descriptions turn into dead `404` links.

👍kanban handles all four platforms in the built-in **Migration Import Studio** (`/admin/imports`) with three guarantees:

1. **Zero-Surprise Dry-Run Preview:** Every import runs Stage 1 inside a database savepoint first (`dry_run=true`) so you can inspect exact counts of tickets to create, update, or leave unchanged before writing a single row.
2. **Clean Markdown Conversion:** Proprietary Jira Atlassian Document Format (ADF) trees and raw HTML convert automatically into sanitized UTF-8 Markdown (with UTF-16 lone-surrogate rejection and hidden-DOM paste sanitization), while attachments stream safely into local content-addressed storage.
3. **Permanent Redirects for Old Ticket Keys (`IssueKeyAlias`):** Historical IDs like `JIRA-101`, `ENG-42`, or `GH-88` stay registered permanently so both browsers and API clients still resolve them after cutover.

![Migration Import Studio showing Linear source tab selected alongside Plane, Jira, and GitHub Issues tabs](images/slice4-imports-multi-source-tabs.png)

### What Carries Over From Each Source

| Source Tracker | Export Format | What Imports | Cycles, Labels & Relations | Attachments |
| :--- | :--- | :--- | :--- | :--- |
| **Jira Cloud & Server/DC** | JSON export bundle / REST dump | Issues, subtasks, comments, worklogs, links | ADF/HTML converted to Markdown; user mapping | Streamed via SSRF-guarded media shield |
| **Linear** | Linear JSON or CSV export | Issues, cycles, modules, relations, triage states | Issue relations, blockers, and cycles preserved | Fetched with token authorization |
| **GitHub Issues** | `gh issue list` or REST JSON | Issues, PR references, milestones, labels | Milestones mapped to Cycles; labels mapped to Project Labels | Downloaded and SHA-256 hashed |
| **Plane** | Native Plane JSON export bundle | Workspaces, projects, states, issues, cycles, modules, comments, members | 1:1 graph preservation | Media streamed through media shield |
| **Portable 👍kanban Bundle** | `.tar.gz` archive | Full workspace entities, docs, pages, stickies, links | Preserves exact relationships and SHA-256 manifest | Included inside verified archive |

---

## 2. Four-Step Self-Serve Import Walkthrough

Open **Admin -> Migration** (`/admin/imports`) as a server administrator (confirming your AAL2 sudo prompt when asked):

1. **Step 1 - Pick Your Source Tab & Upload Export:** Click **Plane**, **Jira**, **GitHub Issues**, or **Linear**, then drag and drop your export file (or click **Paste Raw JSON** / **Paste Raw JSON/CSV**).

   ![Migration Import Studio Desktop Light view showing Plane export upload dropzone and Target Workspace Slug field](images/slice4-imports-1440x900-light.png)

2. **Step 2 - Choose Target Workspace, Project & User Mapping:** Leave **Target Workspace Slug** blank to import into your active workspace, set a **Target Project Key** (defaults to `JIRA`, `GH`, or `LIN`, or point multiple imports into an existing key such as `KAN` to merge projects), and optionally expand **Advanced Import Options** to map legacy user IDs or emails to local accounts.
3. **Step 3 - Preview Dry-Run Diff:** Click **Stage 1: Preview Dry-Run Diff** (`dry_run=true`). Review the exact cards for **Issues To Create**, **Issues To Update**, **Issues Unchanged**, and **Sequence Watermark** with zero database mutations.

   ![Stage 1 Dry-Run Simulation Preview showing Issues To Create, Issues To Update, Issues Unchanged, Sequence Watermark, and Stage 2 Execute Live Import button](images/71-plane-migration-dry-run.png)

4. **Step 4 - Execute Live Import:** Click **Stage 2: Execute Live Import** (`dry_run=false`). All records commit inside a single atomic PostgreSQL transaction.

### Setting-by-Setting Technical Reference

Each source tab posts to its dedicated backend endpoint (`POST /api/v1/admin/imports/plane`, `POST /api/v1/admin/imports/jira`, `POST /api/v1/admin/imports/github`, and `POST /api/v1/admin/imports/linear`) with these controls:

1. **Source Bundle Payload (`bundle_data` or `bundle_name`):** The uploaded or pasted JSON/CSV export payload (or staged path under imports storage). Validates expected source schemas, maps workflow states to canonical categories, and normalizes descriptions and comments to CommonMark.
2. **Target Workspace Slug (`workspace_slug`):** Optional destination workspace slug. Defaults to the caller's active workspace when omitted.
3. **Target Project Key (`project_key`):** Optional destination prefix (2 to 10 uppercase alphanumeric characters such as `JIRA`, `GH`, `LIN`, or an existing key like `KAN`). Creates the project automatically if missing, or merges into an existing project while preserving every upstream key in `issue_key_aliases`.
4. **Dry-Run Simulation Toggle (`dry_run`):** When `true`, executes inside a rollback savepoint and returns an `ImportDiffReport` without modifying PostgreSQL. When `false`, commits atomically only after full validation passes.
5. **Custom User Mapping JSON (`user_map`):** Optional JSON dictionary mapping legacy usernames, emails, or external account IDs to 👍kanban accounts:

   ```json
   {
     "557058:ba01fb4a-28e4-4a27-a641-752a71d87e0b": "alice@example.com",
     "bob.builder@jira.local": "bob@example.com"
   }
   ```

The Migration Import Studio is responsive across desktop light/dark themes, tablet, and mobile viewports so operators can inspect diffs or trigger exports from any screen:

| Plane Source & Dark Theme | Tablet Landscape & Portrait | Mobile Portrait |
| :---: | :---: | :---: |
| ![Plane Import Studio](images/49-admin-plane-import-studio.png) ![Migration Import Studio Dark Theme](images/slice4-imports-1440x900-dark.png) | ![Migration Import Studio Tablet Landscape](images/slice4-imports-1024x768-tablet-landscape.png) ![Migration Import Studio Tablet Portrait](images/slice4-imports-768x1024-tablet-portrait.png) | ![Migration Import Studio Mobile Portrait](images/slice4-imports-390x844-mobile-portrait.png) |

---

## 3. Export Recipes for Jira, Linear, GitHub Issues, and Plane

### Importing from Jira Cloud or Server/DC

1. Export your project issues as JSON from Jira (or via Jira REST API search export). Ensure descriptions and comments include Atlassian Document Format (ADF) JSON or HTML.
2. In `/admin/imports`, select the **Jira** tab and upload or paste the JSON bundle.
3. Expand **Advanced Import Options** and paste your `user_map` JSON matching Jira account IDs or emails to 👍kanban user emails or `@handles`.
4. Run **Stage 1: Preview Dry-Run Diff** to verify ADF-to-Markdown conversion, then click **Stage 2: Execute Live Import**.

### Importing from Linear

1. In Linear, export your workspace data via **Settings -> Workspace -> Export** (JSON or CSV).
2. In `/admin/imports`, select the **Linear** tab and upload or paste the file.
3. Set **Target Project Key** (defaults to `LIN`) and supply optional `user_map` overrides.
4. Run **Stage 1: Preview Dry-Run Diff**, verify cycle and relation counts, then click **Stage 2: Execute Live Import**.

### Importing from GitHub Issues

1. Export all issues (open and closed) with comments, labels, milestones, and assignees in one `gh` CLI command:

   ```bash
   gh issue list --state all --limit 1000 --json number,title,body,state,labels,milestone,comments,assignees > gh-issues.json
   ```

2. In `/admin/imports`, select the **GitHub Issues** tab and upload `gh-issues.json`.
3. Milestones map automatically to Sprint Cycles and GitHub labels map to Project Labels.
4. Run **Stage 1: Preview Dry-Run Diff**, then click **Stage 2: Execute Live Import**.

### Importing from Plane

1. Generate an export JSON bundle from Plane (**Settings -> Export -> JSON**, or `uv run kanban-ctl import plane dump-db --out-dir <export_dir>` using `PLANE_DATABASE_URL` or a mode `0600` secret file for direct self-hosted exports).
2. In `/admin/imports`, select the **Plane** tab and upload or paste the export bundle.
3. Run **Stage 1: Preview Dry-Run Diff**, confirm project/state/cycle counts, then click **Stage 2: Execute Live Import**.

---

## 4. Legacy Key Alias Routing and HTTP 308 Permalinks

Once your backlog moves to 👍kanban, tickets receive clean sequential keys under your target project (such as `KAN-1`, `KAN-2`), while every imported legacy key (`JIRA-101`, `ENG-42`, `GH-88`) is saved in `issue_key_aliases`.

- **Browser visits:** Navigating to `/api/v1/issues/JIRA-101` (with `Accept: text/html`) returns `HTTP 308 Permanent Redirect` pointing directly to `/projects/KAN/issues/KAN-1`.
- **API & MCP clients:** Querying `GET /api/v1/issues/JIRA-101` with `Accept: application/json` returns `200 OK` JSON immediately along with the response header `X-Kanban-Canonical-Key: KAN-1`.
- **Cross-project merging:** Import two or more legacy projects (`MOBILE` and `API`) into a single 👍kanban project (`ENG`) by setting **Target Project Key** to `ENG` on each import. Both old prefixes resolve unambiguously to their merged tickets.

<details>
<summary><strong>Under the Hood: issue_key_aliases Schema & Redirect Flow</strong></summary>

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

```mermaid
sequenceDiagram
    participant Browser as Web Browser (Accept: text/html)
    participant APIClient as API Client (Accept: application/json)
    participant API as FastAPI Issue Router (/api/v1/issues/{key})
    participant DB as PostgreSQL (issues and issue_key_aliases)

    Browser->>API: GET /api/v1/issues/JIRA-101 (Accept: text/html)
    API->>DB: Query issue_key_aliases ('JIRA-101' -> 'KAN-1')
    API-->>Browser: HTTP 308 Permanent Redirect (Location: /projects/KAN/issues/KAN-1)

    APIClient->>API: GET /api/v1/issues/JIRA-101 (Accept: application/json)
    API->>DB: Query issue_key_aliases ('JIRA-101' -> 'KAN-1')
    API-->>APIClient: HTTP 200 OK (X-Kanban-Canonical-Key: KAN-1, JSON payload)
```

</details>

---

## 5. Portable Workspace Bundles (`.tar.gz`)

Move or archive complete workspaces between 👍kanban servers using human-readable `.tar.gz` bundles directly from the **Portable Workspace Export** card at the bottom of `/admin/imports` (or via `POST /api/v1/admin/exports/portable`):

1. Enter **Export Workspace Slug** (leave blank to export your active workspace).
2. Keep **Scrub secrets and sensitive tokens from markdown** enabled (`scrub: true`) when sharing archives across environments so API keys or high-entropy secrets in prose are redacted before download.
3. Click **Download Portable Bundle (.tar.gz)**.

Each archive packages four verified artifacts:
- `entities.jsonl`: Universal spine of issues, stickies, docs, cycles, and modules.
- `docs/`: Canonical UTF-8 Markdown pages with folder hierarchies intact.
- `links.jsonl`: Typed cross-entity `object_links`.
- `manifest.json`: SHA-256 checksums and schema metadata.

---

## 6. Production Cutover Checklist for Large Teams

Planning a formal weekend switchover for hundreds of users? Follow this seven-step cutover sequence:

1. **Stand up target stack & SSO:** Deploy 👍kanban, configure your OIDC/LDAP/Passkey login cards in **Admin -> Auth Cards**, and verify migrations with `uv run kanban-ctl db check-migrations`.
2. **Freeze the legacy tracker:** Switch your old tracker to read-only mode, pause outgoing CI/CD webhooks, and save a timestamped snapshot (`sha256sum -c manifest.sha256`).
3. **Run Stage 1 Dry-Run & verify counts:** Upload exports per project in `/admin/imports`, review entity counts (`Issues To Create`, `Issues To Update`), and adjust `user_map` until zero unexpected principals remain.
4. **Execute Stage 2 Live Import:** Run **Stage 2: Execute Live Import** for each project and verify historical keys (`JIRA-101`) redirect via HTTP 308.
5. **Run the Link Integrity Scan:** Open **Admin -> Diagnostics -> Link Inspector & Purger** (`/admin/link-auditor`), click **Run Integrity Scan**, and confirm zero dangling endpoints or cross-workspace leaks. Optionally run `kanban-ctl cutover verify --bundle-dir <path_to_export_dir> --workspace <slug> --project <key>`.

   ![Invalid Object Link Auditor & Purger in Admin Diagnostics showing integrity metrics and Run Integrity Scan button](images/46-admin-link-auditor.png)

6. **Verify MCP & Realtime health:** Confirm `/mcp/agent`, `/mcp/docs`, and `/mcp/admin` respond cleanly and `/ws` realtime sync passes in Diagnostics.
7. **Switch DNS & keep a 7-day read-only window:** Point your domain to 👍kanban. If an unexpected blocker forces a rollback, restore DNS and replay any new edits from the immutable `activity_records` audit ledger.
