# Sticky Notes, Project Docs, and One-Click AI Spec Promotion

Stop scattering engineering context across paid wiki tools, disconnected sticky-note boards, and stale chat threads. 👍kanban combines color-coded **Project Stickies**, **nested Project and Workspace Docs**, and **one-click AI promotion** in one connected workspace so rough brainstorms turn into versioned specifications without losing permissions, diagrams, or ticket links.

---

## Color-Coded Project Stickies for Fast Ideation

Capture meeting notes, architecture sketches, and sprint checklists in seconds on an interactive masonry board at `/stickies` (Workspace Stickies) or `/projects/<PROJECT_KEY>/overview` (Project Overview Stickies).

![Workspace Stickies Grid showing Color-Coded Notes and a Promoted-to-Doc Stub](images/33-stickies-palette-grid.png)

### How Stickies Keep Brainstorms Organized

- **Six Color Categories:** Click any of the six color swatches on a card header to tag notes visually as **Amber**, **Mint**, **Sky**, **Lavender**, **Coral**, or **Slate**.
- **Inline Markdown Toolbar:** Format bold, italics, inline code, links, task checklists, Mermaid diagrams, and attachments directly inside any card.
- **Instant Autosave:** Changes save automatically after 1 second (`1000ms`) of idle time or immediately when you click outside the card, and broadcast to teammates over WebSockets in under 50ms.
- **Zero-Clutter Archival:** Once a sticky is promoted into a formal document, it collapses into a tidy `Promoted to Doc` stub with **Open Doc** and **Unarchive Copy** actions so your ideation board stays clean.

![Project Stickies and Smart Promotion Modal](images/10-stickies-and-doc-promotion.png)

---

## One-Click AI Sticky-to-Doc Promotion

When a quick note grows into a real design proposal, 👍kanban automatically surfaces a promotion nudge instead of forcing you to copy-paste text into a separate wiki.

```mermaid
flowchart TD
    Sticky["Scratchpad Sticky Note (Markdown and initial thoughts)"] --> Heuristics["Complexity Check (more than 600 chars, more than 10 lines, 2+ headings, table/Mermaid/SVG/long code block, or 3+ links/tickets)"]
    Heuristics -->|"Threshold reached"| RecPill["Promotion Recommended Nudge"]
    RecPill -->|"Click Promote to Doc"| AIStudio["Promote Sticky to Document Modal (AI drafts title, summary, and sections)"]
    AIStudio --> Confirm["Review in Edit Markdown or Rendered Preview and click Confirm Promotion"]
    Confirm --> NewDoc["New Nested Doc Created (ACL grants preserved)"]
    Confirm --> Link["Typed PROMOTED_TO_DOC Backlink Recorded"]
    Confirm --> Archive["Original Sticky Converts to Promoted Stub"]
```

### When 👍kanban Suggests Promoting a Note

Behind the scenes, 👍kanban watches five structural signals outside code fences:
- Note length exceeds `600` characters or `10` lines.
- Two or more headings (`## `) appear in the note.
- You add a Markdown table, Mermaid diagram, SVG reference, or a code block longer than `6` lines.
- You reference `3` or more external links or ticket keys (such as `[KAN-142]`).

If you are not ready to promote yet, you can snooze the prompt; 👍kanban stays quiet until the note grows by at least 1.5x.

### The Promotion Workflow and Preview Modal

Clicking **Promote to Doc** opens the **Promote Sticky to Document** modal, where 👍kanban drafts a clean document structure and Mermaid flow preview from your rough notes:

```mermaid
sequenceDiagram
    autonumber
    actor User as Engineer or Manager
    participant Sticky as Stickies Board
    participant Modal as Promote Sticky Modal
    participant AI as AI Engine (or Offline Fallback)
    participant DB as Workspace Database

    User->>Sticky: Click Promote to Doc
    Sticky->>Modal: Open Promote Sticky to Document preview
    Modal->>AI: Draft title, structured Markdown, and diagram
    AI-->>Modal: Return structured proposal (or deterministic offline preview)
    User->>Modal: Switch between Edit Markdown and Rendered Preview
    User->>Modal: Click Confirm Promotion
    Modal->>DB: Create Doc and copy explicit ACL grants verbatim
    Modal->>DB: Record bidirectional PROMOTED_TO_DOC link
    Modal->>DB: Mark origin sticky as promoted stub
    DB-->>Sticky: Update board in real time with Open Doc link
```

![AI Sticky to Doc Promotion Preview Modal](images/40-ai-sticky-doc-promotion-modal.png)

