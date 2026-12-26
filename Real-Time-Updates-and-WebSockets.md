# Real-Time Board Sync and WebSocket Resilience

Distributed engineering teams and background AI reviewers cannot wait on manual page refreshes when cards move or verification gates finish. 👍kanban delivers sub-50ms permission-filtered board updates over `/ws`, automatically downgrades to Server-Sent Events (`/sse`) behind strict corporate proxies, and replays missed events cleanly after laptop sleep or VPN reconnects.

---

## Overview

When a developer drags a card on the board, posts a comment, or triggers an automated QA gate, every teammate viewing that workspace sees the update immediately. 👍kanban's **Real-Time WebSocket Hub** (`kanban/realtime/hub.py` and `kanban/api/ws.py`) enforces origin checks, principal connection limits, and row-level permission filtering before fanning out any event.

---

## WebSocket Hub Architecture

```mermaid
flowchart TD
    subgraph Clients["Subscribed Clients"]
        Browser["Browser Clients (Chrome / Firefox / Safari)"]
        Agents["Autonomous Agents and IDE Integrations"]
    end

    subgraph Gateway["Realtime Ingress (/ws, /api/v1/ws, /sse)"]
        Ingress["FastAPI WebSocket and SSE Handlers - Origin check, auth resolution, 16-conn limit"]
    end

    subgraph Router["Realtime Hub Event Router"]
        Hub["Hub Event Router (kanban/realtime/hub.py) - workspace:{id}, project:{id}, issue:{id}, doc:{id}"]
    end

    subgraph Surfaces["Live UI Surfaces"]
        BoardUI["Board View - Instant Card Moves (<12ms)"]
        DrawerUI["Ticket Drawer - Live Activity and Gate Timers"]
        StickyUI["Stickies Grid - Collaborative Autosave"]
    end

    Browser --> Ingress
    Agents --> Ingress
    Ingress --> Hub
    Hub --> BoardUI
    Hub --> DrawerUI
    Hub --> StickyUI
```

![Board view on tablet viewport reflecting live column moves and state badges](images/30-responsive-tablet-layout.png)

---

## Connection Security and Rate-Limiting Controls

Persistent bidirectional sockets can be abused for denial-of-service or cross-origin event eavesdropping if left unguarded. 👍kanban enforces three transport controls:

### 1. Strict Origin and CSRF Validation
During the WebSocket upgrade handshake (`GET /ws` or `/api/v1/ws`), the server checks the incoming `Origin` header against `settings.allowed_origins` and rejects untrusted origins with HTTP `403 Forbidden`. When corporate proxies block WebSocket upgrades, clients automatically fall back to Server-Sent Events (`GET /sse`).

### 2. Session Authentication and Privilege Resolution
- `/ws` and `/sse` connections authenticate via encrypted session cookies (`__Host-kb_session`) or scoped Bearer API tokens.
- Anonymous connections are rejected fail-closed.
- Upon upgrade, the hub binds the caller's principal ID, workspace, and project memberships so events never leak across tenant boundaries.

### 3. Maximum 16 Concurrent Connections per Principal
To prevent browser tab floods or socket exhaustion:
- `ConnectionManager` tracks active sockets per `principal_id`.
- Connections exceeding `16` concurrent WebSockets per user or service principal are closed with status code `4429 Too Many Connections`, and frames exceeding `64 KiB` are rejected (`WS_CLOSE_FRAME_TOO_LARGE`).

---

## Channel Subscription and Event Model

Clients subscribe only to the channels needed for their active route, minimizing fan-out bandwidth:

| Channel Pattern | Granularity | Typical Subscribers | Broadcast Events |
| :--- | :--- | :--- | :--- |
| **`workspace:{workspace_id}`** | Workspace | Active workspace members | `project.created`, system announcements, `sticky.*` grid updates. |
| **`project:{project_id}`** | Project | Users viewing Board, List, Table, Calendar, or Timeline | `issue.created`, `issue.updated`, `issue.transitioned`, `issue.moved`, `issue.deleted`, `cycle.*`, `module.*`. |
| **`issue:{issue_id}`** | Ticket | Users viewing Ticket Peek Drawer or Fullscreen Issue View | `comment.*`, `workflow.gate.*`, `issue.updated`, `assignee.*`. |
| **`doc:{id}`** | Document | Users viewing or editing project documentation | `doc.updated`, `doc.page.created`, `doc.page.updated`, `doc.page.deleted`. |

### Core Broadcast Events

- **`issue.moved`:** Dispatched when a card changes column state or swimlane rank, carrying `state_id`, previous state, sort rank, and initiating operator.
- **`issue.created`:** Dispatched when a new work item enters a project.
- **`issue.updated`:** Broadcasts property, label, assignee, or description updates.
- **`issue.transitioned`:** Broadcasts workflow state transitions across views.
- **`issue.deleted`:** Broadcasts work item archive or removal events.
- **`workflow.gate.*`:** Broadcasts async AI gate lifecycle transitions (`pending_agent_gate`, `vetoed`, `approved`) so cards update countdown timers and snap back smoothly on veto.
- **`comment.*`:** Broadcasts discussion replies, edits, and mentions.
- **`sticky.*`:** Broadcasts color changes, text edits, and doc promotions on the stickies grid.

---

## Client Resilience and Reconnection Strategy

```mermaid
sequenceDiagram
    autonumber
    actor User as Connected Operator
    participant Client as React 19 WebSocket Client
    participant Hub as Realtime Hub
    participant DB as PostgreSQL Ledger

    Note over Client,Hub: Normal Operation (Receiving Events)
    Hub->>Client: Event issue.moved (seq 42)
    Note over Client,Hub: Network Partition / Laptop Lid Closed
    Client->>Client: Connection Lost - Activate Reconnecting Pill
    Note over Client,Hub: Network Restored
    Client->>Hub: Reconnect Handshake and Resume (last_seq 42)
    Hub->>DB: Query Activity Ledger WHERE seq > 42
    DB-->>Hub: Return Events [seq 43, 44, 45]
    Hub-->>Client: Replay Catch-Up Events [43, 44, 45]
    Client->>Client: Update State Store and Set Status Pill to Connected
```

Developer laptops routinely switch Wi-Fi networks, suspend, or renegotiate VPN tunnels. The 👍kanban web client handles transient drops automatically:
- **Exponential Backoff with Full Jitter:** Reconnection starts at `500ms` and doubles with full jitter up to a maximum `15-second` (`15000ms`) retry cap to prevent thundering herd reconnect storms.
- **Automatic SSE Fallback:** After `3` consecutive failed WebSocket attempts (`WS_FAILURES_BEFORE_SSE = 3`), the client automatically switches to Server-Sent Events (`/sse`).
- **Monotonic Event Sequence Catch-Up:** Every event includes a monotonically increasing `seq` integer so reconnecting clients request missed events since their last acknowledged `seq` without manual refreshes.
- **Visual Connection Pill:** A subtle status indicator reports live connectivity (`Connected`, `Reconnecting`, `Offline`).

![Board view showing real-time async agent gate countdowns, vetoed red indicator, and approved green badges](images/16-async-agent-gate-states.png)
