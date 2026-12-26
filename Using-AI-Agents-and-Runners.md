# Using AI Agents and Runners

Most project trackers lock AI features behind per-seat monthly add-ons and force your team's private specs through their cloud proxy. 👍kanban lets you bring your own OpenAI or Google Gemini key, or run **100% offline with local Ollama**, with zero per-seat AI fees, hard monthly spending caps, isolated agent scratchpads, and a 1-click kill switch.

Everything is configured visually from Workspace Settings (**AI Providers**, **Agents**, and **Remote Runners**), so your team can wire up AI ticket triage, inline autocomplete, and automated code reviewers without writing glue scripts.

```mermaid
flowchart TD
    subgraph Core["👍kanban AI & Agent Control Plane"]
        App["Board, Docs & Workflow Gates"]
        Protocol["Unified Provider Layer (agent/providers/base.py)"]
    end

    subgraph Providers["Choose Any Model or Runner"]
        OpenAI["OpenAI & Compatible Gateways (GPT-4o, vLLM, LiteLLM)"]
        Gemini["Google Gemini (Gemini 2.5 / Gemini 4)"]
        Ollama["Local Air-Gapped Ollama (Zero Cloud Egress)"]
        CLIPipe["Sandboxed CLI Agents (agy -p, codex exec, claude-code)"]
        Runner["Remote Build & Test Runners (Outbound mTLS :8444)"]
    end

    App --> Protocol
    Protocol --> OpenAI
    Protocol --> Gemini
    Protocol --> Ollama
    Protocol --> CLIPipe
    Protocol --> Runner
```

![Async Agent Gate Card States on the Kanban Board](images/16-async-agent-gate-states.png)

---

## AI Providers and Token Caps Studio

Connect your AI models in **AI Providers & Token Caps Studio** (`/admin/ai`). You can stack multiple providers in priority order so if your primary local cluster is busy or offline, 👍kanban fails over cleanly to your backup model.

![AI Providers & Token Caps Studio showing Failover Priority Stack](images/slice2-ai-studio-1440x900-light.png)

### Connect OpenAI, Gemini, or Air-Gapped Local Ollama
1. Open `/admin/ai` and click **+ Register Provider** to open the provider editor drawer.
2. Pick a quick preset (**Ollama Local**, **OpenAI**, or **Google Gemini**), or select **Protocol & Provider Engine** manually:
   - **Local Ollama (Zero Egress):** Point **HTTP Base URL** to `http://127.0.0.1:11434` (or a LAN GPU server). No API key is required for local runtimes. Click **Probe Models** to auto-discover installed models (`nemotron-3-super:latest`, `qwen2.5-coder:32b`, `llama3.3:70b`) and click the model chips to populate your allowlist.
   - **Google Gemini (Cloud):** Paste your API key in the **API Secret Key** field at the top of the drawer, keep `https://generativelanguage.googleapis.com`, and click **Probe Models** to verify live connectivity and select models.
   - **OpenAI / Compatible:** Use `https://api.openai.com/v1` (or local vLLM, LM Studio, llama.cpp, or LiteLLM proxy URLs), enter your key, and probe available models.
3. Expand **Advanced Settings** if you need to adjust sampling parameters, `Context Window (num_ctx)` (for `ollama` providers), or optional mTLS client certificates.
4. Click **Register Provider**, then use the **Up / Down** buttons on the provider cards to set your failover priority order.

![Register AI Provider Drawer with Quick Presets](images/slice2-ai-provider-drawer-create.png)

![Edit Local Ollama Inference Cluster with Live Probed Model Chips](images/63-ai-provider-ollama-probed-models.png)

![Edit Google Gemini Provider with Write-Only Top Key and Probed Models](images/62-ai-provider-gemini-top-key-probe.png)

