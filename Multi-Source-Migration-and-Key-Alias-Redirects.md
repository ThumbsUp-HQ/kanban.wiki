# [Guide] End-to-End Multi-Source Migration, Key Alias Redirects, and Cross-Project Merge Guide

Comprehensive operator and engineering guide for multi-source migration from Jira, GitHub Issues, Linear, and Plane-DB, legacy issue key alias redirection, cross-project merge mode, and canonical CSV import/export governance.

---

## 1. Overview and Lossless Migration Philosophy

Migrating issue tracking infrastructure between legacy platforms often introduces severe data loss: rich-text formatting degrades into corrupted markup, custom field hierarchies fracture, media attachments break into dead hyperlinks, and historical issue keys (`JIRA-101`, `PROJ-42`, `GH-89`) vanish, destroying institutional knowledge and broken permalinks across pull requests and documentation.

👍kanban resolves these challenges through an end-to-end, multi-source migration pipeline engineered under three core principles:
1. **Canonical Markdown Normalization:** Ingests proprietary document trees (such as Atlassian Document Format or raw HTML) and converts them into standardized, sanitized UTF-8 Markdown with strict UTF-16 lone surrogate rejection.
2. **Deterministic Key Alias Routing (`IssueKeyAlias`):** Retains every historical issue key from upstream systems in a dedicated alias catalog, providing automatic HTTP 301/308 redirection across REST API and web interfaces.
3. **Lossless Media Attachment Streaming:** Streams binary assets directly from legacy object stores (e.g. MinIO or S3) through HMAC-signed media shields, preventing SSRF attacks and broken image references.

```mermaid
graph TD
    Sources["Source Platforms (Jira, GitHub, Linear, Plane-DB, CSV)"] --> Ingestion["Streaming Ingestion & Sanitization Engine"]
    Ingestion --> MarkdownConv["Canonical Markdown Converter (ADF/HTML -> GFM)"]
    Ingestion --> MediaStream["HMAC Media Proxy Attachment Storage"]
    Ingestion --> AliasRouter["IssueKeyAlias Catalog (301/308 Redirection Engine)"]
    Ingestion --> RLSInsert["PostgreSQL FORCE RLS Transactional Insertion"]
    RLSInsert --> UniversalGraph["Universal Object Graph (Issues, Stickies, Docs, Links)"]
```

---

## 2. Multi-Source Importer Architecture

The migration subsystem in `kanban/importer/` provides modular importers tailored to specific platform export formats:

### Supported Importers and Capability Matrix

| Source Tracker | Input Format | Converted Entities | Custom Fields & Mapping | Attachment Ingestion |
| :--- | :--- | :--- | :--- | :--- |
| **Jira Cloud & Server/DC** | JSON export bundle / REST dump | Issues, Subtasks, Comments, Worklogs, Links | Full ADF/HTML to Markdown conversion, user account mapping | Extracted and routed through HMAC media shield |
| **GitHub Issues** | Issues JSON export / REST API dump | Issues, Pull Request links, Milestones, Labels | Milestones mapped to Cycles; Labels mapped to ProjectLabels | Downloaded and cryptographically hashed |
| **Linear** | Linear JSON export / CSV archive | Issues, Cycles, Modules, Relations, Triage states | State taxonomy normalization; relations mapped to object_links | Assets fetched with token authorization |
| **Plane-DB** | PostgreSQL dump + MinIO bucket (`scripts/export_plane_db.py`) | Workspaces, Projects, States, Issues, Docs, Stickies | 1:1 Universal Object Graph restoration | Direct streaming from MinIO S3 bucket |
| **Canonical CSV** | RFC 4180 CSV / Password-Protected ZIP (AES-256) (`KAN-316`) | 16-column canonical work items | JSON-encoded custom fields; CWE-1236 neutralized | Attachment metadata linked via URLs |

### Jira ADF to Canonical Markdown Conversion

Atlassian Document Format (ADF) stores rich text as deeply nested JSON node trees. The Jira importer traverses these AST nodes, translating them into standard GitHub Flavored Markdown:
- Nested bullet lists, ordered lists, and task checklists.
- Code blocks with language syntax tags.
- Blockquotes, callout panels, and horizontal rules.
- Table grids with cell alignments.
- Inline mentions, status tags, and hyperlinks.

Unrecognized node types fall back safely to formatted plain text, preventing pipeline crashes during bulk migrations.

---

## 3. Legacy Key Alias Routing and Permalinks

To preserve external hyperlinks in pull requests, commit messages, and external tickets, 👍kanban implements persistent key aliasing.

### Schema and Model Architecture

The `issue_key_aliases` table (managed via `database/models/issue_alias.py` and single-head migration `p6_03_multi_source_imports_and_aliases`) records historical keys:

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

### HTTP Redirection Flow

When a user or external API client requests an issue using an obsolete key:
1. The resolver queries `issues` by current key (`project.key + '-' + sequence_id`).
2. If not found, it queries `issue_key_aliases` by `legacy_key` within the caller's authorized workspace.
3. If an alias match exists, the REST API returns `HTTP 308 Permanent Redirect` with the `Location` header set to `/api/v1/issues/{canonical_key}`.
4. The web frontend navigates smoothly to the new canonical URL without breaking user state.

