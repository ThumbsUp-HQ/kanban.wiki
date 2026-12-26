# Getting Started with 👍kanban

Go from an empty directory to a live Kanban board with embedded PostgreSQL, Passkey or Authenticator App (TOTP) login, team access controls, and connected coding agents in two minutes. Every feature ships free under Apache-2.0 with zero per-seat AI or Single Sign-On paywalls.

---

## 10-Second Prerequisite Check

You only need three things to run 👍kanban locally:

- **Docker Engine** (or Docker Desktop) with `docker compose` v2 (`docker compose version`)
- **Port `8080` free on loopback** (`127.0.0.1:8080`)
- **A modern browser** (Chrome, Firefox, Safari, or Edge)

> **Important (Cloned Repo Users):** Never run bare `docker compose up -d` inside a cloned repository root. The root `docker-compose.yml` defines the 9-service multi-container production stack. Always use `deploy/standalone/compose.yaml` (`docker compose -f deploy/standalone/compose.yaml up -d --wait`) or copy the standalone `compose.yaml` below into an empty folder.

---

## Option A: Let Your Coding Agent Set It Up in 1 Prompt

### Setup: Just copy it to your agent

| 1. Paste 1 Prompt | 2. Agent Boots & Tailors Board | 3. You Take Over in 2 Tabs |
| :--- | :--- | :--- |
| Copy the 38-word setup prompt below into Claude Code, Codex, Gemini CLI / Antigravity, or Cursor. | Your agent boots 👍kanban locally on `127.0.0.1:8080`, reads `/llms.txt`, names your starter project, and tailors your board. | You rotate your initial password / MFA in Tab 1 and mint a scoped MCP key in Tab 2. |

```text
Goal: set up 👍kanban locally and hand control back to me. Read
https://raw.githubusercontent.com/ThumbsUp-HQ/kanban/main/llms-setup.txt
and execute one step at a time: start Docker, read
http://localhost:8080/llms.txt, tailor my project and repo skills, then open
the password and MCP token tabs.
```

- **What your agent automates:** Starts the local container bound strictly to `127.0.0.1:8080`, discovers your repository context (automatically naming your starter project from the repo or defaulting to `General`), tailors columns and fields by role (such as `CVE / Advisory ID`, `Impact`, and `Likelihood` fields for security engineers vs lean boards for standard developers), and writes `.agents/skills/` and `AGENTS.md` strictly inside your repo folder.
- **What your agent never touches:** Global home/system directories (`~/.claude`, `~/.codex`, `~/.gemini`, `~/.agents`), your master password, MFA passkeys/TOTP secrets, or plaintext MCP tokens after minting.
- **Where you take over:** Complete the 2-tab human custody handover in your browser: Tab 1 rotates your initial password / MFA (`/settings/profile?onboarding=password#change-password`) and Tab 2 mints your scoped MCP key (`/settings/mcp?scope=project&onboarding=token`).

---

## Option B: Run Locally in 60 Seconds (Docker Compose)

Create an empty directory, save the following file as `compose.yaml`, and start the container:

```yaml
services:
  kanban:
    image: "${KB_IMAGE:-adamoutler/thumbs-up-kanban:latest}"
    container_name: thumbs-up-kanban
    restart: unless-stopped
    stop_grace_period: 15s
    ports:
      - "127.0.0.1:8080:8080"
    environment:
      KB_PUBLIC_ORIGIN: "${KB_PUBLIC_ORIGIN:-http://localhost:8080}"
    volumes:
      - kanban_data:/var/lib/kanban/data
    tmpfs:
      - /run/kanban:rw,noexec,nosuid,nodev,size=16m
    healthcheck:
      test:
        [
          "CMD",
          "/opt/kanban/.venv/bin/python",
          "-c",
          "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/api/v1/healthz', timeout=3)",
        ]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 45s

volumes:
  kanban_data:
```

