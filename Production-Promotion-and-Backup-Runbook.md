# [Guide] Production Promotion and Encrypted Backup Runbook

## Overview

Teams frequently evaluate software in a lightweight standalone environment before promoting it to a hardened production cluster. In conventional ticketing platforms, moving from a single test container to a production architecture requires painful manual database migrations, re-uploading media assets, and rebuilding configurations from scratch.

👍kanban provides a streamlined, reliable **Production Promotion and Encrypted Backup Architecture** (`docs/PROMOTION_AND_BACKUP.md`). With standardized tools and privilege-separated daemons, administrators can promote standalone deployments or execute disaster recovery with minimal downtime and cryptographic certainty.

---

## Standalone to Production Promotion Workflow

Moving from a single-container standalone instance (`docker run -d -p 8080:8080 thumbs-up-kanban:latest`) to the compartmentalized 5-network production stack (`docker compose`) takes five sequential steps:

```mermaid
flowchart TD
    S1["Step 1: Drain Active Traffic<br/>kanban-ctl promote --drain --timeout=30s<br/>Halt requests and flush WAL"]
    S2["Step 2: Export Production Compose Bundle<br/>GET /api/v1/admin/standalone/compose-export<br/>Generate 5-network compose and scrubbed .env"]
    S3["Step 3: Transfer PostgreSQL Data Volume<br/>Copy /var/lib/kanban/data to production volume<br/>Hardware-level data preservation"]
    S4["Step 4: Launch Production Stack<br/>docker compose -f deploy/prod/docker-compose.yml up -d<br/>Compartmentalized 5-network isolation"]
    S5["Step 5: Post-Promotion Verification<br/>kanban-ctl health --full && kanban-ctl audit-links<br/>Verify 100% integrity"]

    S1 --> S2
    S2 --> S3
    S3 --> S4
    S4 --> S5
```

![Standalone Status and Backups Studio - Desktop Light](images/slice4-standalone-1440x900-light.png)

### The 5 Isolated Production Networks

The generated production `docker-compose.yml` divides services across five strictly isolated Docker bridge networks:
1. **`edge_net`:** Connects the Caddy TLS ingress proxy to the external network and routes HTTPS traffic into the web/API service. No database or Redis containers attach to `edge_net`.
2. **`app_net`:** Connects the FastAPI backend service to the web client, internal caches, and the outbox event relay.
3. **`data_net`:** Restricted network connecting the backend service strictly to PostgreSQL 16 and Redis. Containers on `edge_net` or `sandbox_net` have zero network route to `data_net`.
4. **`sandbox_net`:** Air-gapped network for untrusted custom field scripts and Wasmtime runners, blocking all external egress.
5. **`egress_llm_net`:** Egress-only network allowing AI provider connections (OpenAI, Gemini, Ollama) and mTLS runner heartbeats on port 8444 while preventing inbound lateral movement.

---

## Encrypted Backup Formats: KBKP Streaming vs KBBAK1 Snapshots

👍kanban implements dual encrypted backup engines engineered for distinct operational scenarios:

```mermaid
flowchart LR
    subgraph DirectStream["Direct Download (KBKP Streaming)"]
        K1["POST /api/v1/admin/standalone/backup<br/>Streaming AES-256-GCM Envelope"] --> K2["Direct Client Browser Download<br/>kanban-backup.kbbak (KBKP header)"]
    end

    subgraph ServerSnapshot["Automated Snapshots (KBBAK1 Archive)"]
        B1["POST /api/v1/admin/standalone/backups/run-now<br/>Fixed-op daemon (.kb_ops.sock)"] --> B2["Stored in /var/lib/kanban/backups<br/>kanban-backup-TIMESTAMP.kbbak (KBBAK1)"]
    end
```

### 1. Streaming Direct Download (`KBKP` Format)
- **Endpoint:** `POST /api/v1/admin/standalone/backup`
- **Mechanism:** Streams an AES-256-GCM encrypted payload directly to the operator's web browser without buffering the full archive on server disk.
- **Envelope Header:** Prefixed with 4-byte magic bytes `KBKP`, followed by a 16-byte cryptographic salt, a 12-byte GCM initialization vector (IV), and the ciphertext stream terminated with a 16-byte authentication tag.
- **Passphrase Contract:** Derived via PBKDF2-HMAC-SHA256 with 600,000 iterations. Passphrases must be at least 16 characters in length. The passphrase exists ephemerally in memory and is actively scrubbed via `zeroize`.

### 2. Server-Side Automated Snapshots (`KBBAK1` Format)
- **Endpoint:** `POST /api/v1/admin/standalone/backups/run-now`
- **Daemon Privilege Separation:** Managed by a dedicated, root-privileged local daemon communicating strictly over UNIX domain socket `/var/lib/kanban/.kb_ops.sock`. The web application process running as non-root user `kanban_app` cannot directly invoke shell scripts or bypass database controls; it issues fixed-operation IPC commands to `.kb_ops.sock`.
- **Storage Location:** Saved in `/var/lib/kanban/backups` with ISO-8601 timestamps (e.g. `kanban-backup-20261125T144207Z.kbbak`).
- **Archive Structure:** Tar archive prefixed with magic header `KBBAK1`, bundling `manifest.json` (SHA-256 component hashes), `database.sql.gz` (complete PostgreSQL dump), `object_graph.jsonl` (universal spine and links), and `media/` (binary assets).

![Standalone Backups and Snapshot History](images/slice4-standalone-backups-snapshot-history.png)

---

## Visual Backup & Promotion Studio (`/admin/standalone`)

The Standalone Status and Backups Studio is mounted at `/admin/standalone` (and through the Administration navigation under Deployment & Backups). It provides three tabs:

