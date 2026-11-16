# Production Promotion and Backup Runbook

## Overview

Teams frequently evaluate software in a standalone environment before promoting it to a production cluster. In conventional ticketing platforms, moving from a single test container to a hardened multi-container architecture requires painful manual database migrations, re-uploading media assets, and rebuilding configuration.

👍kanban provides a streamlined, reliable **Production Promotion and Encrypted Backup Architecture** (`docs/PROMOTION_AND_BACKUP.md`). With standardized tools, administrators can promote standalone deployments or execute disaster recovery with minimal downtime.

---

## Standalone to Production Promotion Workflow

Moving from a single-container standalone instance (`docker run`) to the 5-network production stack (`docker compose`) takes five sequential steps:

```mermaid
flowchart TD
    S1["Step 1: Drain Active Traffic<br/>kanban-ctl promote --drain --timeout=30s<br/>Halt requests and flush WAL"]
    S2["Step 2: Export Production Compose Bundle<br/>kanban-ctl promote --export-compose ./deploy/prod/<br/>Generate 5-network compose and config"]
    S3["Step 3: Transfer PostgreSQL Data Volume<br/>Copy /var/lib/kanban/data to production volume<br/>Hardware-level data preservation"]
    S4["Step 4: Launch Production Stack<br/>docker compose -f deploy/prod/docker-compose.yml up -d<br/>Compartmentalized 5-network isolation"]
    S5["Step 5: Post-Promotion Verification<br/>kanban-ctl health --full && kanban-ctl audit-links<br/>Verify 100% integrity"]

    S1 --> S2
    S2 --> S3
    S3 --> S4
    S4 --> S5
```

![Standalone to Production Compose Export Modal](images/27-standalone-compose-export.png)

### Detailed Execution Steps

#### Step 1: Drain Active Traffic
Halt incoming requests and flush PostgreSQL Write-Ahead Logs (WAL):
```bash
docker exec -it thumbs-up-kanban kanban-ctl promote --drain --timeout=30s
```

#### Step 2: Export Production Configuration
Generate the hardened 5-network `docker-compose.yml` and environment templates from the running instance:
```bash
docker exec -it thumbs-up-kanban kanban-ctl promote --export-compose /tmp/deploy/
docker cp thumbs-up-kanban:/tmp/deploy ./deploy-prod
```

#### Step 3: Transfer Persistent Volumes
Copy the internal database directory to the dedicated production storage volume:
```bash
docker volume create kanban_postgres_prod_data
docker run --rm \
  -v kanban_data:/from:ro \
  -v kanban_postgres_prod_data:/to \
  alpine cp -a /from/. /to/
```

#### Step 4: Launch Production Stack
Start the compartmentalized multi-container cluster:
```bash
cd deploy-prod
docker compose up -d
```

#### Step 5: Post-Promotion Verification
Confirm service availability and object graph integrity:
```bash
docker compose exec app kanban-ctl health --full
docker compose exec app kanban-ctl audit-links --dry-run
```

---

## Encrypted KBBAK1 Backup Archive Format

👍kanban implements a unified backup format named **KBBAK1**. Rather than taking unencrypted raw SQL dumps, KBBAK1 produces an encrypted, tamper-evident bundle:

```mermaid
flowchart LR
    subgraph Contents["KBBAK1 Archive Members"]
        M["manifest.json<br/>(SHA-256 Checksums, Versions)"]
        D["database.sql.gz<br/>(Complete PostgreSQL Dump)"]
        O["object_graph.jsonl<br/>(Universal Spine & Links)"]
        A["media/<br/>(Attachments & Visual Assets)"]
    end

    subgraph Crypto["Cryptographic Envelope"]
        KDF["PBKDF2 KDF<br/>(600,000 Iterations)"]
        AES["AES-256-GCM<br/>Ciphertext Stream"]
    end

    Contents --> KDF
    KDF --> AES
    AES --> Bundle[".kbbak1 Encrypted Bundle"]
```

### KBBAK1 Archive Structure
- **`manifest.json`:** Contains platform version, schema migration hash, tenant IDs, and SHA-256 checksums of all internal components.
- **`database.sql.gz`:** Complete PostgreSQL cluster dump including all schemas, RLS policies, and extensions.
- **`object_graph.jsonl`:** Portable Universal Object Graph spine and typed links export for cross-version reconciliation.
- **`media/`:** Uploaded attachments, document assets, and user avatars.

### Cryptographic Envelope
The entire tarball is encrypted using AES-256-GCM. The encryption key is derived from the administrative backup secret (`BACKUP_KEY`) using PBKDF2 with 600,000 iterations:
```bash
# Create an encrypted backup archive
kanban-ctl backup create \
  --encrypt \
  --output /var/backups/kanban-$(date +%Y%m%d-%H%M%S).kbbak1
```

![System Settings and Environment Configuration](images/26-system-settings.png)

---

## Disaster Recovery and Restoration

Restoring a cluster from an encrypted backup archive is completely automated.

```bash
# Step 1: Validate archive integrity without restoring
kanban-ctl backup verify --input /var/backups/kanban-snapshot.kbbak1

# Step 2: Execute full disaster recovery restoration
kanban-ctl backup restore \
  --input /var/backups/kanban-snapshot.kbbak1 \
  --decrypt \
  --confirm-overwrite
```

### Post-Restore Automated Verification
Following database restoration:
1. All database sequences are automatically synchronized.
2. The **Invalid Object Link Auditor** executes immediately to verify referential integrity.
3. RLS policies are audited to confirm that `kanban_app` lacks bypass permissions.
4. Active WebSocket sessions are broadcast a reconnect signal.