Start 👍kanban and wait for its embedded PostgreSQL database and health check to pass:

```bash
docker compose up -d --wait
```

Once you sign in, you can verify your persistent volume mount, built-in WebAssembly formula sandbox, and backup status at any time from the **System Storage, Backups & Deployment** modal in the admin settings area.

![System Storage, Backups & Deployment modal showing mounted persistent volume and active WebAssembly formula sandbox](images/04-standalone-status-panel.png)

---

## Claim Your Admin Account (Zero Default Passwords)

👍kanban never ships default `admin/admin` credentials. On first boot, the container creates a single-use setup link inside `/run/kanban/setup_token` and redacts it from `docker logs` so secrets never sit in shell history or log aggregators.

1. **Print your one-time setup URL:**

   ```bash
   printf 'http://localhost:8080/setup?token=%s\n' "$(docker exec thumbs-up-kanban cat /run/kanban/setup_token)"
   ```

   If you set a custom `KB_PUBLIC_ORIGIN`, replace `http://localhost:8080` with that exact URL. Always open the full `/setup?token=...` link rather than bare `/setup`.

2. **Complete Step 1 (Account & Starter Workspace):** Enter your administrator username, display name, a 14+ character master password, and your initial workspace and project names (defaulting to `General` and `Default Project`).

   ![Kanban Initial Setup wizard Step 1 showing administrator account, 14-character password requirement, and initial workspace/project fields](images/01-first-boot-setup.png)

3. **Complete Step 2 (Choose Passkey or Authenticator App):**
   - **On `http://localhost:8080` or HTTPS (`https://kanban.example.com`):** Both **Passkey (WebAuthn)** (Touch ID, Face ID, Windows Hello, or YubiKey) and **Authenticator App (TOTP)** work out of the box.
   - **On `http://127.0.0.1:8080` or a LAN IP (`http://192.168.x.x:8080`):** Choose **Authenticator App (TOTP)**. Browsers block WebAuthn Passkeys on raw IP addresses and non-localhost HTTP origins. Leave `KB_WEBAUTHN_RP_ID` unset and set `KB_PUBLIC_ORIGIN=http://<LAN_IP>:8080`.

4. **Complete Step 3 (Save Recovery Codes):** Copy or download your 10 one-time recovery codes before entering your workspace. Each code works once if you lose your 2FA device.

   ![One-Time Recovery Codes modal displaying 10 backup codes with Copy Codes and confirmation buttons](images/34-mfa-recovery-codes.png)

---

## Tour Workspace Home & Create Your First Board and Ticket

After setup, you land on **Workspace Home**, which lists every project card with direct links to `Work Items`, `Board`, `Stickies`, `Docs`, `Settings`, and `Custom Fields`.

![Workspace Home displaying project cards with direct links to Work Items, Board, Stickies, Docs, Settings, and Custom Fields](images/05-workspace-home.png)

1. **Create or open a project:** Click `+ Create Project` on Workspace Home (or `+ Project` in the left sidebar) and open its **Board** tab (`Issues`, `Board`, `Table`, `Calendar`, and `Timeline` sit across the top bar).
2. **Create your first Markdown ticket:** Press `C`, click `+ New Issue` in the top bar, or click `+ New work item` at the bottom of any column (`Backlog`, `Todo`, `In Progress`, `In Review`). Write rich descriptions, checklists, or Mermaid diagrams directly in Markdown.

   ![Create work item modal with Summary, Markdown Description, State, Priority, and Advanced Properties](images/08-quick-create-modal.png)

3. **Drag, filter, and switch views:** Drag cards between columns, filter by `States`, `Group`, or `Sub-group` swimlanes, or switch to `Table` for inline editing and `Timeline` for dependency arrows.

   ![Kanban Board view showing Backlog, Todo, In Progress, and In Review columns with priority badges and assignee pills](images/06-board-view.png)

---

## Invite Teammates & Inspect Access

