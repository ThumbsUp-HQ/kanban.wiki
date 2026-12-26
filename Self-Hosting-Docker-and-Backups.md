# Self-Hosting with Docker, HTTPS Reverse Proxy, and Encrypted Backups

Launch 👍kanban with embedded PostgreSQL 16 in a single `docker run` command, put Caddy or Nginx HTTPS in front in minutes, and schedule AES-256 encrypted backups that bundle your database, uploaded attachments, and root encryption keys together. Whenever your team outgrows a single container, export a hardened 5-network `docker-compose.yml` directly from the web UI without losing data or reconfiguring accounts.

---

## 1-Command Docker Launch and Persistent Storage

For evaluation, homelabs, or small teams, 👍kanban ships as a single self-contained image (`adamoutler/thumbs-up-kanban:latest`) with PostgreSQL 16 embedded inside the container. Every file that matters lives under `/var/lib/kanban/data`.

![Standalone Storage and Capabilities Status Panel](images/04-standalone-status-panel.png)

### Run with `docker run`

```bash
docker run -d \
  --name thumbs-up-kanban \
  --restart unless-stopped \
  --stop-timeout 15 \
  -p 127.0.0.1:8080:8080 \
  -e KB_PUBLIC_ORIGIN=http://localhost:8080 \
  -v kanban_data:/var/lib/kanban/data \
  --tmpfs /run/kanban:rw,noexec,nosuid,nodev,size=16m \
  --health-cmd="/opt/kanban/.venv/bin/python -c \"import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/api/v1/healthz', timeout=3)\"" \
  --health-interval=30s \
  --health-timeout=5s \
  --health-retries=3 \
  --health-start-period=45s \
  adamoutler/thumbs-up-kanban:latest
```

Or launch with the official standalone Compose file (`deploy/standalone/compose.yaml`):

```bash
docker compose -f deploy/standalone/compose.yaml up -d --wait
```

> [!IMPORTANT]
> If you cloned the repository root, always pass `-f deploy/standalone/compose.yaml` for single-container startup. The root `docker-compose.yml` runs the 9-service, 5-network production stack and expects pre-generated files in `deploy/secrets/`.

### What Lives in `/var/lib/kanban/data`

Binding `-v kanban_data:/var/lib/kanban/data` (`KB_DATA_DIR`) persists all stateful data across container upgrades:

| Subdirectory | Contract ID | What It Stores |
| :--- | :--- | :--- |
| `/var/lib/kanban/data/attachments` | `STOR-02` | Uploaded ticket files, custom project icons, and user avatars (`KANBAN_ATTACHMENT_DIR`) |
| `/var/lib/kanban/data/git-mirrors` | `STOR-03` | Read-only bare Git mirrors inspected by AI QA gates (`KANBAN_REPO_MIRROR_DIR`) |
| `/var/lib/kanban/data/backups` | `STOR-04` | Scheduled and manual encrypted `.kbbak` snapshots (`KB_BACKUP_DIR`) |
| `/var/lib/kanban/data/imports` | `STOR-05` | Staged Jira, Linear, GitHub, and Plane import archives (`KANBAN_IMPORTS_DIR`) |
| `/var/lib/kanban/data/secrets/keyring.json` | `STOR-06` | Root encryption keys (`MASTER_KEK`, `KB_AUTH_PEPPER`, `SESSION_HMAC_KEY`) |

![Standalone Status and Backups Studio in Desktop Light Mode](images/slice4-standalone-1440x900-light.png)

---

## HTTPS Reverse Proxy Setup (Caddy, Nginx, and Custom Domains)

To expose 👍kanban on a real domain with automatic TLS, place a reverse proxy in front of port `8080`, set `KB_PUBLIC_ORIGIN` to your exact HTTPS URL, and set `KB_TRUSTED_PROXIES` to the CIDR of your reverse proxy so `X-Forwarded-Proto` and `X-Forwarded-Host` are trusted safely.

### Core Reverse Proxy Environment Variables

