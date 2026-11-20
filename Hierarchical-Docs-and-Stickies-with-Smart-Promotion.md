# [Informational] Hierarchical Docs, Project Stickies, and Smart Promotion

## Overview

Software engineering encompasses both informal, ephemeral scratchpads (meeting notes, architecture brainstorming, quick snippets) and formal, structured documentation (system specifications, API references, runbooks). In conventional tools, informal notes either get lost in chat threads or prematurely clutter formal document trees.

👍kanban resolves this divide through two integrated systems:
1. **Project Stickies:** Lightweight, color-coded digital sticky notes on an interactive masonry grid for rapid ideation.
2. **Hierarchical Docs (`ltree`):** Deeply nested, versioned technical documentation powered by PostgreSQL tree hierarchies.
3. **Smart AI Doc Promotion:** An intelligent bridge that detects when a scratchpad has matured into an architectural specification and transforms it into a formal Doc with a single click.

---

## Project Stickies and Ideation Grid

Project Stickies live at `/stickies` (workspace scope) and `/projects/KAN/overview` (project scope).

![Project Stickies and Smart Promotion Modal](images/10-stickies-and-doc-promotion.png)

![Six-Color Semantic Sticky Palette Grid](images/33-stickies-palette-grid.png)

### Stickies Architecture

- **6 Semantic Color Palettes:** Amber, Emerald, Sky, Rose, Violet, and Slate cards for visual categorization.
- **Masonry Layout:** Responsive CSS masonry layout that dynamically packs cards of varying heights.
- **Fast Markdown Editing:** Double-click or select to edit Markdown inline with instant autosave.
- **Real-Time Collaboration:** Changes synchronize across connected team members via WebSocket broadcasts within 50 milliseconds.

---

## Smart AI-Assisted Sticky-to-Doc Promotion

```mermaid
flowchart TD
    Sticky["Scratchpad Sticky Note<br/>(Markdown text & initial thoughts)"] --> Heuristics["Debounced Complexity Heuristic<br/>- Word count > 150 words<br/>- Headings (##), tables, code blocks<br/>- Checkboxes (- [ ])"]
    Heuristics -->|Threshold reached| RecPill["Display 'Promotion Recommended' Pill"]
    RecPill -->|Click Promote to Doc| AIStudio["AI Promotion Studio<br/>Multi-Provider AI drafts formal structure,<br/>executive summary & sections"]
    AIStudio --> Confirm["Operator Reviews & Accepts"]
    Confirm --> NewDoc["Formal Hierarchical Doc (ltree)"]
    Confirm --> Link["UOG records typed PROMOTED_TO link"]
    Confirm --> Archive["Original sticky marked promoted & archived"]
```

As brainstorming progresses, stickies often accumulate detailed requirements, code snippets, and diagrams. 👍kanban monitors stickies using debounced complexity heuristics:
- Word count exceeding 150 words.
- Presence of structured headings (`## `), markdown tables, or fenced code blocks.
- Multiple bullet points or task checkboxes (`- [ ]`).

### The Promotion Workflow and Preview Modal

When these heuristics trigger, the sticky displays a `promotion_recommended` indicator. Clicking **Promote to Doc** opens the interactive AI Promotion Preview Modal:

```mermaid
sequenceDiagram
    autonumber
    actor User as Engineer / Architect
    participant Sticky as Stickies Board
    participant Modal as AI Promotion Modal
    participant AI as Multi-Provider AI Engine
    participant DB as Universal Object Graph

    User->>Sticky: Click "Promote to Doc" button
    Sticky->>Modal: Open Promotion Preview Modal
    Modal->>AI: Synthesize notes into formal structured document
    AI-->>Modal: Return generated title, executive summary, sections, target project
    User->>Modal: Inspect preview, adjust target project / ltree path
    User->>Modal: Click "Accept & Create Doc"
    Modal->>DB: INSERT into docs (ltree path, markdown, creator)
    Modal->>DB: INSERT into object_links (kind: PROMOTED_TO)
    Modal->>DB: UPDATE stickies SET state = 'promoted'
    DB-->>Sticky: Real-time update: replace sticky with promoted stub
```

![AI Sticky to Doc Promotion Preview Modal](images/40-ai-sticky-doc-promotion-modal.png)

