# [Guide] Multi-Provider AI Engine, Execution Harnesses, and Runners

## Overview

Unlike commercial SaaS ticketing platforms that hardcode proprietary cloud models behind expensive monthly add-ons, 👍kanban features an open, multi-provider **AI Orchestration Engine** (`agent/`). Organizations can leverage cloud AI providers, local open-source models, or zero-shell isolated command-line pipes without changing application code.

Supported provider ecosystems:
- **Cloud LLMs:** OpenAI (GPT-4o, o3-mini), Google Gemini (Gemini 2.5 Flash/Pro), and OpenAI-compatible gateways.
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
        OpenAI["OpenAI Provider<br/>GPT-4o, o3-mini, compatible gateways"]
        Gemini["Google Gemini Provider<br/>Gemini 2.5 Flash / Pro (native tools)"]
        Ollama["Local Ollama Provider<br/>Llama 3, DeepSeek-R1, Qwen 2.5"]
        CLIPipe["Zero-Shell CLI Pipe<br/>agy -p / codex -p in nsjail"]
        Runner["Remote mTLS Runner<br/>Encrypted WSS, read-only repo"]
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

The engine abstracts all AI interactions behind a clean, asynchronous provider protocol (`agent/providers/base.py`):

```python
class LLMProvider(ABC):
    @abstractmethod
    async def complete(self, prompt: str, system: str | None = None, **kwargs) -> CompletionResult:
        """Execute a text completion or FIM generation."""

    @abstractmethod
    async def chat(self, messages: list[ChatMessage], **kwargs) -> ChatResult:
        """Execute a multi-turn conversation with tool calling."""

    @abstractmethod
    async def embed(self, texts: list[str]) -> list[list[float]]:
        """Generate vector embeddings for semantic search."""
```

<a id="supported-runtimes"></a>
### Supported Providers Matrix

| Provider Key | Primary Use Cases | Streaming Support | Function / Tool Calling | Network Boundary |
| :--- | :--- | :---: | :---: | :--- |
| **`openai`** | Complex planning, synthesis | Yes | Yes (Native JSON Schema) | `egress_llm_net` |
| **`gemini`** | Large context specs, vision | Yes | Yes (Native Function Calling) | `egress_llm_net` |
| **`ollama`** | Air-gapped workstations, privacy | Yes | Yes (Model dependent) | `data_net` / local |
| **`cli_pipe`** | Deterministic CI agents, bash-less | No (Batch) | Pipe JSON protocol | `sandbox_net` (nsjail) |
| **`remote_runner`** | Forensic code audits, test gates | Yes (WSS) | Streamable RPC | Dedicated mTLS |

---

<a id="execution-harnesses"></a>
## Zero-Shell CLI Pipe Harnesses (`agy -p` / `codex -p`)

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

Autonomous agents frequently need to inspect code, run validators, or check commit history. However, granting an LLM arbitrary bash or shell access introduces severe remote code execution (RCE) hazards.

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

## AI Providers and Token Caps Studio (`/admin/ai`)

Workspace and server administrators manage LLM provider registrations, write-only API key custody, monthly token budgets, and zero-egress policies in the visual studio at `/admin/ai`.

```mermaid
flowchart TD
    subgraph AIStudio["AI Providers & Token Caps Architecture"]
        AdminUser["Administrator (AAL2)"] --> Reg["Register / Edit Provider"]
        Reg --> ProvidersList["Configured Providers<br/>- OpenAI (Cloud, priority 10)<br/>- Gemini (Cloud, priority 20)<br/>- Ollama (Local Air-Gap, priority 5)"]
        
        ProvidersList --> AirGapCheck{"Air-Gap Policy Active?"}
        AirGapCheck -->|Yes| BlockCloud["Cloud Providers Blocked<br/>Only Local Zero-Egress Ollama Allowed"]
        AirGapCheck -->|No| AllowCloud["Dispatched by Priority Tier"]
        
        AllowCloud --> BudgetGate{"Monthly Token Budget Gate"}
        BlockCloud --> BudgetGate
        
        BudgetGate -->|Within Cap| Exec["Execute Completion / Tool Call"]
        BudgetGate -->|Cap Exceeded| Reject["429 Budget Exceeded<br/>Alert Admin to Reset or Expand Cap"]
    end
```

![AI Providers and Token Caps Studio](images/43-admin-ai-studio-providers.png)

### Key Provider Governance Features:
1. **Write-Only API Key Custody:** API keys are submitted over encrypted TLS, stored encrypted in the database, and never echoed back to the browser.
2. **Enterprise Air-Gap Mode:** When activated, all cloud egress to external AI services is blocked at the network layer. Only local, on-premise runtimes (such as Ollama) are authorized for completions.
3. **Monthly Token Budgets & Ledgers:** Each provider configuration enforces monthly input/output token caps with automated rollover and audit ledger accounting.