| Variable | Example Value | Purpose |
| :--- | :--- | :--- |
| `KB_PUBLIC_ORIGIN` | `https://kanban.example.com` | Canonical HTTPS URL used for OIDC callbacks, CSP headers, WebSocket origins, and WebAuthn passkeys |
| `KB_TRUSTED_PROXIES` | `172.28.0.10/32,127.0.0.1/32` | Comma-separated proxy CIDRs allowed to forward `X-Forwarded-*` headers (empty `""` by default) |
| `KB_EXTRA_PUBLIC_ORIGINS` | `https://board.example.com` | Optional comma-separated list of additional authorized HTTPS origins |
| `KB_WEBAUTHN_RP_ID` | *(Leave unset in single-domain setups)* | Auto-derives from `KB_PUBLIC_ORIGIN`. Set only when intentionally pinning a parent domain |

> [!TIP]
> Leave `KB_WEBAUTHN_RP_ID` unset unless you explicitly need a parent domain suffix. Auto-deriving `rp_id` from `KB_PUBLIC_ORIGIN` prevents startup validation errors and passkey domain mismatches.

### Option A: Caddy Reverse Proxy (Automatic HTTPS)

The repository ships a hardened production `Caddyfile` (`deploy/caddy/Caddyfile`) supporting HTTP/1.1, HTTP/2, HTTP/3, WebSockets (`/ws`), Server-Sent Events (`/sse`), MCP (`/mcp/*`), and optional port `:8444` mutual TLS for remote build runners. For a simple single-container proxy, use:

```caddyfile
kanban.example.com {
    reverse_proxy 127.0.0.1:8080 {
        flush_interval -1
    }
}
```

Caddy passes `Upgrade` and `Connection` headers automatically for `/ws` and streams `/sse` cleanly when `flush_interval -1` is set.

### Option B: Nginx / Nginx Proxy Manager

In plain Nginx, enable HTTP/1.1 WebSocket upgrades for `/ws`, `/sse`, and `/api/v1/agent-runners/ws` and disable response buffering for streaming endpoints:

```nginx
server {
    listen 443 ssl http2;
    server_name kanban.example.com;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
    }

    location ~ ^/(ws|sse|api/v1/agent-runners/ws) {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_buffering off;
        proxy_read_timeout 3600s;
    }
}
```

### Dual-SAN / Multi-Domain HTTPS Hosting (Nginx Proxy Manager)

Use this procedure when serving one 👍kanban instance simultaneously under multiple HTTPS domains (for example, `https://kanban.example.com` and `https://board.example.com`) behind a multi-SAN Let's Encrypt certificate.

#### 1. DNS Prerequisites

Point every SAN domain (including any punycode IDN alias such as `xn--kanban-2e54e.example.com`) to your reverse proxy IP so Let's Encrypt HTTP-01 challenges succeed:

```bash
dig +short kanban.example.com
dig +short board.example.com
```

#### 2. Configure the Multi-SAN Proxy Host in Nginx Proxy Manager

1. Open **Hosts -> Proxy Hosts** and edit your proxy host.
2. On the **Details** tab:
   - Add every authorized hostname under **Domain Names** (for example, `kanban.example.com`, `xn--kanban-2e54e.example.com`, `board.example.com`).
   - Set **Scheme** to `http`, **Forward Hostname / IP** to your container host (e.g., `127.0.0.1` or `<CONTAINER_HOST_IP>`), and **Forward Port** to `8080` (or your mapped host port).
   - Enable **Block Common Exploits** and **Websockets Support**. Leave **Cache Assets** disabled.
