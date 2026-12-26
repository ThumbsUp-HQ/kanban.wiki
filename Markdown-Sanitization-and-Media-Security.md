# Markdown Sanitization, Paste Protection, and Image Proxy

Storing raw HTML or proprietary rich-text JSON exposes teams to stored XSS, invisible paste-jacking prompt injections, and broken exports, while loading external images directly from a browser leaks employee IP addresses. 👍kanban stores 100% portable UTF-8 Markdown, strips hidden-DOM paste payloads at ingestion, renders Mermaid diagrams inside isolated Web Workers, and routes external images through a DNS-pinned SSRF-defended proxy.

---

## Overview

👍kanban enforces a strict **Canonical Markdown Pipeline**:
- **Canonical UTF-8 Markdown Only:** Tickets, stickies, doc pages, and comments persist exclusively as canonical UTF-8 Markdown with zero raw HTML stored in PostgreSQL.
- **Hostile Input Sanitization:** Pre-encoding validators reject malformed UTF-16 surrogates and strip hidden-DOM paste-jacking payloads at the API boundary.
- **Isolated Client Rendering:** Syntax highlighting, Mermaid diagram compilation, and SVG rendering execute inside sandboxed browser boundaries without DOM or cookie access.

---

## Ingestion Sanitization Architecture

```mermaid
flowchart TD
    Input["User Input / Clipboard / API Payload"] --> Surrogate["Unicode Surrogate Guard - rejects 0xD800 to 0xDFFF lone surrogates"]
    Surrogate --> DOMPrune["Hidden-DOM Paste-Jacking Pruner - strips zero-width chars and hidden CSS nodes"]
    DOMPrune --> Normalizer["Auto-Format Conversion Engine - normalizes Plain Text, Markdown, or HTML to CommonMark"]
    Normalizer --> DB["PostgreSQL Universal Object Graph - Clean UTF-8 Canonical Markdown"]
```

### 1. Unicode Lone Surrogate Rejection

PostgreSQL text columns require valid UTF-8. Malicious or corrupted payloads containing UTF-16 lone surrogates (`0xD800` through `0xDFFF`) cannot encode to UTF-8 and can crash or desynchronize downstream parsers.

The `unicode_guard` validator inspects incoming strings before `.encode("utf-8")`:

```python
for char in content:
    if 0xD800 <= ord(char) <= 0xDFFF:
        raise HTTPException(
            status_code=422,
            detail={"error": "INVALID_UTF8_SURROGATE", "codepoint": hex(ord(char))}
        )
```

### 2. Hidden-DOM Paste-Jacking Defense

Attackers craft pages where copying a seemingly harmless snippet silently injects hidden HTML commands or invisible LLM prompt instructions onto the user's clipboard.

The `hidden_dom` pruner sanitizes clipboard HTML prior to persistence:
- Drops elements styled with `display: none`, `visibility: hidden`, `opacity: 0`, or off-screen positioning.
- Strips non-printable zero-width characters (`\u200B`, `\u200C`, `\u200D`, `\uFEFF`) used for hidden steganographic prompt injection.

### 3. Lossless Markdown Normalization

When rich text, spreadsheets, or HTML tables are pasted into the editor, the normalizer converts structures into clean CommonMark pipe tables, fenced code blocks, and nested lists before saving.

---

## Safe Media and Client-Side Rendering

Engineering specs require architecture diagrams, screenshots, and vector graphics without sacrificing browser isolation.

![Markdown editor rendering live Mermaid flowchart alongside Sparkle inline AI completion](images/12-editor-mermaid-and-sparkle.png)

### Client-Side Mermaid Diagrams (`beautiful-mermaid`)

Mermaid fenced blocks (` ```mermaid ... ``` `) compile and render locally inside the browser:
- **Web Worker Isolation:** Diagram layout and SVG generation execute inside a dedicated Web Worker.
- **Zero DOM Access:** The worker thread has zero access to document DOM nodes, session cookies, or local storage.
- **Instant Live Preview:** Diagram previews update immediately as authors type.

![Fullscreen ticket view displaying a rendered interactive Mermaid workflow diagram with pan and zoom controls](images/31-mermaid-rendered-ticket.png)

### Vector Graphics and SVG Sandboxing

Uploaded or embedded SVGs can hide `<script>` elements, `<foreignObject>` tags, or inline event handlers (`onload`, `onerror`):
- SVGs are sanitized server-side on upload to strip scripts, external references, and dangerous tags, enforcing DAG expansion bounds against billion-laughs payloads.
- In the browser, SVGs render inside sandboxed `<img>` tags or `<iframe>` containers where script execution is disabled.

### Media Proxying, `<MediaViewport>`, and SSRF Protection

External Markdown image URLs load through a hardened server-side proxy and render inside `<MediaViewport>` (`10% - 800%` pan/zoom, backdrop toggle, lightbox, and non-blocking error fallback):
- **Dual-Auth Access (`sig`/`exp` OR Authenticated Session):** `GET /api/v1/media-proxy?u=<url>` requires either a valid HMAC-SHA256 signature (`sig` + `exp`[, `ws`]) OR an authenticated session/Bearer principal, failing closed (`401`/`403`) before any URL parsing or DNS resolution.
- **Private Subnet Blocking & Bounded SSRF-Pinned Redirects:** After DNS resolution, the proxy pins the resolved socket IP and blocks loopback (`127.0.0.0/8`), link-local (`169.254.0.0/16`), and private RFC 1918 subnets (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), following at most `<= 3` SSRF-pinned redirects (`MAX_REDIRECT_HOPS = 3`). Split-horizon internal hosts can be explicitly allowlisted via `KANBAN_MEDIA_PROXY_ALLOWED_HOSTS`.
- **IP Leak Prevention:** Fetching through the cookieless backend proxy prevents third-party image hosts from harvesting viewer IP addresses or browser fingerprints.
- **Image Validation:** Magic-byte inspection ensures only genuine image MIME types (`image/png`, `image/jpeg`, `image/webp`, `image/gif`) are streamed back to clients.

```mermaid
sequenceDiagram
    autonumber
    actor Browser as User Browser
    participant App as Media Proxy (GET /api/v1/media-proxy)
    participant DNS as DNS Resolver and IP Validator
    participant Ext as Remote Image Host

    Browser->>App: GET /api/v1/media-proxy?u=<url>
    App->>App: Verify HMAC (sig/exp) OR Authenticated Session
    App->>DNS: Resolve Hostname to IP and Pin Socket (<= 3 redirects)
    alt IP in RFC 1918 / Loopback / Link-Local (not allowlisted)
        DNS-->>App: Rejected (SSRF Blocked)
        App-->>Browser: 403 Forbidden (MediaViewport fallback)
    else Public Internet IP
        DNS-->>App: Approved Public IP
        App->>Ext: GET Request (Strict Timeout and Size <= 10 MB)
        Ext-->>App: Image Stream
        App->>App: Verify Image Magic Bytes and MIME Type
        App-->>Browser: Proxied Image (Cache-Control public, max-age=86400)
    end
```