### Security Custody & Air-Gap Protection
- **Write-Only Key Custody:** API keys are encrypted with envelope encryption before storage and never sent back to the browser (`0` password inputs echo plaintext keys).
- **Enterprise Air-Gap Mode:** Enabling `air_gap_mode: true` in Workspace Settings blocks all cloud egress at the network and API boundary. Requests to create or update `openai` or `gemini` providers return HTTP 409 `AIR_GAP_EGRESS_DENIED` (and probe/test endpoints return `{"ok": false, "error_code": "AIR_GAP_EGRESS_DENIED"}`), while local Ollama keeps running with zero external traffic.
- **SSRF Pinning for Ollama:** `OllamaSettings` (`agent/providers/ollama.py`) requires at least one model in `model_allowlist` and pins allowed CIDRs (`allowed_ollama_cidrs`) with redirects and proxy env vars disabled.

---

## Budget Caps

Prevent runaway bills with per-provider monthly or daily token limits in the **Token Budget & Usage Ledger** modal. Click **Token Budget** on any provider card to open it.

- **Enforced Cap:** Select **Enforce Token Cap**, pick a quick preset (`1M`, `5M`, `25M`, `100M`) or enter an exact token limit. Once `tokens_used >= token_cap`, new completions fail closed with `BudgetExceeded` (and inline Sparkle autocomplete returns status `budget`).
- **1-Click Hard AI Freeze:** Click **0 (Freeze)** to set `token_cap = 0` and immediately freeze all completions and agent runs through that provider.
- **Unlimited Quota:** Select **Unlimited Quota (No Cap)** to track token usage in the ledger without enforcing an automated cutoff (internal ceiling `10_000_000_000` tokens).

![Token Budget Modal showing Hard AI Freeze at Zero Tokens](images/slice2-ai-budget-modal-freeze.png)

![Token Budget Modal showing Unlimited Quota](images/slice2-ai-budget-modal-unlimited.png)

---

## Supported Runtimes

👍kanban routes requests across cloud APIs, local models, sandboxed CLI binaries, and remote build hosts through a single interface:

| Provider Key | Best For | Streaming | Tool Calling | Network Zone |
| :--- | :--- | :---: | :---: | :--- |
| `gemini` | Large specs, screenshot vision QA, fast verdicts | Yes | Yes (Native Function Calling) | `egress_llm_net` |
| `openai` | Complex planning, synthesis, code review | Yes | Yes (Native JSON Schema) | `egress_llm_net` |
| `ollama` | Air-gapped teams, strict data privacy, zero API cost | Yes | Yes (Model dependent) | `data_net` / local |
| `cli_pipe` | Deterministic CLI agents without bash exposure | No (Batch) | Pipe JSON protocol | `sandbox_net` (`nsjail`) |
| `remote_runner` | Full test suites, builds, and browser E2E gates | Yes (WSS) | Streamable RPC | Dedicated mTLS `:8444` |

---

## Provider Architecture and Abstraction Layer

Under the hood, `agent/providers/base.py` exposes three async contracts so switching between OpenAI, Gemini, local Ollama, or test fixtures never changes workflow code:

- **`LLMProvider`:** Handles text/streaming completions (`stream_complete`), typed JSON outputs (`generate_structured`), embeddings (`embed_batch`), and live health probes (`health_probe`).
- **`ToolCallingProvider`:** Powers multi-turn code/repo inspection via `chat_turn(ChatTurnRequest) -> ChatTurnResponse`, carrying `ToolDefinition` schemas, `ChatToolCall` outputs, `num_ctx`, and multimodal `ChatImage` attachments (`image/png`, `image/jpeg`, `image/webp`, up to `8192x8192` px, `MAX_CHAT_IMAGES = 8`, `MAX_IMAGE_BASE64_CHARS = 2,800,000`).
- **`ToolProbingProvider`:** Runs single-turn streaming tool probes (`probe_tool_call` / `kanban-agent validate-tool-call`) and stops as soon as the model emits its first valid `EmittedToolCall`.

For `ollama`, `OllamaSettings` enforces `model_allowlist` (`min_length=1`), `num_ctx` (`2048..262144`, default `65536`, overridable via `KANBAN_OLLAMA_NUM_CTX`), and `read_timeout_s` (`1.0..600.0`).

---

## Sampling Parameters

Tune model behavior per provider in **Advanced Settings**:

