# [Guide] Multi-Provider AI Engine, Execution Harnesses, and Runners

## Overview

Unlike commercial SaaS ticketing platforms that hardcode proprietary cloud models behind expensive monthly add-ons, 👍kanban features an open, multi-provider **AI Orchestration Engine** (`agent/`). Organizations can leverage cloud AI providers, local open-source models, or zero-shell isolated command-line pipes without changing application code.

Supported provider ecosystems:
- **Cloud LLMs:** Google Gemini (Gemini 2.5 Flash, Gemini 2.5 Pro), OpenAI (GPT-4o, GPT-4o-mini), and OpenAI-compatible gateways.
- **Local Private LLMs:** Ollama (Llama 3, DeepSeek-R1, Qwen 2.5) running completely on-premise with zero data egress.
- **Zero-Shell CLI Pipe Harnesses:** Direct pipe execution (`agy -p`, `codex -p`) running inside hardened Linux sandboxes.
- **Remote Read-Only mTLS Runners:** Distributed runners executing builds and code inspections over encrypted WebSockets.

```mermaid
flowchart TD
    subgraph Core["👍kanban Agent Runtime"]
        App["FastAPI & Worker Dispatcher"]
        Protocol["LLMProvider Interface (agent/providers/base.py)"]
    end

    subgraph Providers["Multi-Provider Implementations"]
        OpenAI["OpenAI Provider - GPT-4o, o3-mini, compatible gateways"]
        Gemini["Google Gemini Provider - Gemini 2.5 Flash / Pro (native tools)"]
        Ollama["Local Ollama Provider - Llama 3, DeepSeek-R1, Qwen 2.5"]
        CLIPipe["Zero-Shell CLI Pipe - agy -p / codex -p in nsjail"]
        Runner["Remote mTLS Runner - Encrypted WSS, read-only repo"]
    end

    App --> Protocol
    Protocol --> OpenAI
    Protocol --> Gemini
    Protocol --> Ollama
    Protocol --> CLIPipe
    Protocol --> Runner
```

![Async Agent Gate Card States and Transition Lifecycle](images/16-async-agent-gate-states.png)

---

## Provider Architecture and Abstraction Layer

The engine abstracts all AI interactions behind asynchronous provider protocols in `agent/providers/base.py`:

- **`LLMProvider`:** Core completion (`stream_complete`), typed JSON schema generation (`generate_structured`), vector embeddings (`embed_batch`), and health probing (`health_probe`).
- **`ToolCallingProvider`:** Multi-turn tool-calling chat via `chat_turn(ChatTurnRequest) -> ChatTurnResponse`, carrying `ToolDefinition` schemas, structured `ChatToolCall` outputs, `num_ctx`, and multimodal `ChatImage` attachments (`image/png`, `image/jpeg`, `image/webp`, up to `8192x8192` px, `MAX_CHAT_IMAGES = 8`, `MAX_IMAGE_BASE64_CHARS = 2,800,000`).
- **`ToolProbingProvider`:** Single-turn streaming tool-call probe via `probe_tool_call(ToolCallRequest) -> ToolProbeResult` with early abort upon the first structured `EmittedToolCall` (`kanban-agent validate-tool-call`).