1. **Storage & Capabilities Health:** Inspects runtime deployment mode, disk mount points, total database size, WAL generation rate, and container cgroup memory/CPU limits.
2. **Backups, Auto-Backup & Restore:** Triggers manual encrypted backups, schedules automated recurring snapshots, inspects historical server backups, and manages 2-stage restores.
3. **Docker Compose Export:** Generates the production 5-network `docker-compose.yml` and secret-scrubbed `.env.example` file.

![Standalone Status Studio - Desktop Dark](images/slice4-standalone-1440x900-dark.png)

### Studio Controls & Backend Setting Reference

1. **Passphrase Input (`passphrase`):**
   Client-supplied encryption passphrase (minimum 16 characters). Used for client-side key derivation on direct downloads and for unlocking backup archives during restore. Never stored in PostgreSQL or logged.

2. **Automated Backup Schedule (`enabled`, `interval_hours`):**
   Configures periodic automated snapshots. Options for `interval_hours` include `6`, `12`, `24`, and `48` hours. Snapshots are created by the `.kb_ops.sock` background daemon.

3. **Retention Policy (`retention_count`):**
   Controls the number of automated snapshot files retained on disk (options range from `3` to `30`, default `7`). The snapshot purger automatically deletes older archives while preserving the newest snapshots.

4. **Confirmation Overwrite (`confirm_overwrite`):**
   Mandatory safety string required for destructive database restores (`POST /api/v1/admin/standalone/restore`). Must be set to the exact string `"RESTORE"`. Submissions with missing or incorrect confirmation strings are rejected with HTTP 422 before any database teardown begins.

![Visual Backup and Disaster Recovery Studio Modal](images/57-standalone-backup-restore-modal.png)

5. **Tamper Verification Gate:**
   Prior to applying any restore, the backend executes `POST /api/v1/admin/standalone/backup/verify`. If even a single bit of ciphertext has been modified or corrupted, the GCM authentication tag verification fails and the operation halts with HTTP 422.

![Standalone Status Studio - Tablet Landscape](images/slice4-standalone-1024x768-tablet-landscape.png)
![Standalone Status Studio - Tablet Portrait](images/slice4-standalone-768x1024-tablet-portrait.png)

---

## Step-by-Step Operator Runbooks

### Runbook 1: Creating an Encrypted Backup Snapshot

1. Navigate to `/admin/standalone` and open the **Backups** tab.
2. Under **Manual Encrypted Backup**, enter an encryption passphrase meeting the 16-character minimum requirement.
3. Click **Download Backup (.kbbak)**. The server streams the encrypted `KBKP` archive directly to your browser.
4. Alternatively, click **Create Server Snapshot Now** to invoke the background daemon. The new snapshot appears in the Server Snapshots table with its exact byte size and timestamp.

### Runbook 2: Restoring from an Encrypted Backup Archive

Restoring a database snapshot completely replaces existing database state with the archive contents. Follow this two-stage procedure:

1. In `/admin/standalone`, scroll to **Restore Database Snapshot**.
2. Select an existing server snapshot from the dropdown, or upload a local `.kbbak` archive file.
3. Enter the exact passphrase used when creating the backup.
4. Click **Verify Archive Integrity**. The backend validates the GCM authentication tag and verifies internal component checksums without touching the database.
5. In the confirmation input box, type the uppercase confirmation phrase `RESTORE`.
6. Click **Execute Destructive Restore**. The backend enters single-user maintenance mode, terminates existing sessions, restores all tables and sequences, re-establishes RLS policies, and reconnects the application.

```mermaid
sequenceDiagram
    participant Admin as Administrator UI
    participant API as FastAPI Backend (/api/v1/admin/standalone/*)
    participant Ops as Ops Daemon (/var/lib/kanban/.kb_ops.sock)
    participant DB as PostgreSQL 16 (kanban)

    Admin->>API: POST /restore (archive, passphrase, confirm_overwrite="RESTORE")
    API->>API: Validate confirm_overwrite == "RESTORE" (422 if mismatched)
    API->>API: Derive AES-256 key via PBKDF2 (600,000 rounds)
    API->>API: Verify AES-256-GCM auth tag (422 if tampered/wrong passphrase)
    API->>Ops: IPC RESTORE_SNAPSHOT(temp_archive_path)
    Ops->>DB: Terminate connections & drop/re-create tables
    Ops->>DB: Ingest database.sql.gz & restore sequences
    Ops->>DB: Execute audit-rls (assert FORCE RLS on all tables)
    Ops-->>API: Restore completed (100 tables restored)
    API-->>Admin: HTTP 200 OK (Restore Successful)
```

### Runbook 3: Promoting Standalone to Production Multi-Container Compose

1. In `/admin/standalone`, switch to the **Docker Compose Export** tab.
2. Click **Download Production Compose Bundle**. The browser downloads a `.zip` or `.tar.gz` archive containing `docker-compose.yml`, `Caddyfile`, and `.env.example`.
3. Extract the bundle on your production host:
   ```bash
   mkdir -p /opt/kanban-prod && cd /opt/kanban-prod
   unzip ~/Downloads/kanban-compose-export.zip
   ```
4. Copy your standalone PostgreSQL data volume:
   ```bash
   docker run --rm -v kanban_data:/from:ro -v kanban_prod_pgdata:/to alpine cp -a /from/. /to/
   ```
5. Review `.env.example`, populate production domain names and TLS certificates, and rename to `.env`.
6. Start the production stack:
   ```bash
   docker compose up -d
   ```
7. Verify container status and network compartmentalization:
   ```bash
   docker compose ps
   docker compose exec app kanban-ctl health --full
   ```

![Standalone Status Studio - Mobile Portrait](images/slice4-standalone-390x844-mobile-portrait.png)
