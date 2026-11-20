# [Architectural] Real-Time Web and WebSocket Architecture

## Overview

Modern software engineering teams collaborate concurrently across distributed locations. When one developer moves a card on the Kanban board, adds a comment, or when an autonomous AI agent updates a verification gate, all team members viewing the project must see the update instantly without manual page refreshes.

👍kanban implements a high-performance **Real-Time WebSocket Hub** (`kanban/realtime/hub.py` and `kanban/api/ws.py`) delivering sub-50ms event fan-out across browser clients and autonomous agents.

---

## WebSocket Hub Architecture

```mermaid
flowchart TD
    subgraph Clients["Subscribed Clients"]
        Browser["Browser Clients (Chrome / Firefox / Safari)"]
        Agents["Autonomous Agents & IDE Integrations"]
    end

    subgraph Gateway["WebSocket Ingress (/ws/v1)"]
        Ingress["FastAPI WebSocket Handler<br/>- Origin header CORS check<br/>- Session cookie / Bearer token resolution<br/>- 16-connection limit per principal"]
    end

    subgraph Router["Realtime Hub Event Router"]
        Hub["Hub Event Router (kanban/realtime/hub.py)<br/>- Channels: workspace:{id}, project:{id}, issue:{id}<br/>- RLS permission-filtered fanout<br/>- Non-blocking async backpressure queues"]
    end

    subgraph Surfaces["Live UI Surfaces"]
        BoardUI["Board View: Instant Card Moves (<12ms)"]
        DrawerUI["Ticket Drawer: Live Activity & Gate Timers"]
        StickyUI["Stickies Grid: Collaborative Autosave"]
    end

    Browser --> Ingress
    Agents --> Ingress
    Ingress --> Hub
    Hub --> BoardUI
    Hub --> DrawerUI
    Hub --> StickyUI
```

![Responsive Tablet and Mobile Layout with Live Realtime Updates](images/30-responsive-tablet-layout.png)

---

## Connection Security and Rate-Limiting Controls

WebSockets establish persistent, bidirectional TCP connections that can be abused for denial-of-service (DoS) or unauthorized event eavesdropping if not hardened properly.

### 1. Strict Origin and CSRF Validation
During the initial WebSocket upgrade handshake (`GET /ws/v1`), the server validates the incoming `Origin` header against configured allowed hosts. Requests from untrusted origins are immediately rejected with HTTP 403 Forbidden.

### 2. Session Authentication and Privilege Resolution
- WebSocket connections authenticate using encrypted session cookies (`__Host-kb_session`) or scoped Bearer API tokens.
- Anonymous WebSocket connections are strictly forbidden.
- When an authenticated connection opens, the hub resolves the user's principal ID, active tenant workspace, and project memberships.

### 3. Maximum 16 Concurrent Connections per Principal
To prevent browser tab flooding or malicious connection exhaustion:
- The `ConnectionManager` tracks open sockets by `principal_id`.
- If an individual user or service principal attempts to establish more than 16 concurrent WebSocket connections, excess connection requests are rejected with status code `4429 Too Many Connections`.

---

## Channel Subscription and Event Model

Clients subscribe to targeted channels based on their active view, minimizing unnecessary network traffic:

| Channel Pattern | Granularity | Typical Subscribers | Broadcast Events |
| :--- | :--- | :--- | :--- |
| **`workspace:{workspace_id}`** | Workspace | All active workspace members | Project creation, system announcements, sticky note grid updates. |
| **`project:{project_id}`** | Project | Users viewing board or issue list | `ISSUE_MOVED`, `ISSUE_CREATED`, `CYCLE_ACTIVATED`, `MODULE_UPDATED`. |
| **`issue:{issue_id}`** | Ticket | Users viewing Ticket Peek Drawer | `COMMENT_ADDED`, `GATE_STATUS_CHANGED`, `ASSIGNEE_UPDATED`. |

### Core Broadcast Events

- **`ISSUE_MOVED`:** Dispatched when a card changes state or swimlane position. Transmits the updated state ID, previous state ID, sort rank, and the operator who initiated the move.
- **`GATE_STATUS_CHANGED`:** Broadcasts async agent gate transitions (`pending_agent_gate`, `vetoed`, `approved`) allowing the board to update countdown timers and animate spring snap-backs in real time.
- **`STICKY_UPDATED`:** Broadcasts real-time color changes, text edits, or promotion events on the stickies masonry grid.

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
    Hub->>Client: Event: ISSUE_MOVED (seq: 42)
    Note over Client,Hub: Network Partition / Laptop Lid Closed
    Client->>Client: Connection Lost! Activate Reconnecting Pill
    Note over Client,Hub: Network Restored
    Client->>Hub: Reconnect Handshake & Resume (last_seq: 42)
    Hub->>DB: Query Activity Ledger WHERE seq > 42
    DB-->>Hub: Return Events [seq: 43, 44, 45]
    Hub-->>Client: Replay Catch-Up Events [43, 44, 45]
    Client->>Client: Update State Store & Set Status Pill to Connected
```

Network connections in modern development environments (laptops switching networks, sleep states, VPN renegotiation) are inherently unstable.

The 👍kanban web client implements robust reconnection resilience:
- **Exponential Backoff with Jitter:** On connection loss, the client attempts reconnection starting at 500ms, doubling up to a maximum 10-second cap with random jitter to prevent connection storms.
- **Event Sequence Numbers:** Every event payload includes a monotonically increasing `seq` integer. On reconnect, the client requests missed events since its last acknowledged sequence number, guaranteeing zero missed updates.
- **Visual Connection Pill:** A discrete indicator in the UI status bar displays real-time WebSocket connectivity (`Connected`, `Reconnecting`, `Offline`).

![Async Agent Gate States with Live Realtime Timers](images/16-async-agent-gate-states.png)