| Parameter | UI Control / Settings Key | Range / Allowed Values | Default | What It Controls |
| :--- | :--- | :--- | :--- | :--- |
| `temperature` | `provider-temperature-input` (`settings.temperature`) | `0.0` to `2.0` | `0.7` | Randomness. Keep low (`0.1` to `0.3`) for deterministic QA verdicts and tool calls. |
| `top_p` | `provider-top-p-input` (`settings.top_p`) | `0.0` to `1.0` | `1.0` | Nucleus sampling probability cutoff. |
| `max_tokens` | `provider-max-tokens-input` (`settings.max_tokens`) | `1` to `128000` | `4096` | Maximum output tokens generated per response. |
| `num_ctx` | `provider-num-ctx-input` (`settings.num_ctx`, `ollama` only) | `2048` to `262144` (integer, `> max_tokens`) | `65536` | Total prompt, tool, and output context window for Ollama; fallback `KANBAN_OLLAMA_NUM_CTX` or `--num-ctx`. |
| `timeout_ms` / `cutoff_timeout_ms` | `provider-timeout-ms-input` (`settings.timeout_ms`, `settings.cutoff_timeout_ms`) | `1000` to `600000` ms | `30000` ms | Hard deadline (up to 10 minutes) before aborting a slow model call. |
| `model_allowlist` | `provider-models-input` | `>= 1` non-empty model IDs | Probed list | Permitted model identifiers for completions and agent definitions. |
| `mtls_client_cert_pem` | `provider-mtls-cert-input` (`settings.mtls_client_cert_pem`) | PEM Certificate | Empty | Optional client certificate for mutual TLS provider endpoints. |

---

## Execution Harnesses

Giving an AI agent unrestricted bash access creates remote code execution risk. 👍kanban runs agents inside one of three controlled harnesses:

1. **`in_app_sdk`:** Calls your configured provider (`openai`, `gemini`, or `ollama`) directly from the worker process using strict JSON schemas and read-only tools.
2. **`cli_pipe` (Zero-Shell CLI Pipe):** Runs pre-approved CLI harnesses (`agy -p`, `codex exec -s read-only -`, `gemini-cli`, `claude-code`) inside a hardened `nsjail` / `setpriv` sandbox with no interactive shell, a read-only root filesystem, disabled networking (`CLONE_NEWNET`), a 512 MB memory cap, and a 15-second timeout.
3. **`remote_runner`:** Dispatches work over encrypted mTLS WebSockets to a dedicated build/test host in your own pool.

```mermaid
sequenceDiagram
    autonumber
    participant Engine as AI Orchestrator
    participant Sandbox as nsjail Sandbox
    participant Model as CLI Pipe (agy -p / codex exec -s read-only -)

    Engine->>Sandbox: Start isolated process (CLONE_NEWNET, RO rootfs, 512MB RAM)
    Engine->>Sandbox: Write structured prompt.json to STDIN
    Sandbox->>Model: Run CLI harness with zero bash/shell
    Model->>Sandbox: Emit structured JSON to STDOUT
    Sandbox-->>Engine: Return validated output
    Engine->>Engine: Check Pydantic response schema
```

```bash
# Example zero-shell CLI pipe invocation (wrapped by nsjail/setpriv at the OS sandbox layer):
cat prompt.json | agy -p > response.json
```

---

## Agent Definitions Studio

Create specialized AI team members (such as `@reality-checker`, `@qa-gatekeeper`, or `@security-auditor`) at `/admin/agents` (or `/projects/{proj}/settings/agents`).

![Autonomous Agent Definitions Studio showing Registered Agents](images/slice2-agent-studio-1440x900-light.png)

![Agent Definitions Studio Card Overview](images/44-admin-agent-definitions.png)