Open **Project Settings -> Security -> Members & Access** to add teammates by name, `@handle`, or email with clear roles such as `Member (Read & Write)`. Click **Inspect Effective Access** at any time to verify exactly which users, groups, and agents can view or edit a project or individual ticket.

![Project Settings Members & Access screen showing Add Project Member controls and Inspect Effective Access button](images/56-project-members-access-acl.png)

Want your team to sign in with Google Workspace, Okta, Entra ID, or Active Directory (LDAPS)? Open **Admin -> Auth Cards** (the Authentication Studio) to add, reorder, and live-test SSO cards alongside your emergency break-glass local admin login.

![Authentication Studio showing Google Workspace OIDC, Corporate Active Directory LDAPS, and Local Password login cards with Test handshake buttons](images/03-admin-auth-studio.png)

---

## Connect Your Coding Agent in 60 Seconds

You can connect Claude Code, Cursor, Gemini CLI, Antigravity, or OpenAI Codex without burning 30,000 context tokens on bloated REST wrappers.

1. Open your user menu (`Settings -> MCP Access`) and click **+ Mint MCP Key**.
2. Pick a scope (`Project` keeps the key locked to one project), copy the ready-to-paste config snippet for your client tab (`Claude Code`, `Cursor`, `Gemini CLI`, `Antigravity`, `OpenAI Codex`, or `OAuth 2.1`), and click **Done**.

   ![MCP Access Key & Config Snippet modal showing a minted project-scoped key and tabs for Claude Code, Cursor, Gemini CLI, Antigravity, OpenAI Codex, and OAuth 2.1](images/58-mcp-client-snippets-mint.png)

3. Want teammates' coding agents to auto-configure themselves for your repo? Open **Project Settings -> Advanced -> AI & Agents** to customize and copy your project's `/llms.txt` onboarding prompt.

   ![Project Settings AI & Agents tab showing Agent Onboarding Prompt generator for persistence scope, execution topology, model strategy, and QA rigor](images/slice2-onboarding-1440x900-light.png)

---

## Day-Zero Troubleshooting FAQ

- **Why does `/setup` show an invalid or expired token screen?**
  Opening bare `http://localhost:8080/setup` without `?token=...` always fails closed. Re-run `printf 'http://localhost:8080/setup?token=%s\n' "$(docker exec thumbs-up-kanban cat /run/kanban/setup_token)"` and open the full URL. Tokens expire after 60 minutes; restarting the unconfigured container issues a fresh token.
- **Why is the Passkey option unavailable when accessing over a LAN IP?**
  Browser WebAuthn rules forbid Passkeys on raw IP addresses (`127.0.0.1` or `192.168.x.x`) and non-localhost plain HTTP URLs. Pick **Authenticator App (TOTP)** during setup, or place Caddy/Nginx HTTPS with a real domain name in front and set `KB_PUBLIC_ORIGIN=https://kanban.example.com`.
- **I see an ephemeral storage warning in the header or logs.**
  Make sure `-v kanban_data:/var/lib/kanban/data` is attached to your container so PostgreSQL data, attachments, backups, and auto-generated keys survive restarts.
- **`docker compose up -d` failed in the cloned repository directory.**
  From a cloned repo root, pass the standalone file explicitly: `docker compose -f deploy/standalone/compose.yaml up -d --wait`.

---

## Next Steps

- **Migrating an existing backlog?** Follow [Importing from Jira, Linear, GitHub Issues, and Plane](Importing-from-Jira-Linear-GitHub-and-Plane).
- **Connecting AI workflows and QA gates?** Read [Connecting Coding Agents via MCP](Connecting-Coding-Agents-via-MCP) and [Automating Workflows and QA Gates](Automating-Workflows-and-QA-Gates).
- **Deploying with HTTPS for your whole company?** See [Self-Hosting with Docker, HTTPS Reverse Proxy, and Encrypted Backups](Self-Hosting-Docker-and-Backups).
