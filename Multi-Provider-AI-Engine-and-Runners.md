# Multi-Provider AI Engine, Execution Harnesses, and Runners

## Overview

Unlike commercial SaaS ticketing platforms that hardcode proprietary cloud models behind expensive monthly add-ons, 👍kanban features an open, multi-provider **AI Orchestration Engine** (`agent/`). Organizations can leverage cloud AI providers, local open-source models, or zero-shell isolated command-line pipes without changing application code.

Supported provider ecosystems:
- **Cloud LLMs:** OpenAI (GPT-4o, o3-mini), Google Gemini (Gemini 2.5 Flash/Pro), and OpenAI-compatible gateways.
- **Local Private LLMs:** Ollama (Llama 3, DeepSeek-R1, Qwen 2.5) running completely on-premise with zero data egress.
- **Zero-Shell CLI Pipe Harnesses:** Direct pipe execution (`agy -p`, `codex -p`) running inside hardened Linux sandboxes.
- **Remote Read-Only mTLS Runners:** Distributed runners executing builds and code inspections over encrypted WebSockets.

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

### Supported Providers Matrix

| Provider Key | Primary Use Cases | Streaming Support | Function / Tool Calling | Network Boundary |
| :--- | :--- | :---: | :---: | :--- |
| **`openai`** | Complex planning, synthesis | Yes | Yes (Native JSON Schema) | `egress_llm_net` |
| **`gemini`** | Large context specs, vision | Yes | Yes (Native Function Calling) | `egress_llm_net` |
| **`ollama`** | Air-gapped workstations, privacy | Yes | Yes (Model dependent) | `data_net` / local |
| **`cli_pipe`** | Deterministic CI agents, bash-less | No (Batch) | Pipe JSON protocol | `sandbox_net` (nsjail) |
| **`remote_runner`** | Forensic code audits, test gates | Yes (WSS) | Streamable RPC | Dedicated mTLS |

---

## Zero-Shell CLI Pipe Harnesses (`agy -p` / `codex -p`)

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
Engineers can validate transition interceptors and AI workflows locally via the command line:

```bash
# Validate a transition interceptor against a ticket fixture
kanban-agent validate-transition \
  --ticket-file test_ticket.json \
  --from-state in_progress \
  --to-state done \
  --dry-run
```
