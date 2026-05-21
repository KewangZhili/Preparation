# 04 — OSI / TCP/IP, TCP vs UDP, Sockets

> Goal: read a Wireshark trace, decide TCP vs UDP, understand what your service's network stack actually does.

---

## 1. The OSI 7-layer model (and why we use TCP/IP's 4)

OSI layers (top to bottom):
- 7 Application — HTTP, gRPC, SMTP, WebSockets.
- 6 Presentation — TLS, encryption, compression.
- 5 Session — connection management. (Often merged with 6/7.)
- 4 Transport — TCP, UDP. End-to-end reliability.
- 3 Network — IP. Routing.
- 2 Data Link — Ethernet, MAC, ARP. Same-segment.
- 1 Physical — wires, signals, radio.

The TCP/IP model collapses this into 4 layers (Application, Transport, Internet, Link). For this course, OSI is the reference model; TCP/IP is what's deployed.

---

## 2. TCP — connection-oriented reliable byte stream

TCP guarantees:
- **Reliable**: lost packets retransmitted; corrupted detected.
- **Ordered**: bytes delivered in order.
- **Stream**: no message boundaries; bytes arrive eventually.

Cost: connection setup (3-way handshake), congestion control (slow ramp), buffer overhead per connection (~ 64 KB).

TCP is the default for any service where bytes must arrive intact: HTTP, databases, RPC.

### 2.1 The 3-way handshake

```
Client                              Server
  | --- SYN, seq=x ---------------> |
  | <--- SYN-ACK, seq=y, ack=x+1 -- |
  | --- ACK, ack=y+1 -------------> |
  |                                 |
  Connection established.
```

Adds 1 RTT before any data flows. With TLS (module 05), add another 1–2 RTT. This is why CDN edges + connection reuse matter.

### 2.2 Congestion control

TCP starts slow (slow start) and ramps up. Common algorithms: Cubic (Linux default), BBR (Google).

Practical impact: on long-RTT links (US-Asia, ~200ms), short-lived connections never reach full bandwidth. Reuse connections.

---

## 3. UDP — connectionless datagrams

UDP guarantees: nothing. Each packet is a datagram with a header. Lossy. Out-of-order possible.

Trade: no setup, no flow control, lower latency, smaller per-packet overhead.

Used for:
- DNS (one query, one response, retry on app layer).
- Voice / video streaming (loss tolerable, latency critical).
- Game traffic.
- QUIC (HTTP/3) — built atop UDP for connection migration / 0-RTT.

You build your own reliability on top of UDP if needed (RTP, DTLS, QUIC).

---

## 4. TCP vs UDP — decision

| Need | Pick |
|---|---|
| Bytes must arrive in order | TCP |
| Single small message, retries OK | UDP (or HTTP) |
| Very low latency, occasional loss OK | UDP |
| Fast connection setup, mobile networks | UDP-based (QUIC / HTTP/3) |
| HTTP / gRPC / DB | TCP |

For modern web services, TCP is the default. Some internal systems use UDP when latency dominates.

---

## 5. Ports and sockets

Each connection: `(srcIP, srcPort, dstIP, dstPort, protocol)` — the 5-tuple uniquely identifies a connection.

Server listens on a well-known port (HTTP 80, HTTPS 443, SSH 22, Redis 6379). Client uses an ephemeral port (random, > 1024).

A single server can have **65k** concurrent connections per source IP × port pair. Past that you need multiple ports / IPs.

---

## 6. NAT and firewalls

**NAT (Network Address Translation)** rewrites IPs/ports as packets cross a boundary. Most home networks. Causes problems for incoming connections (you can't easily reach a NATed peer from outside).

**Firewalls** block by 5-tuple. Stateful firewalls track connections.

In cloud environments, security groups / network ACLs serve as firewalls. Always check ingress / egress rules when "the connection won't establish".

---

## 7. Aspects to know

- [x] OSI vs TCP/IP layers
- [x] TCP 3-way handshake; impact on latency
- [x] TCP congestion control basics
- [x] UDP semantics and use cases
- [x] When to use which
- [x] 5-tuple, ports, ephemeral ports
- [x] NAT, firewalls
- [x] HTTP/3 (QUIC) — recognize

---

**Next:** [05-networking-http-https-tls](../05-networking-http-https-tls/)