### Creating and Testing a Custom Agent Role
1. Click **+ Register Agent** in `/admin/agents` (or call `POST /api/v1/workspaces/{ws}/agent-definitions`).
2. Give the agent a permanent slug (for example `reality-checker`) and choose its **Harness Kind** (`in_app_sdk`, `cli_pipe`, or `remote_runner`), provider/model, and cutoff timeout (`1,000` to `600,000` ms).
3. Choose its **Repository Access Mode** and allowed read-only MCP tools (`search_tickets`, `read_ticket`, `search_knowledge`, `read_doc`).
4. Write Markdown **System Instructions** (when left empty or when `reality_checker` is enabled, `InAppSdkHarness` automatically applies `load_reality_checker_guidance()` for strict evidence-based QA).
5. Click **Save Agent**, then click **Test Validation** (calling `POST /api/v1/agent-definitions/{agent}:validate`).

The **Agent Validation Modal** runs a safe canary probe (`kanban_validation_ping`) with zero workspace data access and shows a 4-section trace (`=== 1. RENDERED CONTEXT ===`, `=== 2. TOOL TRACE ===`, `=== 3. LATENCY & TOKENS ===`, `=== 4. SCHEMA & POLICY STATUS ===`).

![Test Validation Modal showing Live Tool Trace and Latency](images/slice2-agent-validation-modal-trace.png)

![Agent Validation Modal Canary Probe Output](images/60-agent-validation-modal.png)

---

## Repository Access

Inside the Agent Definition editor, choose exactly how much codebase visibility an agent receives:

| Mode | Access Level | Default | Security Boundary |
| :--- | :--- | :---: | :--- |
| `none` | Ticket & Doc metadata only | `none` | Agent sees no source code or Git history. |
| `ro_vfs_mount` | Read-Only Virtual Filesystem Mount | None | Mounts the repository read-only (`CLONE_NEWNS`); all writes fail at the kernel boundary. |
| `bare_git_tools` | Bare Git Read-Only Tools | None | Exposes read-only `git --git-dir=<mirror_path>` tools (`repo_tree`, `repo_read_file`, `repo_view_image`, `repo_grep`, `repo_git_log`, `repo_git_diff`) pinned to `repo_context.head_commit` under `KANBAN_REPO_MIRROR_DIR` (`/var/lib/kanban/data/git-mirrors/<workspace_id>/<binding_id>.git`). |

---

## 5 Built-In Multi-Agent Safety Guardrails

Running multiple AI agents on the same backlog fails quickly without guardrails. 👍kanban enforces five protections automatically across every ticket:

1. **15-Minute Ticket Claims (Atomic Leases):** Calling `begin_work` locks the ticket for 15 minutes with an incrementing version number (`fencing_token`). If an agent crashes, the lock clears automatically after 15 minutes; if two agents collide, the stale write gets `409 LEASE_CONFLICT`.
2. **Silent `🤖 Workpad` (Zero Comment Spam):** Intermediate tool outputs, retry logs, and scratch notes go into a collapsible `🤖 Workpad` drawer instead of flooding human comment threads.
3. **3-Strike Rework Pause (Circuit Breaker):** If an automated QA gate rejects an agent's submission 3 times in a row, the ticket pauses agent transitions (`409 REWORK_LOOP_LIMIT_EXCEEDED`) until a human reviews and resets it. Timeouts and `⚠️🤖` infrastructure errors fail closed without burning a strike.
4. **Automatic Secret Blocking:** Every comment, ticket edit, workpad update, and doc is scanned synchronously in memory for API keys, PEM blocks, DSNs, and high-entropy secrets before reaching PostgreSQL.
5. **1-Click Kill Switch:** Revoke any active agent grant across a ticket or workspace immediately from the Access Inspector (`🛡️`).

![Rework Loop Diagnostic Workpad after 3 Consecutive Vetoes](images/70-mcp-scoping-and-rework-loop.png)

For the PostgreSQL CAS lease SQL, circuit-breaker state machine, and Shannon-entropy scanner rules behind these guardrails, see [How Agent Leases, Workpads, and Secret Scanning Work](How-Agent-Leases-and-Secret-Scanning-Work).

---

## Agent Revocation and Security Controls

When an agent misbehaves or a credential looks suspicious, open the ticket's Access Inspector (`🛡️`) and click **Confirm Kill Switch** to revoke all active agent grants immediately.

![Effective Access Inspector showing 1-Click Agent Kill Switch](images/18-agent-kill-switch.png)

---

