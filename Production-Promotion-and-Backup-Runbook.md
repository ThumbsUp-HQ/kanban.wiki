# [Guide] Production Promotion and Encrypted Backup Runbook

## Overview

Teams frequently evaluate software in a lightweight standalone environment before promoting it to a hardened production cluster. In conventional ticketing platforms, moving from a single test container to a production architecture requires painful manual database migrations, re-uploading media assets, and rebuilding configurations from scratch.

👍kanban provides a streamlined, reliable **Production Promotion and Encrypted Backup Architecture** (`docs/PROMOTION_AND_BACKUP.md`). With standardized tools and privilege-separated daemons, administrators can promote standalone deployments or execute disaster recovery with minimal downtime and cryptographic certainty.

---

## Standalone to Production Promotion Workflow

Moving from a single-container standalone instance (`docker run -d -p 8080:8080 thumbs-up-kanban:latest`) to the compartmentalized 5-network production stack (`docker compose`) takes five sequential steps:

```mermaid
flowchart TD
    S1["Step 1: Drain Active Traffic - Graceful container stop / maintenance mode - Halt requests and flush WAL"]
    S2["Step 2: Export Production Compose Bundle - GET /api/v1/admin/standalone/compose-export - Generate 5-network compose and scrubbed .env"]
    S3["Step 3: Transfer PostgreSQL Data Volume - Copy /var/lib/kanban/data to production volume - Hardware-level data preservation"]
    S4["Step 4: Launch Production Stack - docker compose -f deploy/prod/docker-compose.yml up -d - Compartmentalized 5-network isolation"]
    S5["Step 5: Post-Promotion Verification - Check container health and migrations - Verify 100% integrity"]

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
        K1["POST /api/v1/admin/standalone/backup - Streaming AES-256-GCM Envelope"] --> K2["Direct Client Browser Download - kanban-backup.kbbak (KBKP 34-byte header)"]
    end

    subgraph ServerSnapshot["Automated Snapshots (KBBAK1 Archive)"]
        B1["POST /api/v1/admin/standalone/backups/run-now - Fixed-op daemon (.kb_ops.sock)"] --> B2["Stored in /var/lib/kanban/data/backups - kanban-backup-TIMESTAMP.kbbak (KBBAK1)"]
    end
```

### 1. Streaming Direct Download (`KBKP` Format)
- **Endpoint:** `POST /api/v1/admin/standalone/backup`
- **Mechanism:** Streams an AES-256-GCM encrypted payload directly to the operator's web browser without buffering the full archive on server disk.
- **Envelope Header:** 34-byte binary header: `KBKP` (4 bytes magic) + `version` (`1`, 1 byte) + `kdf_mode` (`1`=PBKDF2-HMAC-SHA256 600,000 iterations, `2`=HKDF-SHA256, 1 byte) + `salt` (16 bytes) + `nonce` (12 bytes), followed by the AES-256-GCM ciphertext stream of raw `pg_dump --format=custom` bytes terminated with a 16-byte authentication tag.
- **Passphrase Contract:** Derived via PBKDF2-HMAC-SHA256 with 600,000 iterations. Passphrases must be at least 16 characters in length.

### 2. Server-Side Automated Snapshots (`KBBAK1` Format)
- **Endpoint:** `POST /api/v1/admin/standalone/backups/run-now`
- **Daemon Privilege Separation:** Managed by a dedicated, root-privileged local daemon communicating strictly over UNIX domain socket `/run/postgresql/.kb_ops.sock` (mode `0660`, group `65532`). The web application process running as non-root user `kanban_app` cannot directly invoke shell scripts or bypass database controls; it issues fixed-operation JSON-line IPC commands (`"pg_dump_raw"`, `"restore_backup"`, `"scheduled_backup"`).
- **Storage Location:** Saved in `/var/lib/kanban/data/backups` (`STOR-04`, `backups_data`) with ISO-8601 timestamps (e.g. `kanban-backup-20261125T144207Z.kbbak`).
- **Archive Structure:** Tar archive prefixed with 37-byte header `KBBAK1\x00\x01` using Argon2id (`KDF_MODE_ARGON2ID` with 64 MiB memory, time=3, parallelism=4) or `KDF_MODE_RAW`, encrypting 4 MiB AES-256-GCM chunks of a tar bundle containing `manifest.json`, `database.pgdump`, `attachments/`, and `secrets_carryover.json` (`MASTER_KEK` and `KB_AUTH_PEPPER` are carried over on DB restore and never regenerated, preserving existing encrypted auth cards and password hashes).