---

## Agent Definitions Studio (`/admin/agents`)

Administrators define and customize autonomous agent personas, tool permissions, and system prompt templates at `/admin/agents`.

```mermaid
flowchart LR
    subgraph AgentDefFlow["Agent Definition & Validation Lifecycle"]
        Def["Agent Definition<br/>Name, Slug, Model, Prompt Template"] --> Scope["Tool Allowlist Scoping<br/>Permitted MCP Tools (read_ticket, add_comment, etc.)"]
        Scope --> Modal["Validation Modal (/admin/agents)<br/>Simulate test prompt against agent schema"]
        Modal --> Verdict{"Validation Passes?"}
        Verdict -->|Yes| Active["Registered as Active Agent Principal"]
        Verdict -->|No| Fix["Report Schema / Prompt Errors for Correction"]
    end
```

![Agent Definitions Studio Overview](images/44-admin-agent-definitions.png)

![Agent Validation Modal](images/60-agent-validation-modal.png)

### Definition Capabilities:
- **Role and Model Mapping:** Bind specific personas (e.g. `reality-checker`, `security-auditor`, `code-reviewer`) to optimal models (Gemini 2.5 Flash, GPT-4o, DeepSeek-R1).
- **Tool Allowlist Scoping:** Strictly restrict which MCP tools each agent principal can invoke, enforcing least privilege.
- **Interactive Validation Modal:** Test and validate agent definitions before deploying them to live project workflows.

---

## Agent Runners Studio and Distributed mTLS Daemon (`/admin/agent-runners`)

For heavy build verification, sandbox test execution, and isolated code review, 👍kanban deploys distributed **Agent Runners** managed through `/admin/agent-runners`.

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Server Administrator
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

![Agent Runner Studio Overview](images/45-admin-runner-studio.png)

![Runner Mint Token Modal](images/61-runner-mint-token-modal.png)

### Runner Infrastructure and Protocol Security

- **Dedicated Port `:8444` and Proof-of-Possession Handshake:** Distributed runners connect exclusively over dedicated mutual TLS port `:8444`. Port `:8444` rejects standard HTTP requests and unauthenticated TLS handshakes, demanding a valid X.509 client certificate verified via a cryptographic Proof-of-Possession (PoP) challenge.
- **Single-Use Enrollment Token (Max 15-Minute TTL):** When an administrator clicks `+ Mint Runner Token` in `/admin/agent-runners` (requiring AAL2 step-up authentication), the orchestrator mints an ephemeral enrollment token valid for at most 15 minutes (900 seconds). Upon first enrollment or expiration, the token is permanently invalidated.
- **CLI Enrollment Syntax:** The studio generates an exact command to enroll the host daemon:
  ```bash
  echo "${ENROLLMENT_TOKEN}" | uv run kanban-agent-runner enroll \
    --server-url https://kanban.example.com \
    --token-stdin \
    --pool default
  ```
- **Hardware-Bound Certificate Rotation Guidance:** Runner client certificates are hardware-bound to the host and cannot be renewed in place. To rotate a certificate or decommission a host:
  1. Revoke the existing runner in `/admin/agent-runners` (AAL2 challenge confirmed).
  2. Mint a fresh enrollment token (15-minute TTL).
  3. Re-enroll the runner daemon using the CLI command above.
- **Private `/internal/v1/mcp/*` Runner Ingress Isolation:** All daemon polling, task dispatch, and execution telemetry endpoints (`/internal/v1/mcp/*`) are strictly segregated from public edge networks. They are reachable only over the internal container network via authenticated mTLS.

---

## Agent Revocation and Security Controls

When an agent session exhibits anomalous activity or a credential leak is detected, administrators can invoke an instant Kill Switch across all surfaces:

![Agent Kill Switch and Immediate Session Revocation](images/18-agent-kill-switch.png)

---

## Remote mTLS Repository Runners

For long-running verification tasks (e.g. compiling large C++ or Rust binaries, running full end-to-end Playwright suites), tasks are dispatched to external **mTLS Runners**:
- **Mutual TLS Authentication (mTLS):** Both the 👍kanban server and the runner verify cryptographic X.509 certificates over dedicated port `:8444`.
- **WebSocket Streaming:** Real-time log output and build artifacts stream back over encrypted WebSocket channels.
- **Read-Only Volume Mounting:** The repository is mounted read-only to prevent unauthorized code mutations on the build host.

---

## Testable AI: Pluggable Fixtures and CLI Validation