## Remote Runners

When agents need to run full test suites, compile binaries, or drive Playwright browsers, deploy dedicated **Remote Runners** from `/admin/agent-runners`.

```mermaid
sequenceDiagram
    autonumber
    participant Admin as Admin
    participant Studio as Remote Runners Studio (/admin/agent-runners)
    participant Server as 👍kanban Server
    participant Daemon as Remote Runner Host

    Admin->>Studio: Click "+ Mint Enrollment Token"
    Studio->>Server: Mint single-use token (Max 15 min TTL)
    Server-->>Studio: Display copyable CLI enrollment command
    Admin->>Daemon: Run enrollment command as non-root user
    Daemon->>Server: Connect to mTLS port :8444 & solve PoP handshake
    Server->>Server: Bind hardware-pinned X.509 client cert
    Server-->>Daemon: Runner marked ONLINE (15s heartbeats)
```

![Remote mTLS Runners Studio showing Online Pools and Rotation Guidance](images/slice2-runner-studio-1440x900-light.png)

![Remote Runners Studio Pool Cards](images/45-admin-runner-studio.png)

![Mint Runner Enrollment Token Form](images/61-runner-mint-token-modal.png)

![Generated Single-Use Runner Enrollment Command](images/slice2-runner-mint-token-modal.png)

### Runner Infrastructure and Protocol Security

- **Dedicated mTLS Port `:8444` & Proof-of-Possession:** Runners connect exclusively over mutual TLS port `:8444` (or `/api/v1/agent-runners/ws`) and solve a cryptographic PoP challenge (`kb-runner-pop-v1:{runner_id}:{nonce}:{cert_sha256}`). Plain HTTP and unauthenticated TLS requests are rejected.
- **Single-Use 15-Minute Enrollment Tokens:** Clicking `+ Mint Enrollment Token` (requires AAL2 step-up auth) creates a single-use token (`kb_rnr_enroll_...`) valid for at most 900 seconds (15 minutes). It burns on first use.
- **Unprivileged Non-Root Daemon & POSIX Permissions:** The runner runs without root privileges and locks down key material: state dir `0o700`, `client.key` `0o600`, `ca.pem` `0o600`, and `client.crt` `0o644`.
- **Enrolling & Starting a Runner:**

```bash
echo "$TOKEN" | uv run kanban-agent-runner enroll \
  --server-url https://kanban.example.com \
  --token-stdin \
  --pool default

uv run kanban-agent-runner run
# Or specify an explicit config file:
uv run kanban-agent-runner run --config ~/.local/state/kanban-runner/runner.toml
```

- **Certificate Rotation:** Runner certificates are bound to the host and cannot be renewed in place. To rotate or decommission a node, click **1-Click Revoke (AAL2)** (`POST /api/v1/admin/agent-runners/{id}:revoke` - revoked certs immediately receive HTTP 403), mint a fresh token, and re-enroll.

---

## Multi-Provider Benchmark Cutoff Timeout Guide

Every provider, workflow hook, project default, and agent definition supports a configurable timeout (`1,000` to `600,000` ms, up to 10 minutes). At runtime, `resolve_effective_gate_timeout_ms` (`kanban/workflows/gate_types.py`) resolves precedence strictly as `hook -> project -> agent -> 60,000 ms`, capped by `provider.settings.timeout_ms`.

When an upstream model exceeds its budget, the worker fails closed (`GATE_TIMEOUT`, `decision="timed_out"`, `outcome_kind="timeout"`, `system_error=False`), posts a `🛑🤖 Gate` timeout note, leaves the ticket in its source state, and leaves `rework_rejection_streak` untouched (infrastructure errors record `system_error=True` with a `⚠️🤖 Gate` warning).

### Measured In-Transition Benchmarks (`In Progress -> Done`)

Measured end-to-end against `kanban-liveqa-2` on a passing code ticket (`KAN-1`) and an impossible ticket (`KAN-2: "Build a rocket ship and serve ice cream on Saturn"`):

