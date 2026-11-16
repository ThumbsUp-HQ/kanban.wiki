# Canonical Markdown and Safe Media Pipeline

## Overview

The storage and rendering of rich text is a primary vector for both data corruption and cross-site scripting (XSS) vulnerabilities. Many project management tools store raw HTML or proprietary JSON formats, leading to database bloat, rendering inconsistencies across platforms, and prompt injection vulnerabilities when ingested by AI agents.

👍kanban enforces a strict **Canonical Markdown Pipeline**:
- **Canonical UTF-8 Markdown Only:** All tickets, stickies, doc pages, and comments are stored exclusively as canonical UTF-8 Markdown. Zero raw HTML is stored in the database.
- **Hostile Input Sanitization:** Aggressive pre-encoding validation rejects malformed Unicode and paste-jacking attacks at the network boundary.
- **Client-Side Safe Rendering:** Markdown parsing, syntax highlighting, and diagram generation occur securely on the client with zero execution permissions.

---

## Ingestion Sanitization Architecture

```
[ User Input / Clipboard / API Payload ]
                 |
                 v
+--------------------------------------------------+
|               Unicode Surrogate Guard            |
| - Scans codepoints for 0xD800 <= ord(c) <= 0xDFFF|
| - Rejects malformed UTF-16 lone surrogates       |
+--------------------------------------------------+
                 |
                 v
+--------------------------------------------------+
|           Hidden-DOM Paste-Jacking Pruner        |
| - Strips zero-width spaces (U+200B..U+200D)      |
| - Removes display:none / opacity:0 hidden nodes  |
+--------------------------------------------------+
                 |
                 v
+--------------------------------------------------+
|         Auto-Format Conversion Engine            |
| - Auto-detects Plain Text, Markdown, or HTML     |
| - Normalizes HTML into clean canonical Markdown  |
+--------------------------------------------------+
                 |
                 v
[ PostgreSQL Universal Object Graph (UTF-8 Text) ]
```

### 1. Unicode Lone Surrogate Rejection

PostgreSQL text columns require valid UTF-8. A common exploit vector involves sending UTF-16 lone surrogates (`0xD800` through `0xDFFF`) which cannot be translated into valid UTF-8, triggering unhandled exceptions or desynchronizing downstream parsers.

The `unicode_guard` module inspects every incoming payload before `.encode("utf-8")`:
```python
for char in content:
    if 0xD800 <= ord(char) <= 0xDFFF:
        raise HTTPException(
            status_code=422,
            detail={"error": "INVALID_UTF8_SURROGATE", "codepoint": hex(ord(char))}
        )
```

### 2. Hidden-DOM Paste-Jacking Defense

Attackers often craft malicious web pages where copying a benign command (such as `git clone ...`) secretly copies hidden HTML containing malicious shell instructions or invisible LLM prompt injections.

The `hidden_dom` pruner analyzes pasted clipboard content:
- Evaluates CSS styles and DOM visibility, pruning any elements styled with `display: none`, `visibility: hidden`, `opacity: 0`, or positioned off-screen.
- Strips non-printable zero-width characters (such as `\u200B`, `\u200C`, `\u200D`, and `\uFEFF`) that could be used for invisible steganographic prompt injection.

### 3. Lossless Markdown Normalization

When rich text or tables are pasted into the editor, the client-side parser translates the structures into standard CommonMark tables, fenced code blocks, and list hierarchies before sending the payload to the server.

---

## Safe Media and Client-Side Rendering

Rich technical documentation requires diagrams, pictures, and vector graphics. 👍kanban provides comprehensive support for visual media while maintaining strict security boundaries.

![Editor with Mermaid Diagrams and Sparkle Completion](images/12-editor-mermaid-and-sparkle.png)

### Client-Side Mermaid Diagrams (`beautiful-mermaid`)

Mermaid diagram code blocks (````mermaid ... ````) are parsed and rendered directly in the user's browser:
- **Web Worker Isolation:** Diagram layout and SVG compilation run inside a dedicated, sandboxed Web Worker.
- **Zero DOM Access:** The worker thread has zero access to the document DOM, session cookies, or local storage.
- **Instant Preview:** Changes in diagram definitions update live as the author types.

### Vector Graphics and SVG Sandboxing

SVG files uploaded or embedded in documentation can contain malicious `<script>` tags or event handlers (`onload`, `onerror`).
- SVGs are sanitized on upload to strip all script nodes, external references, and foreign objects.
- When rendered in the browser, SVGs are loaded via sandboxed `<iframe>` elements or `<img>` tags where script execution is disabled by the browser engine.

### Media Proxying and SSRF Protection

When documentation references external image URLs, the image is retrieved through a hardened server-side media proxy:
- **Private Subnet Blocking:** The media proxy forbids connections to loopback (`127.0.0.0/8`), link-local (`169.254.0.0/16`), and private RFC 1918 subnets (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`).
- **IP Leak Prevention:** Users viewing tickets do not expose their local IP address or browser fingerprint to external third-party image hosts.
- **Content-Type Validation:** Responses are validated to ensure only genuine image MIME types (`image/png`, `image/jpeg`, `image/webp`, `image/gif`) are proxied.