3. On the **SSL** tab:
   - Select **Request a new SSL Certificate** (Let's Encrypt HTTP-01) to issue one multi-SAN certificate.
   - Enable **Force SSL** and **HTTP/2 Support**, accept the Terms of Service, and click **Save**.
4. Inspect the live certificate SAN list:
   ```bash
   echo | openssl s_client -servername board.example.com -connect board.example.com:443 2>/dev/null \
     | openssl x509 -noout -text | grep -A1 "Subject Alternative Name"
   ```

#### 3. Authorize the Secondary Origin in 👍kanban

Register secondary HTTPS domains in `KB_EXTRA_PUBLIC_ORIGINS` alongside `KB_PUBLIC_ORIGIN` and `KB_TRUSTED_PROXIES`:

```yaml
services:
  thumbs-up-kanban:
    image: adamoutler/thumbs-up-kanban:latest
    environment:
      KB_BLOCK_CLEARTEXT_HTTP: "false"
      KB_PUBLIC_ORIGIN: "https://kanban.example.com"
      KB_EXTRA_PUBLIC_ORIGINS: "https://board.example.com"
      KB_WEBAUTHN_RP_ID: "kanban.example.com"
      KB_TRUSTED_PROXIES: "172.16.0.0/12,127.0.0.1/32,::1/128"
```

Setting `KB_EXTRA_PUBLIC_ORIGINS` updates security boundaries safely without loosening origin checks:
- **CSP `connect-src`:** Emits explicit `wss://` entries for both primary and extra origins.
- **WebSocket `Origin` Validation (`/ws`, `/api/v1/ws`):** Accepts exact `(scheme, host, port)` matches for configured origins and rejects others with `WS_CLOSE_ORIGIN_MISMATCH`.
- **OIDC Callbacks & OAuth/MCP Metadata:** Resolves rightmost `X-Forwarded-Proto` + `X-Forwarded-Host` (strictly from `KB_TRUSTED_PROXIES`) against the configured origin allowlist, failing closed to `KB_PUBLIC_ORIGIN` on spoofed headers.
- **CSRF Same-Origin Verification:** Accepts `Origin` and `Referer` headers matching any configured origin.

#### 4. Important Multi-Domain Security Invariants

- **Host-Locked `__Host-` Cookies:** `__Host-kb_session`, `__Host-kb_csrf`, and `__Host-kb_oidc` omit `Domain=` by design, isolating login cookies per domain.
- **WebAuthn Passkeys (`URI-04` Contract):** Keep `KB_WEBAUTHN_RP_ID` pinned to your primary domain (`kanban.example.com`). Changing `rp_id` invalidates enrolled passkeys, and W3C WebAuthn forbids sharing a single `rp_id` across unrelated registrable domains.
- **External OIDC Providers:** Register the callback URL for every authorized domain (`https://<domain>/api/v1/auth/oidc/<slug>/callback`) in your Identity Provider.

#### 5. Verify Both Domains

```bash
curl -sf https://kanban.example.com/api/v1/healthz
curl -sf https://board.example.com/api/v1/healthz
curl -sI https://board.example.com/ | grep -i content-security-policy
```

---

## Visual Backup & Promotion Studio (`/admin/standalone`)

Open **Administration -> System & Backups** (or `/admin/standalone`) to inspect storage mounts, trigger encrypted backups, schedule automatic snapshots, verify and restore archives, or download a multi-container Compose bundle.

The screen is organized into three tabs:
1. **Storage & Capabilities Health:** Shows runtime mode, mounted volume health, database size, and sandbox readiness.
2. **Backup, Auto-Backup & Restore:** Creates manual `.kbbak` downloads, runs scheduled server snapshots, and manages 2-stage verified restores.
3. **Docker Compose Export:** Generates a hardened 5-network `docker-compose.yml` and `.env.example` template.

![Standalone Status Studio in Desktop Dark Mode](images/slice4-standalone-1440x900-dark.png)

### Studio Controls & Backend Setting Reference

| Control / Setting | Allowed Values | Default | Behavior |
| :--- | :--- | :--- | :--- |
| `passphrase` | Minimum 16 characters | User-supplied | Encrypts `.kbbak` backups and unlocks restores; never stored in Postgres or logs |
| `enabled`, `interval_hours` | `1` to `168` hours | `24` hours | Sets the recurring schedule for automated server snapshots |
| `retention_count` | `1` to `90` snapshots | `7` snapshots | Automatically deletes oldest snapshots while keeping the newest N files |
| `confirm_overwrite` | Exact uppercase `"RESTORE"` | None | Blocks destructive restores with HTTP 422 unless `"RESTORE"` is typed verbatim |

---

## Scheduled and On-Demand Encrypted Backups

👍kanban backups bundle everything needed to rebuild an identical working server: PostgreSQL tables and sequences, uploaded files in `attachments/`, and your instance's `MASTER_KEK` and `KB_AUTH_PEPPER` root keys. Carrying over those root keys ensures existing OIDC/LDAP client secrets and Local Admin Argon2id password hashes keep working immediately after a restore.

![Standalone Backups and Snapshot History](images/slice4-standalone-backups-snapshot-history.png)

### Runbook 1: Creating an Encrypted Backup Snapshot

1. Open `/admin/standalone` and select **Backup, Auto-Backup & Restore**.
2. Under **Manual Encrypted Backup (.kbbak)**, enter a passphrase of at least 16 characters.
3. Click **Download Encrypted Backup (.kbbak)** to stream an encrypted backup directly to your browser (`POST /api/v1/admin/standalone/backup`).
4. To save snapshots on server disk (`/var/lib/kanban/data/backups`), enable **Automated Scheduled Backups**, choose an interval (`1` to `168` hours) and retention count (`1` to `90`), click **Save Schedule**, or click **Run Backup Now**.

---

### Runbook 2: Restoring from an Encrypted Backup Archive

Restoring a snapshot replaces all current database state with the contents of the backup archive. A mandatory two-stage verification gate checks the AES-256-GCM cryptographic tag before touching any tables.

![Backup, Auto-Backup, and 2-Stage Restore Screen](images/57-standalone-backup-restore-modal.png)

1. In `/admin/standalone`, scroll to **Restore Database (2-Stage Verification)**.
2. Choose an existing snapshot from the server list or upload a local `.kbbak` file.
3. Enter the exact passphrase used when creating the backup.
4. Click **Step 1: Verify Backup Archive**. The backend runs `POST /api/v1/admin/standalone/backup/verify` to validate the AES-256-GCM authentication tag and internal checksums without altering the live database. If even one byte was corrupted or the passphrase is wrong, verification fails closed with HTTP 422.
5. Type the exact uppercase confirmation phrase `RESTORE`.
6. Click **Step 2: Restore Database** (`POST /api/v1/admin/standalone/restore`). The backend drains connections, restores tables and sequences, carries over `MASTER_KEK` and `KB_AUTH_PEPPER`, re-verifies Row-Level Security (`FORCE RLS`), and brings the app back online.

```mermaid
sequenceDiagram
    participant Admin as Administrator UI
    participant API as FastAPI Backend (/api/v1/admin/standalone)
    participant Ops as Ops Daemon (.kb_ops.sock)
    participant DB as PostgreSQL 16 (kanban)

    Admin->>API: POST /restore (archive, passphrase, confirm_overwrite="RESTORE")
    API->>API: Validate confirm_overwrite == "RESTORE" (422 if mismatched)
    API->>API: Derive key and verify AES-256-GCM auth tag (422 if tampered)
    API->>Ops: IPC restore_backup command
    Ops->>DB: Terminate connections and recreate database objects
    Ops->>DB: Restore database.pgdump, attachments, and root keys
    Ops->>DB: Execute audit-rls (verify FORCE RLS on all tables)
    Ops-->>API: Restore completed
    API-->>Admin: HTTP 200 OK (Restore Successful)
```

---

## Standalone to Production Promotion Workflow

When your team needs multi-container scaling, Linux namespace (`nsjail`) script sandboxes, or dedicated Caddy TLS ingress, promote your standalone container to the 5-network Docker Compose stack in five steps:

```mermaid
flowchart TD
    S1["Step 1: Drain Traffic - Stop standalone writes and flush PostgreSQL WAL"]
    S2["Step 2: Export Bundle - Download docker-compose.yml and .env.example from /admin/standalone"]
    S3["Step 3: Copy Persistent Data - Migrate /var/lib/kanban/data volumes to production host"]
    S4["Step 4: Start 5-Network Stack - Run docker compose up -d with Caddy and isolated networks"]
    S5["Step 5: Verify Health - Confirm /api/v1/healthz and kanban-ctl db check-migrations pass"]

    S1 --> S2
    S2 --> S3
    S3 --> S4
    S4 --> S5
```

![Docker Compose Export and Promotion Modal](images/27-standalone-compose-export.png)

### The 5 Isolated Production Networks

The exported `docker-compose.yml` separates services across five Docker networks so compromised components cannot reach your database or the public internet:

1. **`edge_net`:** Connects the Caddy TLS reverse proxy to external clients. Neither PostgreSQL nor Valkey attaches to `edge_net`.
2. **`app_net`:** Internal network connecting Caddy, `kanban-api`, `mcp-server`, and `agent-runtime`.
3. **`data_net`:** Internal database network connecting `kanban-api`, `kanban-migrate`, and `outbox-relay` strictly to PostgreSQL 16 and Valkey. Edge and sandbox containers have zero route to `data_net`.
4. **`sandbox_net`:** Internal network isolating `script-sandbox` with zero database or internet access.
5. **`egress_llm_net`:** Outbound-only bridge network allowing `agent-runtime` to reach configured LLM providers (OpenAI, Gemini, or LAN Ollama) while blocking lateral access to `data_net`.

### Step-by-Step Promotion Procedure

1. Open `/admin/standalone`, switch to **Docker Compose Export**, and click **Download docker-compose.yml** and **Copy .env.example** (or run `kanban-ctl promote export-compose --out-dir /opt/kanban-prod --domain kanban.example.com`).
2. Prepare your production directory:
   ```bash
   mkdir -p /opt/kanban-prod && cd /opt/kanban-prod
   ```
3. Copy your persistent data (`kanban_data` under `/var/lib/kanban/data`, including `attachments/`, `git-mirrors/`, `backups/`, `imports/`, and `secrets/keyring.json` holding `MASTER_KEK` and `KB_AUTH_PEPPER`):
   ```bash
   docker run --rm -v kanban_data:/from:ro -v kanban_prod_pgdata:/to alpine cp -a /from/. /to/
   ```
4. Populate your domain, secrets (`deploy/secrets/`), and `KB_TRUSTED_PROXIES` in `.env`, then launch the stack:
   ```bash
   docker compose up -d
   ```
5. Verify liveness, migration parity, and authenticated system status:
   ```bash
   docker compose ps
   curl -sf http://localhost:8080/api/v1/healthz
   docker compose exec kanban-api kanban-ctl db check-migrations
   ```

### Responsive Studio Views (Tablet and Mobile)

![Standalone Status Studio Tablet Landscape](images/slice4-standalone-1024x768-tablet-landscape.png)
![Standalone Status Studio Tablet Portrait](images/slice4-standalone-768x1024-tablet-portrait.png)
![Standalone Status Studio Mobile Portrait](images/slice4-standalone-390x844-mobile-portrait.png)

---

## Technical Appendix: `.kbbak` Cryptographic Formats

### Encrypted Backup Formats: KBKP Streaming vs KBBAK1 Snapshots

👍kanban uses two authenticated AES-256-GCM archive formats depending on whether the backup streams straight to your browser or writes scheduled snapshots on server disk:

```mermaid
flowchart LR
    subgraph DirectStream["Browser Download (KBKP Streaming)"]
        K1["POST /api/v1/admin/standalone/backup (AES-256-GCM Stream)"] --> K2["Browser Download kanban-backup.kbbak (34-byte KBKP header)"]
    end

    subgraph ServerSnapshot["Scheduled Server Snapshot (KBBAK1 Archive)"]
        B1["POST /api/v1/admin/standalone/backups/run-now (.kb_ops.sock)"] --> B2["Saved to /var/lib/kanban/data/backups (KBBAK1 tar bundle)"]
    end
```

#### 1. Streaming Direct Download (`KBKP` Format)

- **Endpoint:** `POST /api/v1/admin/standalone/backup`
- **Mechanism:** Streams an AES-256-GCM encrypted `pg_dump --format=custom` payload straight to the browser without buffering the full archive on server disk.
- **Envelope Header:** 34-byte binary header: `KBKP` (4-byte magic) + `version` (`1`, 1 byte) + `kdf_mode` (`1` for PBKDF2-HMAC-SHA256 600,000 iterations, `2` for HKDF-SHA256, 1 byte) + `salt` (16 bytes) + `nonce` (12 bytes), followed by AES-256-GCM ciphertext and a 16-byte authentication tag.

### Server-Side Automated Snapshots (`KBBAK1` Format)

- **Endpoint:** `POST /api/v1/admin/standalone/backups/run-now`
- **Privilege-Separated Ops Daemon:** Automated snapshots and restores run through a root-privileged local daemon listening on UNIX domain socket `/run/postgresql/.kb_ops.sock` (mode `0660`, group `65532`). The unprivileged `kanban_app` web process can only send fixed-operation JSON commands (`"pg_dump_raw"`, `"restore_backup"`, `"scheduled_backup"`), never arbitrary shell commands.
- **Storage Path:** Written to `/var/lib/kanban/data/backups` (`STOR-04`, `backups_data`) with ISO-8601 filenames such as `kanban-backup-20261125T144207Z.kbbak`.
- **Archive Layout:** Prefixed with 37-byte header `KBBAK1\x00\x01` using Argon2id (`KDF_MODE_ARGON2ID`: 64 MiB memory, time cost 3, parallelism 4) or `KDF_MODE_RAW`, encrypting 4 MiB AES-256-GCM chunks of a tar archive containing `manifest.json`, `database.pgdump`, `attachments/`, and `secrets_carryover.json` (`MASTER_KEK` and `KB_AUTH_PEPPER`).