AI agent workflows can be notoriously difficult to test deterministically in CI pipelines due to model drift, token costs, and rate limits. 👍kanban enforces **100% Deterministic AI Testing**:

### Pluggable AI Response Fixtures
In test suites, providers are swapped with `FixtureLLMProvider` and `FixtureCLIRunner`:
- Replays recorded, deterministic JSON responses without making network calls.
- Simulates network timeouts, rate limit errors (`429`), and malformed responses to verify system resilience.

### Local Agent CLI Diagnostics
Engineers can validate transition helpers and AI workflows locally via the command line:

```bash
# Validate a transition helper against a ticket fixture
kanban-agent validate-transition \
  --ticket-file test_ticket.json \
  --from-state in_progress \
  --to-state done \
  --dry-run
```

---

## Multi-Provider Benchmark & Cutoff Timeout Guide

Every AI provider configuration and agent definition exposes a configurable hard cutoff timeout (`timeout_ms`, `1000` to `300000` ms). At runtime, `GateWorkerRunner` enforces `cutoff_ms = min(provider.timeout_ms, agent.timeout_ms)`. When an upstream model exceeds `cutoff_ms`, the worker raises `GATE_TIMEOUT` and **fails closed**, leaving the ticket in its source state with zero hung workers.

### Live Full-Stack In-Transition Benchmark Matrix (`In Progress -> Done`)

Measured end-to-end against `kanban-liveqa-2` (embedded PostgreSQL 16 + `FORCE ROW LEVEL SECURITY`) using `StrictVerdictSchema` (`kb-transition-verdict/v1`) on a Positive software ticket (`KAN-1`) and a Negative impossible/unverified ticket (`KAN-2: "Build a rocket ship and serve ice cream on Saturn"`):

| Runtime & Model | Cutoff (`timeout_ms`) | Positive (`KAN-1`) | Positive Latency | Negative (`KAN-2`) | Negative Latency | Operational Guidance |
| :--- | :---: | :--- | :---: | :--- | :---: | :--- |
| **Google Gemini** (`gemini-2.5-flash-lite`) | `20000` | `approve` (`Done`) | `3,215 ms` | `reject` (`In Progress`) | `1,594 ms` | Fastest overall cloud model with strict schema compliance and `v1beta` AI Studio routing. |
| **OpenAI Cloud** (`gpt-4o-mini`) | `20000` | `approve` (`Done`) | `3,846 ms` | `reject` (`In Progress`) | `2,224 ms` | Fast cloud fallback with strict JSON schema adherence. |
| **Local Ollama Supercomputer** (`gemma4:e2b`) | `25000` | `approve` (`Done`) | `19,892 ms` | `reject` (`In Progress`) | `5,213 ms` | Strong air-gapped 2B edge choice; `20000`-`25000 ms` cutoff recommended. |
| **Local Ollama GPU/CPU** (`gemma3:4b`) | `20000` / `35000` | `timed_out` (20s) / `approve` (35s) | `20,929 ms` / `31,431 ms` | `reject` (`In Progress`) | `16,630 ms` | If VRAM is shared with another pinned model (CPU fallback), set `timeout_ms >= 35000`. |
| **Local Ollama GPU/CPU** (`granite3.3:2b`) | `20000` | `timed_out` (fail-closed) | `20,321 ms` | `reject` (`In Progress`) | `12,691 ms` | Warm-keep or `25000 ms` cutoff avoids cold-load timeout on long prompts. |
| **Local Ollama Reasoning** (`nemotron-3-super:latest`) | `5000` (Strict) | N/A | N/A | `GATE_TIMEOUT` (fail-closed) | `6,023 ms` | Validates hard 5s cutoff protection with clean fail-closed veto. |
| **Local Ollama Reasoning** (`nemotron-3-super:latest`) | `45000` (Extended) | `approve` (`Done`) | `31,940 ms` | `reject` (`In Progress`) | `26,502 ms` | Heavy reasoning models (`<think>` tags stripped) should use `45000`-`60000 ms`. |

### Choosing a Cutoff Timeout
- **Fast Cloud Models (`gpt-4o-mini`, `gemini-2.5-flash-lite`):** `15000` to `20000` ms.
- **Local 2B-4B Edge Models (`gemma4:e2b`, `gemma3:4b`, `granite3.3:2b`):** `25000` to `35000` ms (covers occasional model reload or shared VRAM).
- **Heavy Reasoning Models (`nemotron-3-super:latest`, `deepseek-r1`):** `45000` to `60000` ms, or pair with a strict `5000`-`10000` ms cutoff on latency-sensitive columns so stuck calls fail closed immediately.

<a id="remote-runners"></a>
<a id="repository-access"></a>
