---
name: realtime-websockets
description: Use when building real-time features: WebSockets, Server-Sent Events, live dashboards, notifications.
---

# Realtime Websockets

## Rules
1. Choose the simplest transport: SSE for one-way server-to-client updates, WebSockets for two-way, polling for rare updates.
2. Authenticate on connect (token in handshake) and authorize every channel/room subscription.
3. Define a typed message envelope (`type`, `payload`, `id`) and validate incoming messages.
4. Implement heartbeat/ping-pong, reconnect with exponential backoff, and resume from the last event id.
5. Limit message size, rate per connection, and connections per user.
6. Scale horizontally with a pub/sub backplane (Redis) so all instances broadcast to all clients.
7. Clean up on disconnect (subscriptions, timers, memory).
8. Degrade gracefully when the connection drops: show status, queue or refetch on reconnect.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