1. **AI Structure Preview:** The multi-provider AI engine drafts formal headings, executive summaries, and organized subsections from the raw notes.
2. **Target Project and Path Selection:** Operators can choose the destination project and parent document node in the `ltree` hierarchy.
3. **ACL Scope Preservation:** The newly created document automatically inherits the project ACL permissions and explicit sharing rules of the origin sticky.
4. **Bidirectional Object Link:** A typed `PROMOTED_TO` link is recorded in the Universal Object Graph connecting the original sticky and the new Doc.
5. **Clean Archival & Promoted Stub:** The original sticky is converted into a promoted stub pointing to the new document URL, keeping the ideation board tidy while preserving audit history.

---

## Hierarchical Docs and Nested Tree Navigation

Formal specifications and engineering documentation reside under the project Docs view (`/projects/KAN/docs`).

![Hierarchical Docs Tree and Outline View](images/11-docs-hierarchy-view.png)

![Three-Pane Interactive Documentation Editor](images/32-docs-three-pane-editor.png)

### PostgreSQL `ltree` Tree Engine

Documentation hierarchies are modeled using PostgreSQL's native `ltree` extension (`database/models/knowledge.py`):
- Path representations such as `workspace_1.project_kan.architecture.security`.
- Sub-millisecond subtree queries, ancestral lookups, and branch moves.
- Circular hierarchy prevention guaranteed by database constraints.

```mermaid
graph TD
    Root["Root: workspace_1.project_kan"]
    Arch["architecture (workspace_1.project_kan.architecture)"]
    API["api (workspace_1.project_kan.api)"]
    Sec["security (workspace_1.project_kan.architecture.security)"]
    Perf["perf (workspace_1.project_kan.architecture.perf)"]
    REST["rest (workspace_1.project_kan.api.rest)"]
    MCPDoc["mcp (workspace_1.project_kan.api.mcp)"]

    Root --> Arch
    Root --> API
    Arch --> Sec
    Arch --> Perf
    API --> REST
    API --> MCPDoc
```

---

## PageVersion Diff, Restore, and Highlight-to-Issue Linking

Technical documentation evolves across releases. 👍kanban provides deep revision governance and bidirectional issue linking directly inside the editor:

```mermaid
flowchart LR
    subgraph DocEvolution["Documentation Lifecycle"]
        V1["PageVersion 1<br/>Initial Spec"] --> V2["PageVersion 2<br/>Architecture Review"]
        V2 --> V3["PageVersion 3<br/>Active Production"]
        
        V3 -.->|Inspect Diff| DiffView["Side-by-Side Diff Modal<br/>Green additions / Red deletions"]
        DiffView -.->|One-Click Restore| V2
        
        V3 -->|Highlight text| Highlight["Selection Popover<br/>'Link to Issue' / 'New Issue'"]
        Highlight -->|typed object_link| Issue["Linked Work Item KAN-142"]
    end
```

![Docs PageVersion Diff Restore and Highlight Linking](images/41-docs-pageversion-diff-restore.png)

### 1. `PageVersion` Visual Diff and Instant Restore
- **Immutable Revision Snapshots:** Every manual save or autosave milestone writes an immutable snapshot to `page_versions`.
- **Side-by-Side and Unified Diffs:** Compare any two revisions with syntax-highlighted additions (green) and deletions (red).
- **One-Click Restore:** Roll back any document to a previous revision without losing intervening history.

### 2. Highlight-to-Issue Linking
- **Inline Text Selection:** Selecting any phrase, sentence, or technical requirement inside a document displays an instant action pill.
- **Bi-Directional Traceability:** Link the highlighted text to an existing ticket or click to spawn a new work item with the highlighted text pre-filled into the description.
- **Universal Graph Integrity:** Creates typed `REFERENCED_IN` / `MENTIONS` links in the Universal Object Graph.

### Key Capabilities of the Docs System

- **Nested Page Tree:** Expandable sidebar tree allowing arbitrary nesting of documents, specifications, and runbooks.
- **Auto-Extracted Outline Rail:** The right-hand rail parses headings in real time (`H1`, `H2`, `H3`), providing one-click jump links to document sections.
- **Append-Only Version History:** Every document save appends an immutable snapshot. Authors can inspect visual diffs between revisions and restore previous versions with a single click.
- **Mermaid and Diagram Support:** Native rendering of architecture flows, sequence diagrams, and class models directly within the document.
