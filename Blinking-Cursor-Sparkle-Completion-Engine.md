# [Informational] Blinking Cursor Sparkle Completion Engine

## Overview

Software documentation, bug reports, and requirements specifications benefit greatly from AI assistance, but disruptive popups and intrusive autocomplete modals create frustration. 👍kanban introduces the **Blinking Cursor Sparkle (`✨`) Completion Engine**: an unobtrusive, editor-integrated Fill-In-the-Middle (FIM) completion system.

The engine remains dormant while an engineer is typing actively. When the author pauses for 300ms, the engine analyzes the surrounding prefix and suffix context, queries the configured LLM provider, and presents high-probability text as light ghost text directly ahead of the blinking cursor.

---

## Editor Integration and Caret State Machine

The Sparkle engine is deeply integrated into the ProseMirror Markdown editor (`agent/sparkle/` and `kanban/web/src/features/editor/sparkle/`).

```mermaid
flowchart TD
    Typing["User Typing in Markdown Editor"] -->|Keystroke detected| ResetTimer["Reset Debounce Timer (300ms)"]
    ResetTimer -->|300ms elapsed with zero keystrokes| Extractor["FIM Context Extractor<br/>- Prefix: up to 2,000 chars<br/>- Suffix: up to 1,000 chars"]
    Extractor --> Scrubber["Outbound Secret Scrubber<br/>Redact API keys, Bearer tokens, secrets"]
    Scrubber -->|Dispatch async completion request| Provider["Configured LLM Provider<br/>OpenAI / Ollama / Gemini"]
    Provider -->|Candidate text returned| SparkleRender["Sparkle Ghost-Text Render<br/>- Cursor glyph transitions to ✨<br/>- Inline ghost text displayed in editor DOM"]
    SparkleRender -->|Tab / Enter| Accepted["Accepted into Document"]
    SparkleRender -->|Escape / Typing| Dismissed["Dismissed & Restored"]
```

![Editor with Mermaid Diagrams and Sparkle Completion](images/12-editor-mermaid-and-sparkle.png)

### Caret State Transitions

```mermaid
stateDiagram-v2
    [*] --> Typing
    Typing --> DebounceIdle: Pause typing (300ms)
    DebounceIdle --> Typing: Keystroke detected (Abort)
    DebounceIdle --> Fetching: Extract Context & Scrub Secrets
    Fetching --> Typing: Keystroke detected (Abort request)
    Fetching --> Presentation: Completion Received (✨ glyph active)
    Presentation --> Typing: Escape or Continue Typing (Dismiss)
    Presentation --> Accepted: Tab or Enter (Accept All)
    Presentation --> WordAccepted: Alt+Right (Accept Next Word)
    WordAccepted --> Presentation: Remaining Ghost Text
    Accepted --> [*]
```

1. **Typing State:** User is typing. Ghost text is hidden, and pending requests are immediately aborted via `AbortController`.
2. **Debounce Idle State:** After 300ms of inactivity, context extraction occurs.
3. **Fetching State:** The cursor displays a subtle, pulsating sparkle (`✨`) glyph indicating an active lookup.
4. **Presentation State:** Proposed completion text appears inline in a muted gray tone (`#94a3b8`).
5. **Resolution State:** User accepts all, accepts word-by-word, or continues typing to dismiss.

---

## Acceptance and Surgical Right-Click Matrix

Unlike rigid autocomplete engines that force an all-or-nothing choice, 👍kanban provides fine-grained acceptance mechanisms:

### Keyboard Shortcuts
- **Accept Entire Completion:** Press `Tab` or `Enter`.
- **Accept Word-by-Word:** Press `Ctrl+RightArrow` (`Alt+RightArrow` on macOS) to accept the next word, allowing surgical editing.
- **Dismiss:** Press `Escape` or simply continue typing.

### Surgical Right-Click Disambiguation Menu

Right-clicking directly on the sparkle glyph or ghost text opens a targeted 6-option context menu:

| Menu Action | Keyboard Equiv | Action Behavior |
| :--- | :--- | :--- |
| **Accept All** | `Tab` | Inserts the full suggested text into the document. |
| **Accept Next Word** | `Alt+Right` | Inserts only the next word, keeping the remaining ghost text. |
| **Accept Next Line** | `Shift+Enter` | Inserts the current line of the suggestion. |
| **Dismiss Suggestion** | `Escape` | Removes the ghost text and returns to normal editing. |
| **Regenerate Alternative** | `Ctrl+Space` | Discards current candidate and requests a new completion variant. |
| **Elaborate with Agent** | Click | Prompts the AI assistant to expand the suggestion into detailed points. |

---

## Outbound Security and Privacy Safeguards

Sending partial document text to LLMs introduces risk if credentials or confidential variables are present in the editor.

The Sparkle pipeline applies mandatory pre-flight scrubbing:
- **Credential Redaction:** Evaluates text against high-entropy patterns (AWS keys, GitHub tokens, JWTs, standard private keys) and replaces them with `[REDACTED_SECRET]` before transmission.
- **Local LLM Routing:** Workspaces configured with air-gapped security route all Sparkle requests exclusively to local Ollama endpoints on `data_net` or `sandbox_net`, ensuring zero outbound WAN egress.
- **Strict Latency Budget:** Requests enforce a hard 1,500ms timeout. If the LLM does not return within the budget, the request is cleanly discarded to avoid jarring layout shifts.
