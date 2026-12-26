# Rich Markdown Editor, Live Diagrams, and Inline AI Autocomplete

Write specifications, bug reports, comments, and sticky notes in one fast editor that saves 100% portable UTF-8 Markdown, converts messy rich-text pastes cleanly, renders interactive Mermaid diagrams in place, and offers quiet inline AI autocomplete (`✨`) without popups or per-seat AI fees.

---

## One Portable Markdown Editor Everywhere

In 👍kanban, ticket summaries, descriptions, comments, sticky notes, and project docs all share one unified Markdown editor. You never fight proprietary block-JSON exports or mismatched formatting toolbars.

![Fullscreen Issue View showing the Activity Stream and Markdown Comment Composer Toolbar](images/39-fullscreen-issue-view.png)

### Key Editing Highlights

- **Type Markdown Naturally:** Start lines with `# ` through `###### ` for headings, `- ` or `1. ` for lists, `- [ ] ` for task checklists, `> ` for blockquotes, `---` for dividers, or wrap `**bold**`, `*italic*`, `~~strike~~`, and `` `code` `` inline.
- **Instant Raw Markdown Toggle:** Press `Cmd/Ctrl+Shift+M` (or click the raw Markdown toggle in the toolbar) to inspect or edit the exact UTF-8 Markdown source at any time.
- **Clean Paste from Notion, Confluence, Google Docs, and IDEs:**
  - Pasting rich HTML (tables, lists, headings, code blocks) automatically converts to clean GitHub-Flavored Markdown while stripping hidden-DOM prompt-injection nodes and invisible Unicode control characters.
  - Pasting syntax-highlighted code from VS Code or JetBrains IDEs drops wrapper HTML cleanly into fenced code blocks.
  - Pasting or dropping images (PNG, JPEG, WebP, AVIF, GIF, or sanitized SVG up to `25 MiB`) uploads them securely as `attachment://att_<uuid>` links.
  - **Two-Step Undo (`Cmd/Ctrl+Z`):** Undo once to inspect or adjust paste conversion, or undo again to remove the pasted content completely.

---

## Live Mermaid Diagrams and Zoomable Media

Skip separate diagramming subscriptions. Type a fenced ```` ```mermaid ```` block anywhere in a ticket description, comment, sticky note, or doc, and 👍kanban renders it live inside an isolated browser Web Worker.

![Ticket Description Rendering Interactive Mermaid Architecture Diagram](images/31-mermaid-rendered-ticket.png)

- **Interactive Diagram Viewport:** Pan and zoom smoothly from `10%` to `800%` using `- 100% +` controls, switch backdrops (theme, light, dark, or checkerboard), click **Copy**, download the SVG, open the fullscreen lightbox, or click **Edit Mermaid** to update diagram syntax inline.
- **Safe Client-Side Rendering:** Diagrams render inside an isolated Web Worker with a `1,500ms` timeout and strict complexity bounds (up to `400` nodes, `1,000` edges, and `64 KB` source), falling back to a calm code block notice if syntax is incomplete.
- **Mobile-Ready Inspection:** On smaller screens, tapping the expand icon launches a dedicated full-screen touch diagram viewer.

---

## Pause-to-Preview Inline AI Autocomplete (`✨`)

Most AI writing tools interrupt your flow with modal boxes or slow chat sidebars. 👍kanban keeps AI completely invisible while you type, then gently previews a continuation right ahead of your cursor when you pause.

![Editor Showing Live Mermaid Diagram and Inline AI Sparkle Autocomplete](images/12-editor-mermaid-and-sparkle.png)

### How Pause-to-Preview Works

1. **Silent While Typing:** Once you type at least `4` printable characters, 👍kanban waits quietly until you pause for `320ms`.
2. **Context-Aware Preview:** After `320ms` of inactivity, the editor sends up to `1,500` characters before your cursor (`prefix`) and `500` characters after it (`suffix`) through the secret scrubber to your configured LLM.
3. **Zero-Reflow Ghost Text:** A subtle `✨` badge appears at the cursor alongside muted inline ghost text showing the suggested completion without shifting your layout.

```mermaid
stateDiagram-v2
    [*] --> Typing
    Typing --> Fetching: "Pause 320ms after 4+ chars"
    Fetching --> Typing: "New keystroke aborts request"
    Fetching --> Previewing: "Ghost text and sparkle badge ready"
    Previewing --> Accepted: "Tab or click / right-click sparkle"
    Previewing --> Previewing: "Type matching chars to advance"
    Previewing --> Dismissed: "Escape, cursor move, or mismatch"
    Accepted --> [*]
    Dismissed --> [*]
```

---

## Accepting, Typing Through, and Right-Click Shortcuts

You stay in full control of what enters your document, and native browser menus like spellcheck and copy/paste always remain accessible.

| Action | How to Trigger It | Behavior |
| :--- | :--- | :--- |
| **Accept Full Suggestion** | `Tab` or click `✨` badge | Inserts the entire ghost-text completion cleanly into your document. |
| **Advance Word / Character-by-Character** | Keep typing matching text | Advances smoothly through the ghost text as you type, accepting only the portion you want. |
| **Quick-Accept Near Cursor** | Right-click `✨` badge or within `28px` of caret | Accepts immediately when no text is selected and cursor is not over a spelling error. |
| **Open Native Context Menu** | `Shift + Right-Click` (or select text / right-click `> 28px` away / over spelling error) | Preserves your standard browser Copy, Cut, Paste, and Spellcheck menu. |
| **Dismiss Suggestion** | `Escape`, move cursor, or type different text | Clears the ghost text and returns immediately to normal editing. |

---

## Automatic Secret Redaction and 100% Offline Ollama Support

Sending half-written engineering specs to cloud LLMs creates real credential-leak risk if someone pastes an API token or config snippet. 👍kanban enforces privacy safeguards before any completion request leaves your machine:

- **Pre-Flight Secret Scrubbing:** Every prefix and suffix is scanned in memory before LLM dispatch. High-entropy patterns (AWS keys, GitHub tokens, Bearer headers, JWTs, and private keys) are automatically replaced with `[REDACTED_SECRET]`, and invisible Unicode Tag/BiDi characters are stripped.
- **100% Local Ollama & Air-Gap Mode:** Point your workspace to a local **Ollama** instance in **AI & Agents** settings (or enable Air-Gap Mode) to keep all inline completions inside your private network with zero external egress.
- **Provider-Aware Timeouts:** Cloud providers (OpenAI / Gemini) enforce a `1,500ms` time-to-first-token budget (`KANBAN_SPARKLE_CLOUD_TIMEOUT_MS`); local Ollama defaults to `3,000ms` (`KANBAN_SPARKLE_OLLAMA_TIMEOUT_MS`) so slower local models never drop prematurely. Slow or timed-out requests cancel silently with zero UI disruption.

---

## Under the Hood: Architecture and Editor Limits

- **Streaming Endpoint:** `POST /api/v1/sparkle/complete` streams bounded Server-Sent Events (`8 KiB` response cap, `48` max output tokens, `400` character output cap) with `AbortController` cancellation on every new keystroke.
- **Surface UTF-8 Size Limits:** `sticky` (`64 KiB`), `summary` (`64 KiB`), `comment` (`256 KiB`), `description` (`1 MiB`), and `doc` (`1 MiB`).
- **Context & Sanitization Guarantees:** Completions use surrounding text context before and after the cursor after in-memory secret redaction. For full sanitization, paste-jacking protection, and media proxy internals, see [Markdown Sanitization, Paste Protection, and Image Proxy](Markdown-Sanitization-and-Media-Security).