![Standalone Backups and Snapshot History](images/slice4-standalone-backups-snapshot-history.png)

---

## Visual Backup & Promotion Studio (`/admin/standalone`)

The Standalone Status and Backups Studio is mounted at `/admin/standalone` (and through the Administration navigation under Deployment & Backups). It provides three tabs:

1. **Storage & Capabilities Health:** Inspects runtime deployment mode, disk mount points, total database size, WAL generation rate, and container cgroup memory/CPU limits.
2. **Backup, Auto-Backup & Restore:** Triggers manual encrypted backups, schedules automated recurring snapshots, inspects historical server backups, and manages 2-stage restores.
3. **Docker Compose Export:** Generates the production 5-network `docker-compose.yml` and secret-scrubbed `.env.example` file.

![Standalone Status Studio - Desktop Dark](images/slice4-standalone-1440x900-dark.png)

### Studio Controls & Backend Setting Reference

1. **Passphrase Input (`passphrase`):**
   Client-supplied encryption passphrase (minimum 16 characters). Used for client-side key derivation on direct downloads and for unlocking backup archives during restore. Never stored in PostgreSQL or logged.

2. **Automated Backup Schedule (`enabled`, `interval_hours`):**
   Configures periodic automated snapshots. Values for `interval_hours` range from `1` to `168` hours (default `24`). Snapshots are created by the root-privileged `/run/postgresql/.kb_ops.sock` background daemon.

3. **Retention Policy (`retention_count`):**
   Controls the number of automated snapshot files retained on disk (range `1` to `90`, default `7`). The snapshot purger automatically deletes older archives while preserving the newest snapshots.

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

1. Navigate to `/admin/standalone` and open the **Backup, Auto-Backup & Restore** tab.
2. Under **Manual Encrypted Backup (.kbbak)**, enter an encryption passphrase meeting the 16-character minimum requirement.
3. Click **Download Encrypted Backup (.kbbak)**. The server streams the encrypted `KBKP` archive directly to your browser via `POST /api/v1/admin/standalone/backup`.
4. Alternatively, click **Run Backup Now** to invoke the background daemon. The new snapshot appears in the Server Snapshots table with its exact byte size and timestamp.

### Runbook 2: Restoring from an Encrypted Backup Archive

Restoring a database snapshot completely replaces existing database state with the archive contents. Follow this two-stage procedure:

1. In `/admin/standalone`, scroll to **Restore Database (2-Stage Verification)**.
2. Select an existing server snapshot from the dropdown, or upload a local `.kbbak` archive file.
3. Enter the exact passphrase used when creating the backup.
4. Click **Step 1: Verify Backup Archive**. The backend validates the GCM authentication tag via `POST /api/v1/admin/standalone/backup/verify` and verifies internal component checksums without touching the database.
5. In the confirmation input box, type the uppercase confirmation phrase `RESTORE`.
6. Click **Step 2: Restore Database**. The backend executes `POST /api/v1/admin/standalone/restore`, enters single-user maintenance mode, terminates existing sessions, restores all tables and sequences, re-establishes RLS policies, and reconnects the application.