| Runtime & Model | Cutoff (`timeout_ms`) | Passing Ticket (`KAN-1`) | Latency | Impossible Ticket (`KAN-2`) | Latency | Guidance |
| :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| **Google Gemini** (`gemini-2.5-flash-lite`) | `20000` | `approve` (`Done`) | `3,215 ms` | `reject` (`In Progress`) | `1,594 ms` | Fastest cloud option with strict schema adherence. |
| **OpenAI Cloud** (`gpt-4o-mini`) | `20000` | `approve` (`Done`) | `3,846 ms` | `reject` (`In Progress`) | `2,224 ms` | Fast cloud fallback with native JSON schema support. |
| **Local Ollama Edge** (`gemma4:e2b`) | `25000` | `approve` (`Done`) | `19,892 ms` | `reject` (`In Progress`) | `5,213 ms` | Strong air-gapped 2B edge model; use `20000`-`25000 ms`. |
| **Local Ollama GPU/CPU** (`gemma3:4b`) | `20000` / `35000` | `timed_out` (20s) / `approve` (35s) | `20,929 ms` / `31,431 ms` | `reject` (`In Progress`) | `16,630 ms` | Set `>= 35000 ms` if VRAM is shared across models. |
| **Local Ollama GPU/CPU** (`granite3.3:2b`) | `20000` | `timed_out` (fail-closed) | `20,321 ms` | `reject` (`In Progress`) | `12,691 ms` | Keep warm or set `25000 ms` cutoff. |
| **Local Ollama Reasoning** (`nemotron-3-super:latest`) | `5000` (Strict) | N/A | N/A | `GATE_TIMEOUT` (fail-closed) | `6,023 ms` | Confirms strict 5s fail-closed protection. |
| **Local Ollama Reasoning** (`nemotron-3-super:latest`) | `45000` (Extended) | `approve` (`Done`) | `31,940 ms` | `reject` (`In Progress`) | `26,502 ms` | Use `45000`-`60000 ms` for heavy reasoning models. |

### Choosing a Cutoff Timeout
- **Fast Cloud Models (`gpt-4o-mini`, `gemini-2.5-flash-lite`):** `15000` to `20000` ms.
- **Local 2B-4B Edge Models (`gemma4:e2b`, `gemma3:4b`, `granite3.3:2b`):** `25000` to `35000` ms.
- **Heavy Reasoning Models (`nemotron-3-super:latest`, `deepseek-r1`):** `45000` to `60000` ms (or set a strict `5000`-`10000` ms cutoff on fast-moving columns).

---

## Deterministic Testing & Local CLI Diagnostics

Test AI tool calls and workflow gates offline without burning tokens or hitting live APIs:

- **Offline Test Fixtures (`FixtureLLMProvider`, `FixtureCLIRunner`):** Replay recorded JSON responses, simulate `429` rate limits, and verify timeout handling in CI.
- **Local CLI Validation (`kanban-agent`):**

```bash
# Probe single-turn streaming tool calling
kanban-agent validate-tool-call \
  --provider ollama \
  --base-url http://127.0.0.1:11434 \
  --model qwen2.5-coder:7b \
  --num-ctx 65536 \
  --http-cassette tests/fixtures/ai/tool_probe.yaml

# Validate a workflow transition gate locally (or record a scrubbed HTTP cassette)
kanban-agent validate-transition \
  --agent-config agent.yaml \
  --ticket-file test_ticket.yaml \
  --repo-path /path/to/repo \
  --from-state "In Progress" \
  --to-state "Done" \
  --provider ollama \
  --base-url http://127.0.0.1:11434 \
  --model qwen2.5-coder:7b \
  --num-ctx 65536 \
  --record-http-cassette recorded_gate.yaml
```

Supported flags: `--provider` (`fixture`, `ollama`, `gemini`, `openai`, plus `router` / `cli_pipe` on `validate-tool-call`), `--base-url`, `--model`, `--num-ctx` (`2048` to `262144`, default `65536`), `--http-cassette`, and `--record-http-cassette`.

---

## Onboarding Coding Assistants via `/llms.txt`