1. **Edit Markdown or Rendered Preview:** Inspect the AI-structured heading hierarchy and Mermaid diagram, edit any line inline, or flip to **Rendered Preview** before saving.
2. **Permissions Preserved Automatically:** Every explicit user, group, or agent access grant (`🛡️`) on the original sticky is copied verbatim onto the new Doc.
3. **Permanent Traceability:** 👍kanban records a bidirectional link (`PROMOTED_TO_DOC`) between the archived sticky stub and the live Doc, while keeping **Open Doc** and **Unarchive Copy** one click away.

---

## Nested Project and Workspace Docs (Three-Pane Editor)

Long-lived architecture specs, onboarding playbooks, and runbooks live in Project Docs (`/projects/<PROJECT_KEY>/docs`) and Workspace Docs (`/workspace/docs`).

![Hierarchical Docs Tree and Outline View](images/11-docs-hierarchy-view.png)

### Inside the Three-Pane Documentation Workspace

- **Left Pane (Nested Page Tree):** Browse expandable folders and child pages under **PAGES**, create nested sub-pages with **+ New Doc**, and drag or move branches without breaking links.
- **Center Pane (Distraction-Free Editor & Toolbar):** See breadcrumbs, copy raw source with **Copy Markdown**, check the current version pill (`v2`), inspect page permissions (`🛡️`), toggle the right rail, and edit Markdown with live zoomable Mermaid diagrams (`Edit Mermaid`, `- 100% +`, `Copy`, download, and fullscreen).
- **Right Pane (Live Outline & Linked Work Items):** The **Outline** tab extracts `H1` through `H3` headings in real time for instant section jumps, and lists **Linked Work Items** with a **+ Link Issue** picker.

![Three-Pane Interactive Documentation Editor](images/32-docs-three-pane-editor.png)

```mermaid
graph TD
    Root["Root (Project Docs)"]
    Arch["architecture"]
    API["api"]
    Sec["security"]
    Perf["perf"]
    REST["rest"]
    MCPDoc["mcp"]

    Root --> Arch
    Root --> API
    Arch --> Sec
    Arch --> Perf
    API --> REST
    API --> MCPDoc
```

---

## Highlight-to-Ticket Linking

Specs only stay accurate when requirements stay connected to engineering work. Highlight any phrase or sentence (`3` or more characters) inside a Doc and a floating action button appears right above your selection:

1. Click the floating button to open the pre-filled ticket modal.
2. 👍kanban sets the first line of your selection as the ticket summary and quotes the full highlighted passage (up to `4,000` characters) inside the ticket description.
3. Save to create the ticket and automatically attach a bidirectional link (`RELATES_TO` / `VERIFIED_BY_DOC`) visible in both the ticket and the Doc's **Linked Work Items** rail.

---

## Visual Version History and One-Click Restore

Every save appends an immutable snapshot so teams can review edits, audit compliance changes, and roll back mistakes without losing newer revisions.

![Docs Version History Rail showing Line-by-Line Diff Preview and One-Click Restore](images/41-docs-pageversion-diff-restore.png)

- **History Tab:** Switch the right rail from **Outline** to **History** to browse every saved snapshot (`v1`, `v2`, and beyond) with timestamp and author ID.
- **Three Inspection Modes:** Toggle between **Diff vs Current** (green additions, red deletions, and `+N -M lines changed` summary), **Preview**, and **Raw Content**.
- **One-Click Restore:** Click **Restore v1** (or any prior snapshot) to restore earlier content as a brand-new head version, keeping the full audit timeline intact.

---

## Under the Hood: Tree Storage and Link Integrity

For infrastructure engineers and database reviewers evaluating how Docs scale without slow recursive joins:

- **Indexed Nested Page Paths:** Nested document paths (`workspace_1.project_kan.architecture.security`) are stored in indexed hierarchical path columns inside PostgreSQL, delivering sub-millisecond subtree queries, ancestor lookups, and database-enforced cycle prevention.
- **Immutable `page_versions` Snapshots:** Document history writes append-only snapshots to `page_versions`, preventing destructive overwrites.
- **Audited Graph Edges:** Sticky-to-Doc promotions (`PROMOTED_TO_DOC`) and Highlight-to-Ticket links (`RELATES_TO` / `VERIFIED_BY_DOC`) are stored as typed `object_links` audited across the workspace. See [How Connected Tickets, Docs, and Link Auditing Work](Object-Graph-and-Link-Auditing-Architecture) for the full database internals and link-auditor model.