For `ollama` providers, `OllamaSettings` (`agent/providers/ollama.py`) enforces `model_allowlist` (`min_length=1`, matching the API's `>= 1` non-empty model requirement), `num_ctx` (`2048..262144`, default `65536`, fallback `KANBAN_OLLAMA_NUM_CTX`), `read_timeout_s` (`1.0..600.0`), and `allowed_ollama_cidrs` SSRF pinning (`resolve_and_pin` auto-populating loopback `127.0.0.0/8` and `::1/128` or host `/32` / `/128` CIDRs with `follow_redirects=False` and `trust_env=False`).

## Supported Runtimes

The platform provides first-class support for cloud, local air-gapped, CLI-piped, and distributed runner runtimes:

| Provider Key | Primary Use Cases | Streaming Support | Function / Tool Calling | Network Boundary |
| :--- | :--- | :---: | :---: | :--- |
| `gemini` | Large context specs, vision, reasoning | Yes | Yes (Native Function Calling) | `egress_llm_net` |
| `openai` | Complex planning, synthesis, code review | Yes | Yes (Native JSON Schema) | `egress_llm_net` |
| `ollama` | Air-gapped workstations, strict data privacy | Yes | Yes (Model dependent) | `data_net` / local |
| `cli_pipe` | Deterministic CI agents, bash-less execution | No (Batch) | Pipe JSON protocol | `sandbox_net` (nsjail) |
| `remote_runner` | Forensic code audits, Playwright test gates | Yes (WSS) | Streamable RPC | Dedicated mTLS |

---

## Execution Harnesses

Autonomous agents frequently need to inspect code, run validators, or check commit history. However, granting an LLM arbitrary bash or shell access introduces severe remote code execution (RCE) hazards.

```mermaid
sequenceDiagram
    autonumber
    participant Engine as AI Orchestrator
    participant Sandbox as nsjail Sandbox Runner
    participant Model as CLI Pipe (agy -p / codex -p)

    Engine->>Sandbox: Spawn isolated container (CLONE_NEWNET, read-only FS, 512MB RAM)
    Engine->>Sandbox: Pipe prompt.json over STDIN
    Sandbox->>Model: Execute deterministic harness without shell/bash
    Model->>Sandbox: Generate tool call / response JSON over STDOUT
    Sandbox-->>Engine: Structured JSON stream (Zero bash exposure)
    Engine->>Engine: Validate response against Pydantic schema
```

👍kanban resolves this with **Zero-Shell CLI Pipes**:
- Agents do not receive an interactive shell or bash process.
- Execution communicates strictly over standard input (`stdin`) and standard output (`stdout`) using structured JSON pipes.
- Commands run inside a sandboxed Linux jail (`nsjail` / `setpriv`):
  - Read-only root filesystem.
  - Network namespace disabled (`CLONE_NEWNET`).
  - Memory limit capped at 512 MB.
  - Execution time limited to 15 seconds.

```bash
# Example invocation of pipe harness:
cat prompt.json | agy -p --sandbox-jail > response.json
```

---

## AI Providers and Token Caps Studio

Workspace and server administrators manage LLM provider registrations, write-only API key custody, monthly token budgets, and zero-egress policies in the visual studio at `/admin/ai`.

```mermaid
flowchart TD
    subgraph AIStudio["AI Providers & Token Caps Architecture"]
        AdminUser["Administrator (AAL2)"] --> Reg["Register / Edit Provider"]
        Reg --> ProvidersList["Configured Providers - OpenAI (Cloud, priority 10), Gemini (Cloud, priority 20), Ollama (Local Air-Gap, priority 5)"]
        
        ProvidersList --> AirGapCheck{"Air-Gap Policy Active?"}
        AirGapCheck -->|Yes| BlockCloud["Cloud Providers Blocked - Only Local Zero-Egress Ollama Allowed"]
        AirGapCheck -->|No| AllowCloud["Dispatched by Priority Tier"]
        
        AllowCloud --> BudgetGate{"Monthly Token Budget Gate"}
        BlockCloud --> BudgetGate
        
        BudgetGate -->|Within Cap| Exec["Execute Completion / Tool Call"]
        BudgetGate -->|Cap Exceeded| Reject["429 Budget Exceeded - Alert Admin to Reset or Expand Cap"]
    end
```

![AI Providers Studio - Desktop Light](images/slice2-ai-studio-1440x900-light.png)

![AI Providers Studio - Desktop Dark](images/slice2-ai-studio-1440x900-dark.png)

![AI Providers Studio - Tablet Landscape](images/slice2-ai-studio-1024x768-tablet-landscape.png)

![AI Providers Studio - Tablet Portrait](images/slice2-ai-studio-768x1024-tablet-portrait.png)

![AI Providers Studio - Mobile Portrait](images/slice2-ai-studio-390x844-mobile-portrait.png)

### Key Provider Governance Features:
1. **Write-Only API Key Custody:** API keys are submitted over encrypted TLS, stored encrypted in the database using envelope encryption, and never echoed back to the browser. The editor drawer contains 0 password inputs (`input[type="password"]`), completely eliminating DOM password sniffing.
2. **Enterprise Air-Gap Mode:** When activated (`air_gap_mode: true`), all cloud egress to external AI services is blocked at the network layer. Only local, on-premise runtimes (such as Ollama) are authorized for completions. Cloud provider creation and update requests return HTTP 409 `AIR_GAP_EGRESS_DENIED`, while model probing and connection test endpoints return HTTP 200 OK with `{"ok": false, "error_code": "AIR_GAP_EGRESS_DENIED", ...}`.
3. **Monthly Token Budgets & Ledgers:** Each provider configuration enforces monthly input/output token caps with automated rollover and audit ledger accounting.

---

## Budget Caps

The Token Budget Modal (`AiBudgetModal.tsx`) provides granular control over organizational spending across each configured AI provider.

![Token Budget Modal - Unlimited Quota](images/slice2-ai-budget-modal-unlimited.png)

![Token Budget Modal - Hard AI Freeze](images/slice2-ai-budget-modal-freeze.png)

### Token Cap Policies:
- **Enforced Cap** (`cap-mode-enforce-btn`): Administrators define a monthly token quota (e.g. 1,000,000, 5,000,000, 25,000,000, or 100,000,000 tokens via quick presets). Once `tokens_used >= token_cap`, subsequent reservations fail closed with `BudgetExceeded`, and Sparkle FIM completions return status `budget`.
- **Hard AI Freeze** (`preset-budget-0-freeze-btn`): Setting `token_cap = 0` immediately halts all model queries and agent transition checks for that provider. It serves as an instant financial circuit breaker.
- **Unlimited Quota** (`cap-mode-unlimited-btn`): Sets the internal ceiling to `10_000_000_000` tokens, tracking ledger consumption without automated cutoffs.

---

## Sampling Parameters

Sampling and provider execution parameters calibrate model behavior across deterministic verification gates versus open-ended synthesis:

| Parameter | UI Control / Settings Key | Range / Allowed Values | Default | Purpose & Invariant |
| :--- | :--- | :--- | :--- | :--- |
| `temperature` | `provider-temperature-input` (`settings.temperature`) | `0.0` to `2.0` | `0.7` | Governs randomness. Use low values (`0.1` to `0.3`) for deterministic code generation, test gates, and QA verdicts. |
| `top_p` | `provider-top-p-input` (`settings.top_p`) | `0.0` to `1.0` | `1.0` | Nucleus sampling threshold pruning low-probability tokens from generation. |
| `max_tokens` | `provider-max-tokens-input` (`settings.max_tokens`) | `1` to `128000` | `4096` | Upper bound on generation tokens for completion and reasoning traces. |
| `num_ctx` | `provider-num-ctx-input` (`settings.num_ctx`, `ollama` only) | `2048` to `262144` (integer, `> max_tokens`) | `65536` | Total prompt, tool, and output context window requested from the Ollama provider; overridable via `KANBAN_OLLAMA_NUM_CTX` or `--num-ctx`. |
| `timeout_ms` / `cutoff_timeout_ms` | `provider-timeout-ms-input` (`settings.timeout_ms`, `settings.cutoff_timeout_ms`) | `1000` to `600000` ms | `30000` ms | Hard ceiling on provider HTTP requests (up to 10 minutes). |
| `model_allowlist` | `provider-models-input` | `>= 1` non-empty model IDs (API enforced) | Probed list | Permitted model identifiers; `OllamaSettings` and the provider API require at least 1 model. |
| `mtls_client_cert_pem` | `provider-mtls-cert-input` (`settings.mtls_client_cert_pem`) | PEM Certificate | Empty | Optional client certificate for mutual TLS provider connections. |

---

## Agent Definitions Studio

Administrators author and manage autonomous agent personas, tool permissions, and system prompt templates at `/admin/agents`.

```mermaid
flowchart LR
    subgraph AgentDefFlow["Agent Definition & Validation Lifecycle"]
        Def["Agent Definition - Name, Slug, Model, Prompt Template"] --> Scope["Tool Allowlist Scoping - Permitted MCP Tools (read_ticket, search_tickets, etc.)"]
        Scope --> Modal["Validation Modal (/admin/agents) - Simulate test prompt against agent schema"]
        Modal --> Verdict{"Validation Passes?"}
        Verdict -->|Yes| Active["Registered as Active Agent Principal"]
        Verdict -->|No| Fix["Report Schema / Prompt Errors for Correction"]
    end
```

![Agent Definitions Studio - Desktop Light](images/slice2-agent-studio-1440x900-light.png)

![Agent Definitions Studio - Desktop Dark](images/slice2-agent-studio-1440x900-dark.png)

![Agent Definitions Studio - Tablet Landscape](images/slice2-agent-studio-1024x768-tablet-landscape.png)

![Agent Definitions Studio - Tablet Portrait](images/slice2-agent-studio-768x1024-tablet-portrait.png)

![Agent Definitions Studio - Mobile Portrait](images/slice2-agent-studio-390x844-mobile-portrait.png)

![Agent Definitions Studio Overview](images/44-admin-agent-definitions.png)

### Definition Capabilities:
- **Workspace & Project APIs:** Registered via `POST /api/v1/workspaces/{ws}/agent-definitions` (or `/api/v1/admin/agent-definitions`) and validated via `POST /api/v1/agent-definitions/{agent}:validate` (or `/api/v1/admin/agent-definitions/{agent}:validate`).
- **Role and Model Mapping:** Bind specific personas (such as `reality-checker`, `security-auditor`, `code-reviewer`) to optimal models. When `system_instructions_md` is empty (or `reality_checker` is enabled), `InAppSdkHarness` automatically prepends `load_reality_checker_guidance()` for clean-room, evidence-based verification.
- **Harness Selection:** Select `in_app_sdk` (in-process LLM calling), `cli_pipe` (sandboxed zero-shell command pipe), or `remote_runner` (distributed mTLS build worker).
- **Tool Allowlist Scoping:** Strictly restrict which MCP tools each agent principal can invoke, enforcing least privilege (`search_tickets`, `read_ticket`, `search_knowledge`, `read_doc`).
- **Interactive Validation Modal:** Test and validate agent definitions before deploying them to live project workflows.

![Agent Validation Modal](images/60-agent-validation-modal.png)

![Agent Validation Modal - Forensic Trace](images/slice2-agent-validation-modal-trace.png)

---

## Repository Access

When configuring autonomous agents in `AgentDefinitionEditorDrawer.tsx`, administrators select the repository access mode granted to the agent during execution:

| Mode | Allowed Values | Default | Operational & Security Boundary |
| :--- | :--- | :--- | :--- |
| `none` | Zero filesystem access | `none` | Agent operates purely on ticket metadata, comments, and in-app documents without cloning or mounting code. |
| `ro_vfs_mount` | Read-Only VFS Mount | None | Mounts the Git repository strictly read-only within the execution container (`CLONE_NEWNS`). Ideal for forensic QA and static code review. |
| `bare_git_tools` | Bare Git Read-Only Tools | None | Executes read-only `git --git-dir=<mirror_path>` inspection tools (`repo_tree`, `repo_read_file`, `repo_view_image`, `repo_grep`, `repo_git_log`, `repo_git_diff`) directly against the persisted bare mirror under `KANBAN_REPO_MIRROR_DIR` (`/var/lib/kanban/data/git-mirrors/<workspace_id>/<binding_id>.git`) at `repo_context.head_commit`. |

---

## Remote Runners

For heavy build verification, sandbox test execution, and isolated code review, 👍kanban deploys distributed **Remote Runners** managed through `/admin/agent-runners`.

```mermaid
sequenceDiagram
    autonumber
    participant Admin as Admin
    participant Studio as Runner Studio (/admin/agent-runners)
    participant Server as 👍kanban Orchestrator
    participant Daemon as Remote Runner Daemon

    Admin->>Studio: Click "+ Mint Runner Token"
    Studio->>Server: Generate single-use enrollment token (Max 15 min TTL)
    Server-->>Studio: Return copyable CLI enrollment snippet
    Admin->>Daemon: Execute enrollment on runner host
    Daemon->>Server: Connect to dedicated mTLS port :8444 with PoP handshake
    Server->>Server: Verify token & bind X.509 client certificate
    Server-->>Daemon: Channel verified: Runner enters "ONLINE"
    Daemon->>Server: Heartbeat ping every 15s over :8444 (CPU, RAM, active jobs)
```

![Remote Runners Studio - Desktop Light](images/slice2-runner-studio-1440x900-light.png)

![Remote Runners Studio - Desktop Dark](images/slice2-runner-studio-1440x900-dark.png)

![Remote Runners Studio - Tablet Landscape](images/slice2-runner-studio-1024x768-tablet-landscape.png)

![Remote Runners Studio - Tablet Portrait](images/slice2-runner-studio-768x1024-tablet-portrait.png)

![Remote Runners Studio - Mobile Portrait](images/slice2-runner-studio-390x844-mobile-portrait.png)

![Agent Runner Studio Overview](images/45-admin-runner-studio.png)

![Runner Mint Token Modal](images/61-runner-mint-token-modal.png)

![Runner Mint Token Modal - Masked](images/slice2-runner-mint-token-modal.png)

### Runner Infrastructure and Protocol Security

- **Dedicated Port :8444 and Proof-of-Possession Handshake:** Distributed runners connect exclusively over dedicated mutual TLS port `:8444`. Port `:8444` rejects standard HTTP requests and unauthenticated TLS handshakes, demanding a valid X.509 client certificate verified via a cryptographic Proof-of-Possession (PoP) challenge format: `kb-runner-pop-v1:{runner_id}:{nonce}:{cert_sha256}`.
- **Single-Use Enrollment Token (Max 15-Minute TTL):** When an administrator clicks `+ Mint Runner Token` in `/admin/agent-runners` (requiring AAL2 step-up authentication), the orchestrator mints an ephemeral enrollment token valid for at most 15 minutes (900 seconds). Upon first enrollment or expiration, the token is permanently invalidated.
- **Unprivileged Non-Root Daemon Execution:** The daemon runs as a standard unprivileged user. Generated key material enforces strict POSIX file permissions:
  - State directory: `0o700` (`drwx------`)
  - Private key (`client.key`): `0o600` (`-rw-------`)
  - CA certificate (`ca.pem`): `0o600` (`-rw-------`)
  - Client certificate (`client.crt`): `0o644` (`-rw-r--r--`)
- **CLI Enrollment Syntax:** The studio generates an exact command to enroll the host daemon:
  ```bash
  echo "$TOKEN" | uv run kanban-agent-runner enroll \
    --server-url https://kanban.example.com \
    --token-stdin \
    --pool default
  ```
- **Hardware-Bound Certificate Rotation Guidance:** Runner client certificates are hardware-bound to the host and cannot be renewed in place. To rotate a certificate or decommission a host:
  - Revoke the existing runner in `/admin/agent-runners` via `POST /api/v1/admin/agent-runners/{id}:revoke`.
  - Mint a fresh single-use enrollment token (15-minute TTL).
  - Re-enroll the runner daemon using the CLI command above.
- **Private Ingress Isolation:** All daemon polling, task dispatch, and execution telemetry endpoints are strictly segregated from public edge networks.

---

## Agent Revocation and Security Controls

When an agent session exhibits anomalous activity or a credential leak is detected, administrators can invoke an instant Kill Switch across all surfaces:

![Agent Kill Switch and Immediate Session Revocation](images/18-agent-kill-switch.png)

---

## Testable AI: Pluggable Fixtures and CLI Validation

AI agent workflows can be notoriously difficult to test deterministically in CI pipelines due to model drift, token costs, and rate limits. 👍kanban enforces **100% Deterministic AI Testing**:

### Pluggable AI Response Fixtures
In test suites, providers are swapped with `FixtureLLMProvider` and `FixtureCLIRunner`:
- Replays recorded, deterministic JSON responses without making network calls.
- Simulates network timeouts, rate limit errors (`429`), and malformed responses to verify system resilience.

### Local Agent CLI Diagnostics
Engineers can validate tool calling and transition helpers locally via `kanban-agent`:

```bash
# Probe single-turn streaming tool calling against a provider or HTTP cassette
kanban-agent validate-tool-call \
  --provider ollama \
  --base-url http://127.0.0.1:11434 \
  --model qwen2.5-coder:7b \
  --num-ctx 65536 \
  --http-cassette tests/fixtures/ai/tool_probe.yaml

# Validate a transition helper against a ticket fixture (or record an HTTP cassette)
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

Key CLI flags supported across `validate-tool-call` and `validate-transition`:
- `--provider`: `fixture`, `ollama`, `gemini`, `openai` (plus `router` and `cli_pipe` on `validate-tool-call`).
- `--base-url`: Provider base endpoint URL (e.g. `http://127.0.0.1:11434`).
- `--model`: Target model identifier overriding `agent_config.model_id`.
- `--num-ctx`: Ollama context window size (`2048` to `262144`, default `65536`).
- `--http-cassette`: Replay recorded HTTP wire exchanges offline via `CassetteTransport`.
- `--record-http-cassette` (`validate-transition`): Record scrubbed live HTTP exchanges via `RecordingTransport` for deterministic CI regression tests.

---

## Multi-Provider Benchmark Cutoff Timeout Guide

Every AI provider configuration, workflow hook, project default, and agent definition exposes a configurable cutoff timeout (`timeout_ms`, `1000` to `600000` ms, up to 10 minutes). At runtime, `resolve_effective_gate_timeout_ms` (`kanban/workflows/gate_types.py`) resolves precedence strictly as `hook -> project -> agent -> 60,000 ms` (clamped to `[1000, 600000]` ms), and `GateWorkerRunner` caps that effective budget by `provider.settings.timeout_ms` (`min(provider.settings.timeout_ms, resolved_gate_timeout_ms)`). When an upstream model exceeds the effective cutoff, the worker raises `GATE_TIMEOUT` (`decision="timed_out"`, `outcome_kind="timeout"`, `system_error=False`, posting a `🛑🤖 Gate` timeout header while leaving `rework_rejection_streak` unchanged; non-timeout harness/infrastructure errors record `system_error=True` with a `⚠️🤖 Gate` warning) and **fails closed**, leaving the ticket in its source state with zero hung workers.

### Live Full-Stack In-Transition Benchmark Matrix (In Progress -> Done)

Measured end-to-end against `kanban-liveqa-2` (embedded PostgreSQL 16 + `FORCE ROW LEVEL SECURITY`) using `StrictVerdictSchema` (`kb-transition-verdict/v1`) on a Positive software ticket (`KAN-1`) and a Negative impossible/unverified ticket (`KAN-2: "Build a rocket ship and serve ice cream on Saturn"`):

| Runtime & Model | Cutoff (`timeout_ms`) | Positive (`KAN-1`) | Positive Latency | Negative (`KAN-2`) | Negative Latency | Operational Guidance |
| :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| **Google Gemini** (`gemini-2.5-flash-lite`) | `20000` | `approve` (`Done`) | `3,215 ms` | `reject` (`In Progress`) | `1,594 ms` | Fastest overall cloud model with strict schema compliance and `v1beta` AI Studio routing. |
| **OpenAI Cloud** (`gpt-4o-mini`) | `20000` | `approve` (`Done`) | `3,846 ms` | `reject` (`In Progress`) | `2,224 ms` | Fast cloud fallback with strict JSON schema adherence. |
| **Local Ollama Supercomputer** (`gemma4:e2b`) | `25000` | `approve` (`Done`) | `19,892 ms` | `reject` (`In Progress`) | `5,213 ms` | Strong air-gapped 2B edge choice; `20000`-`25000 ms` cutoff recommended. |
| **Local Ollama GPU/CPU** (`gemma3:4b`) | `20000` / `35000` | `timed_out` (20s) / `approve` (35s) | `20,929 ms` / `31,431 ms` | `reject` (`In Progress`) | `16,630 ms` | If VRAM is shared with another pinned model (CPU fallback), set `timeout_ms >= 35000`. |
| **Local Ollama GPU/CPU** (`granite3.3:2b`) | `20000` | `timed_out` (fail-closed) | `20,321 ms` | `reject` (`In Progress`) | `12,691 ms` | Warm-keep or `25000 ms` cutoff avoids cold-load timeout on long prompts. |
| **Local Ollama Reasoning** (`nemotron-3-super:latest`) | `5000` (Strict) | N/A | N/A | `GATE_TIMEOUT` (fail-closed) | `6,023 ms` | Validates hard 5s cutoff protection with clean fail-closed veto. |
| **Local Ollama Reasoning** (`nemotron-3-super:latest`) | `45000` (Extended) | `approve` (`Done`) | `31,940 ms` | `reject` (`In Progress`) | `26,502 ms` | Heavy reasoning models (`<think>` tags stripped) should use `45000`-`60000 ms`. |

### Choosing a Cutoff Timeout
- **Fast Cloud Models** (`gpt-4o-mini`, `gemini-2.5-flash-lite`): `15000` to `20000` ms.
- **Local 2B-4B Edge Models** (`gemma4:e2b`, `gemma3:4b`, `granite3.3:2b`): `25000` to `35000` ms (covers occasional model reload or shared VRAM).
- **Heavy Reasoning Models** (`nemotron-3-super:latest`, `deepseek-r1`): `45000` to `60000` ms, or pair with a strict `5000`-`10000` ms cutoff on latency-sensitive columns so stuck calls fail closed immediately.

---

## Step-by-Step Operational Guides

### Guide A: Configuring Gemini, OpenAI and Air-Gapped Ollama Providers
1. Open the AI Providers Studio at `/admin/ai` (or workspace settings at `/workspaces/{ws}/settings`).
2. Click `+ Register Provider` (`register-provider-btn`) to open the `AiProviderEditorDrawer`.
3. Choose the provider preset or set `provider_kind`: for Google Gemini, click `Gemini` preset (`preset-gemini-btn`), enter display name `Google Gemini Workspace`, base URL `https://generativelanguage.googleapis.com`, paste API key, click `Probe Models` (`probe-models-btn`) to populate the model list (`gemini-2.5-flash`, `gemini-2.5-pro`), and set timeout ceiling (`15000` to `20000` ms). For OpenAI / Compatible, click `OpenAI` preset (`preset-openai-btn`), enter display name, base URL `https://api.openai.com/v1`, paste API key, and probe or select models (`gpt-4o`, `gpt-4o-mini`). For Local Ollama, click `Ollama` preset (`preset-ollama-btn`), enter display name `Local Ollama Runtime`, base URL `http://127.0.0.1:11434`, residency tier `local_only`, and click `Probe Models` to discover locally hosted models (`llama3.2:latest`, `qwen2.5-coder:latest`). API key is optional for local runtimes.
4. Expand `Advanced Settings` (`advanced-settings-details`) to adjust temperature (default `0.7`), top-p (default `1.0`), max tokens (default `4096`), `Context Window (num_ctx)` (`2048` to `262144`, default `65536`, rendered for `ollama` only), and optional mTLS client certificates.
5. Click `Register Provider` (`save-provider-btn` in create mode, or `Save Provider` when editing existing configs).
6. Reorder failover priority stack using drag handles or Up/Down buttons (`move-up-btn-{id}`, `move-down-btn-{id}`). The system attempts providers in priority order, falling back cleanly on timeouts or HTTP 5xx errors.
7. To enforce zero cloud egress, navigate to Workspace Settings and enable `air_gap_mode = true`. Outbound cloud connections and provider create/update attempts for `openai` and `gemini` are rejected with HTTP 409 `AIR_GAP_EGRESS_DENIED` (model probing and connection tests return HTTP 200 with `{"ok": false, "error_code": "AIR_GAP_EGRESS_DENIED", ...}`), while local zero-egress Ollama queries continue without interruption.

### Guide B: Setting Monthly Token Caps and Budget Halting
1. In `/admin/ai`, locate the target provider card and click `Token Budget` (`manage-budget-btn-{id}`) to open the `AiBudgetModal`.
2. Select the budget mode: choose Enforce Token Cap (`cap-mode-enforce-btn`) with monthly period and an integer token allowance or preset (`1M`, `5M`, `25M`, `100M`); choose Unlimited Quota (No Cap) (`cap-mode-unlimited-btn`) for an internal cap of `10_000_000_000` tokens; or choose 0 (Freeze) (`preset-budget-0-freeze-btn`) to set monthly cap to `0`, immediately blocking all completion and agent transition requests with `BudgetExceeded` (Sparkle FIM completions return status `budget`).
3. Click `Save Token Cap` (`save-budget-btn`).
4. The studio displays real-time progress bars indicating token consumption against the configured ceiling.

### Guide C: Managing Workspace and Project Autonomous Agents
1. Navigate to Agent Definitions Studio at `/admin/agents` (or project settings `/projects/{proj}/settings/agents`).
2. Click `+ Register Agent` (`register-agent-btn`) to open the `AgentDefinitionEditorDrawer`.
3. Fill in agent metadata including slug (lowercase alphanumeric string with hyphens, e.g. `reality-checker`, `security-auditor`), display name, and harness kind (`in_app_sdk`, `cli_pipe`, or `remote_runner`).
4. Configure harness specifics: for `in_app_sdk`, select `provider_kind` (`gemini`, `openai`, `ollama`) and `model_id`; for `cli_pipe`, select pre-approved binary (`agy` or `codex`) and CLI args (`["-p"]`); for `remote_runner`, select target pool slug (`default`).
5. Select `repo_access_mode` (`none`, `ro_vfs_mount`, `bare_git_tools`) and check allowed MCP tools (`search_tickets`, `read_ticket`, `search_knowledge`, `read_doc`).
6. Enter System Instructions in Markdown directing agent persona and verification rules.
7. Set timeout (`timeout_ms`, default 60000ms, up to 600000ms / 10m).
8. Click `Save Agent` (`save-agent-btn`).
9. Click `Test Validation` (`validate-agent-btn-{id}`, calling `POST /api/v1/agent-definitions/{agent}:validate`) to open the `AgentValidationModal`. The system executes a non-destructive test trace and renders a 4-section report (`=== 1. RENDERED CONTEXT ===`, `=== 2. TOOL TRACE ===`, `=== 3. LATENCY & TOKENS ===`, `=== 4. SCHEMA & POLICY STATUS ===`).

### Guide D: Enrolling Non-Root mTLS Runners
1. Navigate to Remote Runners Studio at `/admin/agent-runners`.
2. Click `+ Mint Enrollment Token` (`open-mint-modal-btn`) to open the `MintEnrollmentTokenModal`.
3. Select pool slug (`default`) and token TTL (e.g. 600s, max 900s / 15 minutes), then click `Generate Single-Use Token` (`submit-mint-token-btn`).
4. Copy the generated enrollment CLI snippet: `echo "$TOKEN" | uv run kanban-agent-runner enroll --server-url https://kanban.example.com --token-stdin --pool default`.
5. On the runner host, execute the enrollment command as a standard non-root user. The runner daemon generates an EC P-256 private key and CSR (`CN=worker.internal.test`), posts the CSR to `/api/v1/agent-runners/enroll` with the single-use token, receives the signed client certificate (`O=👍kanban Remote Runner Node`), and persists state under strict POSIX file permissions: state directory `0o700` (`drwx------`), `client.key` `0o600`, `ca.pem` `0o600`, and `client.crt` `0o644`.
6. Start the daemon with `uv run kanban-agent-runner run` (auto-detects runner config) or `uv run kanban-agent-runner run --config ~/.local/state/kanban-runner/runner.toml`.
7. The runner connects to dedicated mTLS port `:8444` (or WebSocket `/api/v1/agent-runners/ws`), solves the cryptographic Proof-of-Possession challenge `kb-runner-pop-v1:{runner_id}:{nonce}:{cert_sha256}`, and enters `online` state.
8. To revoke a runner, click `1-Click Revoke (AAL2)` (`POST /api/v1/admin/agent-runners/{id}:revoke`). Reconnection attempts with the revoked certificate are immediately rejected with HTTP 403 Forbidden.

The canonical multi-line enrollment snippet is formatted as:
```bash
echo "$TOKEN" | uv run kanban-agent-runner enroll \
  --server-url https://kanban.example.com \
  --token-stdin \
  --pool default
```

### Guide E: Using the Local-Folder /llms.txt Onboarding Prompt
1. Locate the Agent Onboarding Prompt card at `/docs`, `/about`, or `/settings/mcp`.
2. Copy the standardized onboarding prompt: `Read https://kanban.example.com/llms.txt, learn 👍kanban's ticket workflow, interview me on Execution Mode (Single-Thread, Teamwork, or Swarm), Model/Quota Strategy (Quota-Sipping Flash 3.8, Hybrid, or Unconstrained Sol MAX / Claude Ultra), and QA Rigor, and save my preferences strictly to the local project folder (.agents/skills/ and AGENTS.md) - do NOT modify global home/system directories (~/.claude, ~/.codex, ~/.gemini, ~/.agents) unless I explicitly request global installation.`
3. Paste the prompt into your coding assistant (Claude Code, OpenAI Codex, Gemini CLI / Antigravity).
4. The assistant fetches `https://kanban.example.com/llms.txt` and discovers skills (`kanban-workflow-setup`, `kanban-ticket`, `kanban-agent-manager`, `reality-checker`).
5. Complete the interactive interview. The assistant configures local instructions in `.agents/skills/` and persists user preferences via `PATCH /api/v1/users/me/preferences` (`agent_onboarding_prefs`).

![Agent Onboarding Prompt Card - Desktop Light](images/slice2-onboarding-1440x900-light.png)

![Agent Onboarding Prompt Card - Desktop Dark](images/slice2-onboarding-1440x900-dark.png)

The complete verbatim prompt text for local clipboard copying:
```text
Read https://kanban.example.com/llms.txt, learn 👍kanban's ticket workflow, interview me on Execution Mode (Single-Thread, Teamwork, or Swarm), Model/Quota Strategy (Quota-Sipping Flash 3.8, Hybrid, or Unconstrained Sol MAX / Claude Ultra), and QA Rigor, and save my preferences strictly to the local project folder (.agents/skills/ and AGENTS.md) - do NOT modify global home/system directories (~/.claude, ~/.codex, ~/.gemini, ~/.agents) unless I explicitly request global installation.
```
