# Hierarchical Docs, Project Stickies, and Smart Promotion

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

### Stickies Architecture

- **6 Semantic Color Palettes:** Amber, Emerald, Sky, Rose, Violet, and Slate cards for visual categorization.
- **Masonry Layout:** Responsive CSS masonry layout that dynamically packs cards of varying heights.
- **Fast Markdown Editing:** Double-click or select to edit Markdown inline with instant autosave.
- **Real-Time Collaboration:** Changes synchronize across connected team members via WebSocket broadcasts within 50 milliseconds.

---

## Smart AI-Assisted Sticky-to-Doc Promotion

As brainstorming progresses, stickies often accumulate detailed requirements, code snippets, and diagrams. 👍kanban monitors stickies using debounced complexity heuristics:
- Word count exceeding 150 words.
- Presence of structured headings (`## `), markdown tables, or fenced code blocks.
- Multiple bullet points or task checkboxes (`- [ ]`).

### The Promotion Workflow

When these heuristics trigger, the sticky displays a `promotion_recommended` indicator. Clicking **Promote to Doc** opens the promotion studio:
1. **AI Structure Preview:** The multi-provider AI engine drafts formal headings, executive summaries, and organized subsections from the raw notes.
2. **ACL Scope Preservation:** The newly created document automatically inherits the project ACL permissions and explicit sharing rules of the origin sticky.
3. **Bidirectional Object Link:** A typed `PROMOTED_TO` link is recorded in the Universal Object Graph connecting the original sticky and the new Doc.
4. **Clean Archival:** The original sticky is marked as promoted and archived, keeping the ideation board tidy while preserving audit history.

---

## Hierarchical Docs and Nested Tree Navigation

Formal specifications and engineering documentation reside under the project Docs view (`/projects/KAN/docs`).

![Hierarchical Docs Tree and Outline View](images/11-docs-hierarchy-view.png)

### PostgreSQL `ltree` Tree Engine

Documentation hierarchies are modeled using PostgreSQL's native `ltree` extension (`database/models/knowledge.py`):
- Path representations such as `workspace_1.project_kan.architecture.security`.
- Sub-millisecond subtree queries, ancestral lookups, and branch moves.
- Circular hierarchy prevention guaranteed by database constraints.

### Key Capabilities of the Docs System

- **Nested Page Tree:** Expandable sidebar tree allowing arbitrary nesting of documents, specifications, and runbooks.
- **Auto-Extracted Outline Rail:** The right-hand rail parses headings in real time (`H1`, `H2`, `H3`), providing one-click jump links to document sections.
- **Append-Only Version History:** Every document save appends an immutable snapshot. Authors can inspect visual diffs between revisions and restore previous versions with a single click.
- **Mermaid and Diagram Support:** Native rendering of architecture flows, sequence diagrams, and class models directly within the document.