```mermaid
sequenceDiagram
    participant Client as Web Browser / API Client
    participant API as FastAPI Issue Router (/api/v1/issues/{key})
    participant DB as PostgreSQL (issues & issue_key_aliases)

    Client->>API: GET /api/v1/issues/JIRA-101
    API->>DB: SELECT * FROM issues WHERE key = 'JIRA-101'
    DB-->>API: 0 rows returned
    API->>DB: SELECT canonical_key FROM issue_key_aliases WHERE legacy_key = 'JIRA-101'
    DB-->>API: 1 row returned ('KAN-42')
    API-->>Client: HTTP 308 Permanent Redirect (Location: /api/v1/issues/KAN-42)
    Client->>API: GET /api/v1/issues/KAN-42
    API->>DB: SELECT * FROM issues WHERE key = 'KAN-42'
    DB-->>API: Issue payload
    API-->>Client: HTTP 200 OK
```

---

## 4. Cross-Project Merge Mode (`KANBA -> KAN`)

During organizational consolidations, teams frequently need to merge entire projects into a single target project. The cross-project merge mode executes this consolidation losslessly:

### Merge Execution Steps
1. **Entity Re-Keying:** Each issue from the source project is re-keyed to the destination project prefix (e.g. `KANBA-15` becomes `KAN-248`), with sequence numbers allocated sequentially to avoid collisions.
2. **Alias Registration:** The original key (`KANBA-15`) is recorded in `issue_key_aliases` pointing to the new issue ID.
3. **Object Link Rewiring:** All directional relations (`PARENT_OF`, `BLOCKS`, `RELATES_TO`) in `object_links` pointing to the old issue are updated in place.
4. **State Taxonomy Mapping:** Workflow states from the source project are mapped to equivalent states in the target project via an interactive alignment table.
5. **Activity Log Continuity:** Historical audit entries are preserved and appended with a merge marker documenting the consolidation event.

---

## 5. Canonical CSV Import, Export, and Password-Protected ZIP (AES-256) Packaging

Ticket `KAN-316` establishes enterprise CSV data interchange governance across system, workspace, and role tiers:

### 16 Canonical CSV Columns

Exports and imports follow a deterministic 16-column RFC 4180 layout:
1. `key`: Canonical issue key (e.g. `KAN-42`).
2. `project_key`: Target project identifier.
3. `summary`: Concise issue title.
4. `description_markdown`: Canonical Markdown body text.
5. `state`: Current workflow state name.
6. `priority`: Priority name (`urgent`, `high`, `medium`, `low`).
7. `assignees`: Semicolon-delimited list of assignee usernames.
8. `labels`: Semicolon-delimited list of project labels.
9. `cycle`: Sprint cycle name or identifier.
10. `modules`: Semicolon-delimited list of functional modules.
11. `parent_key`: Parent issue key for hierarchical tasks.
12. `start_date`: ISO-8601 calendar start date (`YYYY-MM-DD`).
13. `due_date`: ISO-8601 calendar deadline date (`YYYY-MM-DD`).
14. `created_at`: Creation timestamp with timezone.
15. `updated_at`: Modification timestamp with timezone.
16. `custom_fields_json`: Serialized JSON dictionary of custom field values.

### CWE-1236 Formula Injection Defense

Spreadsheet applications (such as Microsoft Excel and LibreOffice Calc) interpret leading characters (`=`, `+`, `-`, `@`, `\t`, `\r`) as executable formulas. To eliminate CSV formula injection (CWE-1236):
- **On Export:** Any cell beginning with a formula trigger character is neutralized by prepending a single quote (`'`).
- **On Import:** The importer strips the protective prefix (`desanitize_cell_from_import`) before storing prose in PostgreSQL.

### Password-Protected ZIP (AES-256) Packaging

For highly confidential environments, CSV archives can be exported inside password-protected ZIP (AES-256) containers:
- **Cryptographic Standard:** AES-256 in Counter Mode (CTR) with PBKDF2-HMAC-SHA256 key derivation (1000 iterations) and 10-byte HMAC-SHA256 authentication tags.
- **Strict Password Policy:** Passwords must meet a minimum length of 12 characters.
- **Volatile Memory Sanitization:** Cryptographic key buffers are actively zeroized (`zeroize(aes_key, hmac_key)`) in mandatory Python `finally` blocks to prevent memory residue attacks.
- **Zip-Bomb & Path Traversal Guards:** Enforces uncompressed size ratios and validates file paths against directory escape attempts.

---

## 6. Step-by-Step Operator Runbook: Dry Run and Cutover

### Step 1: Pre-Migration Validation and Dry Run

Before importing production data, execute a non-destructive dry run:

```bash
# Export source Plane database and MinIO media objects
python -m scripts.export_plane_db \
  --db-url "postgresql://plane:secret@plane-db:5432/plane" \
  --minio-endpoint "http://minio:9000" \
  --minio-bucket "plane-uploads" \
  --output-dir "/backups/plane-export"

# Validate export bundle integrity and print summary metrics
kanban-ctl import plane-bundle /backups/plane-export --dry-run
```

Review the dry-run output to verify total counts for workspaces, projects, states, issues, documents, and media attachments.

### Step 2: Executing Live Cutover

Once dry-run validation passes:

```bash
# Execute live import with key alias generation and media streaming
kanban-ctl import plane-bundle /backups/plane-export \
  --target-workspace "kanban" \
  --target-project "KAN" \
  --record-aliases \
  --confirm
```

### Step 3: Post-Migration Audit and Verification

1. Verify that all issues are indexed and searchable via the web interface.
2. Test legacy URL redirection by requesting an old key in your browser (e.g. `http://localhost:8000/issues/KANBA-1`). Confirm that the browser redirects automatically to the new canonical key (`KAN-1`).
3. Navigate to `/admin/link-auditor` and execute a scan to confirm zero orphaned object links.

---

## 7. Visual Reference and Studio Screenshots

![Plane Import Studio Configuration](images/49-admin-plane-import-studio.png)

![Plane Migration Dry-Run and Validation Results](images/71-plane-migration-dry-run.png)