```mermaid
sequenceDiagram
    participant Admin as Administrator UI
    participant API as FastAPI Backend (/api/v1/admin/standalone/*)
    participant Ops as Ops Daemon (/run/postgresql/.kb_ops.sock)
    participant DB as PostgreSQL 16 (kanban)

    Admin->>API: POST /restore (archive, passphrase, confirm_overwrite="RESTORE")
    API->>API: Validate confirm_overwrite == "RESTORE" (422 if mismatched)
    API->>API: Derive key via Argon2id or raw secret
    API->>API: Verify AES-256-GCM auth tag (422 if tampered/wrong passphrase)
    API->>Ops: IPC {"op": "restore_backup", "archive_path": path}
    Ops->>DB: Terminate connections & drop/re-create tables
    Ops->>DB: Ingest database.pgdump & restore sequences
    Ops->>DB: Execute audit-rls (assert FORCE RLS on all tables)
    Ops-->>API: Restore completed (100 tables restored)
    API-->>Admin: HTTP 200 OK (Restore Successful)
```

### Runbook 3: Promoting Standalone to Production Multi-Container Compose

1. In `/admin/standalone`, switch to the **Docker Compose Export** tab.
2. In the UI, click **Download docker-compose.yml** and click **Copy .env.example** (or use the CLI command `kanban-ctl promote export-compose --out-dir /opt/kanban-prod --domain kanban.example.com` to generate `docker-compose.yml`, `Caddyfile`, and `.env.production`).
3. Set up the target directory on your production host:
   ```bash
   mkdir -p /opt/kanban-prod && cd /opt/kanban-prod
   # Place docker-compose.yml, Caddyfile, and .env here
   ```
4. Copy your standalone persistent data volumes (`kanban_data` / `STOR-01..08` under `KB_DATA_DIR=/var/lib/kanban/data/*`, including `attachments_data`, `git_mirrors_data`, `backups_data`, `imports_data`, and `secrets/keyring.json` with `MASTER_KEK` and `KB_AUTH_PEPPER` - zero `/tmp` production defaults):
   ```bash
   docker run --rm -v kanban_data:/from:ro -v kanban_prod_pgdata:/to alpine cp -a /from/. /to/
   ```
5. Review `.env.example`, populate production domain names and TLS certificates, and rename to `.env`.
6. Start the production stack:
   ```bash
   docker compose up -d
   ```
7. Verify container status, migration state, and system health:
   ```bash
   docker compose ps
   curl -sf http://localhost:8080/api/v1/system/status
   docker compose exec app kanban-ctl db check-migrations
   ```

### Runbook 4: Dual-SAN / Multi-Domain HTTPS Hosting (Nginx Proxy Manager)

Use this runbook when serving a single `👍kanban` instance simultaneously under multiple authorized HTTPS domains (for example, primary `https://k.hackedyour.info` plus secondary `https://kanban.adamoutler.com`) using a single multi-SAN Let's Encrypt certificate in Nginx Proxy Manager (NPM).

#### 1. DNS Prerequisites

Point every SAN domain (including any punycode IDN alias such as `xn--kanban-2e54e.hackedyour.info`) to the public IP of your Nginx Proxy Manager instance so Let's Encrypt HTTP-01 challenges succeed:

```bash
dig +short k.hackedyour.info
dig +short kanban.adamoutler.com
```

#### 2. Configure the Multi-SAN Proxy Host in Nginx Proxy Manager

1. Open **Hosts -> Proxy Hosts** and edit the existing proxy host (or create a new one).
2. On the **Details** tab:
   - Add every authorized hostname under **Domain Names** (press Enter after each hostname so it becomes a tag, e.g., `k.hackedyour.info`, `xn--kanban-2e54e.hackedyour.info`, `kanban.adamoutler.com`).
   - Set **Scheme** to `http`, **Forward Hostname / IP** to the `👍kanban` container host (e.g., `192.168.1.101`), and **Forward Port** to `8921` (or `8080`).
   - Enable **Block Common Exploits** and **Websockets Support**. Leave **Cache Assets** disabled.
