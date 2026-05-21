# 08 — WebSockets, gRPC, SSE, Long Polling

> Goal: real-time / bidirectional communication. Pick the right tool.

---

## 1. The problem

Plain HTTP is request-response. For "server pushes events to client" (chat, notifications, dashboards), you need something else.

---

## 2. The four options

### 2.1 Polling

Client periodically asks server "anything new?". Crude. Wasteful.

### 2.2 Long polling

Client makes a request; server *holds* the connection until something to send (or timeout). On response, client immediately re-issues.

Pros: no special protocol; works through every proxy.
Cons: lots of TCP/TLS setup overhead. Not great for chatty traffic.

### 2.3 Server-Sent Events (SSE)

One-way (server → client) over a single long-lived HTTP connection. Browser exposes `EventSource` API.

Pros: simple, HTTP-compatible, auto-reconnect.
Cons: one-way; one connection per page in some browsers (HTTP/2 mitigates).

Used for: live news feeds, stock tickers, server-pushed notifications.

### 2.4 WebSockets

Full-duplex over a long-lived TCP connection. Negotiated via HTTP `Upgrade` request.

Pros: bidirectional; very low per-message overhead.
Cons: stateful (each connection on a specific server); LB and connection management more complex.

Used for: chat, collaborative editors, multiplayer games.

---

## 3. WebSocket lifecycle

```
Client → Server: GET /ws HTTP/1.1
                 Upgrade: websocket
                 Connection: Upgrade
                 Sec-WebSocket-Key: ...
Server → Client: HTTP/1.1 101 Switching Protocols
                 Upgrade: websocket
                 Connection: Upgrade
                 Sec-WebSocket-Accept: ...

(connection now switched; bidirectional frames flow)
```

After upgrade, both sides send/receive *frames* at low overhead. Frames carry text or binary payloads.

WSocket is over TCP. There's also WS-over-TLS (WSS) for encryption.

---

## 4. Scaling WebSockets

Each connection is a long-lived TCP socket. Implications:
- One server can handle ~ 100k concurrent WS connections (with tuning). Past that, scale horizontally.
- LB must support WebSocket protocol (ALB does; some L4s need explicit config).
- A user's connection is tied to one server. If the server dies, client reconnects (potentially to a different server).
- Broadcasting a message to many users → fan-out via Redis pub/sub or Kafka, with each server publishing to its connected users.

Pattern:
```
Client ↔ WebSocket server ←→ Redis pub/sub ←→ Other WebSocket servers ↔ Other clients
```

---

## 5. gRPC

Google's RPC framework. Built on HTTP/2 (so multiplexing) + Protocol Buffers (binary, schema-defined).

```proto
service UserService {
    rpc GetUser(GetUserRequest) returns (User);
    rpc StreamUsers(StreamRequest) returns (stream User);
    rpc UploadFiles(stream UploadChunk) returns (UploadResult);
    rpc Chat(stream ChatMessage) returns (stream ChatMessage);
}
```

Four call patterns:
- **Unary**: one request, one response.
- **Server streaming**: one request, many responses.
- **Client streaming**: many requests, one response.
- **Bidirectional streaming**: full duplex.

Pros: efficient binary protocol, generated client SDKs in many languages, streaming, deadlines, cancellations.
Cons: not browser-friendly without grpc-web; harder to debug (binary).

Used for **service-to-service** communication in microservices. Browser-facing APIs typically remain REST/JSON or GraphQL.

---

## 6. Choosing

| Use case | Pick |
|---|---|
| Browser ↔ server, real-time chat / collab | WebSocket |
| Server → browser, live updates | SSE (simple) or WebSocket |
| Service ↔ service, low latency | gRPC |
| Service ↔ service, simple | REST/JSON |
| Service ↔ service, type-safe + browsers | GraphQL |
| Mobile ↔ server | gRPC or REST |
| File upload / streaming | gRPC streaming or HTTP/1.1 chunked |

---

## 7. Aspects to know

- [x] Polling / long polling / SSE / WebSocket — when each
- [x] WebSocket handshake and frame model
- [x] Scaling WebSockets (Redis pub/sub fan-out)
- [x] gRPC: 4 call patterns
- [x] gRPC vs REST vs GraphQL — trade-offs
- [x] Connection state management

---

**Next:** [09-storage-relational](../09-storage-relational/)