### Guide E: Using the Local-Folder /llms.txt Onboarding Prompt
1. Open **Project Settings > Advanced > AI & Agents** (or `/docs`, `/about`, or `/settings/mcp`).
2. Copy the generated prompt and paste it into Claude Code, OpenAI Codex, or Gemini CLI / Antigravity:

```text
Read https://kanban.example.com/llms.txt, learn 👍kanban's ticket workflow, interview me on Execution Mode (Single-Thread, Teamwork, or Swarm), Model/Quota Strategy (Gemini 4 Hydrogen, Hybrid, or Unconstrained Sol MAX / Claude Ultra), and QA Rigor, and save my preferences strictly to the local project folder (.agents/skills/ and AGENTS.md) - do NOT modify global home/system directories (~/.claude, ~/.codex, ~/.gemini, ~/.agents) unless I explicitly request global installation.
```

3. Your assistant fetches `/llms.txt`, discovers the project skills (`kanban-workflow-setup`, `kanban-ticket`, `kanban-agent-manager`, `reality-checker`), interviews you, writes rules inside `.agents/skills/`, and saves preferences via `PATCH /api/v1/users/me/preferences` (`agent_onboarding_prefs`).

![Agent Onboarding Prompt Card in Light Mode](images/slice2-onboarding-1440x900-light.png)

### Agent Onboarding Prompt Axes
The `AgentOnboardingPromptCard` persists `agent_onboarding_prefs` across five axes:

1. **Persistence Scope (`scope`):** Keep skills strictly in the repo folder (`local_only`, recommended) or allow global workstation directories (`global_allowed`: `~/.claude`, `~/.codex`, `~/.gemini`, `~/.agents`).
2. **Execution Topology (`execution_mode`):** Choose `swarm` (parallel worktree builders), `teamwork` (coordinator + sub-agents), or `single_thread` (solo agent).
3. **Model & Quota Strategy (`model_strategy`):** Choose `quota_sipping_flash` (Gemini 4 Hydrogen / Haiku 2x multiplier default), `hybrid`, or `unconstrained_max` (Sol MAX / Claude Ultra / Gemini Carbon).
4. **QA & Verification Rigor (`qa_rigor`):** Choose `strict_forensic` (`reality-checker` + `>=95%` coverage, default) or `standard` (`>=80%` unit coverage).
5. **Custom Instructions / Constraints (`custom_notes`):** Optional project rules (up to 4,096 characters) appended verbatim to the prompt.

---

<details>
<summary>Dark mode, tablet, and mobile studio previews</summary>

#### AI Providers & Token Caps Studio
![AI Providers Studio - Desktop Dark](images/slice2-ai-studio-1440x900-dark.png)
![AI Providers Studio - Tablet Landscape](images/slice2-ai-studio-1024x768-tablet-landscape.png)
![AI Providers Studio - Tablet Portrait](images/slice2-ai-studio-768x1024-tablet-portrait.png)
![AI Providers Studio - Mobile Portrait](images/slice2-ai-studio-390x844-mobile-portrait.png)

#### Autonomous Agent Definitions Studio
![Agent Definitions Studio - Desktop Dark](images/slice2-agent-studio-1440x900-dark.png)
![Agent Definitions Studio - Tablet Landscape](images/slice2-agent-studio-1024x768-tablet-landscape.png)
![Agent Definitions Studio - Tablet Portrait](images/slice2-agent-studio-768x1024-tablet-portrait.png)
![Agent Definitions Studio - Mobile Portrait](images/slice2-agent-studio-390x844-mobile-portrait.png)

#### Remote Runners Studio & Onboarding Card
![Remote Runners Studio - Desktop Dark](images/slice2-runner-studio-1440x900-dark.png)
![Remote Runners Studio - Tablet Landscape](images/slice2-runner-studio-1024x768-tablet-landscape.png)
![Remote Runners Studio - Tablet Portrait](images/slice2-runner-studio-768x1024-tablet-portrait.png)
![Remote Runners Studio - Mobile Portrait](images/slice2-runner-studio-390x844-mobile-portrait.png)
![Agent Onboarding Prompt Card - Desktop Dark](images/slice2-onboarding-1440x900-dark.png)

</details>
