# WebSocket Architecture

WebSockets provide a persistent, bidirectional connection between a client and server. They are useful when the server needs to push updates without waiting for the client to poll.

## Typical Flow

```text
Client
  -> HTTP upgrade request
  -> authenticated WebSocket connection
  -> subscribe to channels or rooms
  -> send and receive messages
  -> heartbeat, reconnect, and cleanup
```

## Good Use Cases

- Chat and collaboration.
- Live dashboards.
- Multiplayer or shared-state experiences.
- Notifications where low latency matters.
- Progress updates for long-running jobs.

## Core Design Choices

| Concern | Decision to make |
|---|---|
| Authentication | Validate identity during connection setup and re-check permissions for sensitive actions. |
| Message format | Use structured JSON or a compact protocol with explicit message types. |
| Routing | Decide whether messages are direct, room-based, topic-based, or broadcast. |
| State | Keep connection state minimal and recoverable after reconnect. |
| Scaling | Use a shared broker or pub/sub layer when multiple server instances need to broadcast. |

## Connection Lifecycle

1. Client opens the socket.
2. Server authenticates and registers the connection.
3. Client subscribes to relevant channels.
4. Server sends events as state changes.
5. Heartbeats detect stale connections.
6. Cleanup removes disconnected clients from memory.
7. Client reconnects and resynchronizes missed state.

## Failure Modes

- Connections silently die without heartbeat detection.
- A server restart loses in-memory subscriptions or unsent messages.
- Broadcast loops send events to users without permission.
- One slow client causes queues to grow.
- Reconnect storms overload the service after an outage.

## Practical Patterns

- Treat WebSocket messages as API contracts.
- Keep message handlers small and permission-aware.
- Add heartbeat and idle timeouts.
- Use durable state or replay endpoints for important missed events.
- Put limits on per-connection queues and message size.

## Portfolio Relevance

WebSocket architecture demonstrates realtime thinking: connection state, fanout, recovery, permissions, and operational behavior under many concurrent clients.
