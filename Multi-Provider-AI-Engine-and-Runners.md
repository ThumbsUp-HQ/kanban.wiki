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
    Studio->>Server: Generate ephemeral enrollment token & mTLS cert
    Server-->>Studio: Return copyable docker/cli run snippet
    Admin->>Daemon: Launch daemon with enrollment token
    Daemon->>Server: Establish mTLS WebSocket handshake
    Server->>Server: Verify cryptographic certificate fingerprint
    Server-->>Daemon: Channel verified: Runner enters "ONLINE"
    Daemon->>Server: Heartbeat ping every 15s (CPU, RAM, active jobs)
```

![Agent Runner Studio Overview](images/45-admin-runner-studio.png)

![Runner Mint Token Modal](images/61-runner-mint-token-modal.png)

### Runner Infrastructure:
- **mTLS Mutual Authentication:** Cryptographic X.509 mutual TLS guarantees that only authorized worker nodes connect to the orchestrator.
- **Copyable Enrollment Snippets:** One-click copyable `docker run` and CLI commands for instant daemon deployment on build hosts.
- **Heartbeat Monitoring:** Real-time visibility into runner health, active execution count, CPU load, and container status.

---

## Agent Revocation and Security Controls

When an agent session exhibits anomalous activity or a credential leak is detected, administrators can invoke an instant Kill Switch across all surfaces:

![Agent Kill Switch and Immediate Session Revocation](images/18-agent-kill-switch.png)

---

## Remote mTLS Repository Runners

For long-running verification tasks (e.g. compiling large C++ or Rust binaries, running full end-to-end Playwright suites), tasks are dispatched to external **mTLS Runners**:
- **Mutual TLS Authentication (mTLS):** Both the 👍kanban server and the runner verify cryptographic X.509 certificates.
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

<a id="remote-runners"></a>
<a id="repository-access"></a>