3. On the **SSL** tab:
   - Select **Request a new SSL Certificate** (Let's Encrypt HTTP-01) so NPM issues one unified multi-SAN certificate listing every hostname in Subject Alternative Names (SAN).
   - Enable **Force SSL** and **HTTP/2 Support**, accept the Let's Encrypt Terms of Service, and click **Save**.
4. Confirm the Proxy Host status is **Online** and inspect the live certificate SAN list:
   ```bash
   echo | openssl s_client -servername kanban.adamoutler.com -connect kanban.adamoutler.com:443 2>/dev/null \
     | openssl x509 -noout -text | grep -A1 "Subject Alternative Name"
   ```

#### 3. Authorize the Secondary Origin in `👍kanban`

Because `👍kanban` enforces strict single-origin security invariants by default, you MUST explicitly register secondary domains via `KB_EXTRA_PUBLIC_ORIGINS` (comma-separated HTTPS origins) alongside `KB_PUBLIC_ORIGIN` and `KB_TRUSTED_PROXIES`:

```yaml
services:
  thumbs-up-kanban:
    image: adamoutler/thumbs-up-kanban:latest
    environment:
      KB_BLOCK_CLEARTEXT_HTTP: "false"
      KB_PUBLIC_ORIGIN: "https://k.hackedyour.info"
      KB_EXTRA_PUBLIC_ORIGINS: "https://kanban.adamoutler.com"
      KB_WEBAUTHN_RP_ID: "k.hackedyour.info"
      KB_TRUSTED_PROXIES: "192.168.1.0/24,172.16.0.0/12,127.0.0.1/32,::1/128"
```

Setting `KB_EXTRA_PUBLIC_ORIGINS` safely updates the following security boundaries without relaxing origin enforcement:
- **CSP `connect-src`:** Emits explicit `wss://` entries for both primary and extra origins (`connect-src 'self' wss://k.hackedyour.info wss://kanban.adamoutler.com;`).
- **WebSocket `Origin` Validation (`/ws`, `/api/v1/ws`):** Accepts exact `(scheme, host, port)` matches for every configured origin and rejects all others (`WS_CLOSE_ORIGIN_MISMATCH`).
- **OIDC Login Callbacks & OAuth/MCP Metadata:** Resolves the request's rightmost `X-Forwarded-Proto` + `X-Forwarded-Host` (only from `KB_TRUSTED_PROXIES`) against the exact configured origin allowlist, failing closed to `KB_PUBLIC_ORIGIN` on any untrusted or spoofed host. MCP discovery metadata sets `Cache-Control: no-store` when multiple origins are active.
- **CSRF Same-Origin Verification:** Accepts `Origin` and `Referer` headers matching any configured origin.

#### 4. Important Multi-Domain Security Invariants

- **Host-Locked `__Host-` Cookies:** `__Host-kb_session`, `__Host-kb_csrf`, and `__Host-kb_oidc` omit `Domain=` by design, so login sessions are isolated per domain (logging in on `k.hackedyour.info` does not share a cookie with `kanban.adamoutler.com`).
- **WebAuthn Passkeys (`URI-04` Contract):** Keep `KB_WEBAUTHN_RP_ID` pinned to your primary domain (`k.hackedyour.info`). Changing `rp_id` invalidates existing passkeys, and W3C WebAuthn forbids sharing a single `rp_id` across unrelated registrable domains. Use the primary domain for passkey enrollment/login, or use OIDC / Local+TOTP on secondary domains.
- **External OIDC Providers:** Register the callback URL for every authorized domain (`https://<domain>/api/v1/auth/oidc/<slug>/callback`) in your upstream Identity Provider (Google, Authentik, Keycloak, Entra ID). Note that classic GitHub OAuth Apps allow only one callback URL (use a GitHub App for multiple callback URLs).

#### 5. Redeploy and Verify Both Domains

Redeploy the container (e.g., via `jenkins.adamoutler.com` -> `Updates/thumbs-up-kanban/main`) and verify HTTP 200, TLS SANs, and the dual-origin CSP header on both domains:

```bash
curl -sI https://k.hackedyour.info/api/v1/health
curl -sI https://kanban.adamoutler.com/api/v1/health
curl -sI https://kanban.adamoutler.com/ | grep -i content-security-policy
```

![Standalone Status Studio - Mobile Portrait](images/slice4-standalone-390x844-mobile-portrait.png)
