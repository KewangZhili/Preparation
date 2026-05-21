# System Design — Comprehensive Course (HLD + LLD + Networks)

A from-scratch, exhaustive, notes-style course on **system design**, taught in three layers:

1. **Networks + fundamentals** — the OSI stack, TCP/UDP, HTTP/HTTPS, DNS, CDNs, load balancing. You can't design distributed systems without understanding what's underneath.
2. **HLD (High-Level Design)** — distributed-systems concepts (CAP, replication, consensus, queues, caches), then 12 canonical case studies (URL shortener, Twitter feed, Uber, YouTube, etc.).
3. **LLD (Low-Level Design)** — SOLID + design patterns, then 10 canonical case studies (parking lot, vending machine, splitwise, LRU cache, etc.).

The endgame: you can design any system in an interview or in real engineering work, talk through tradeoffs at the architectural level *and* the class-design level, and back your numbers with back-of-envelope math.

---

## Course map

### Part I — Foundations

| # | Topic |
|---|---|
| [00](./00-getting-started/) | Getting started: how to use this course |
| [01](./01-fundamentals/) | Fundamentals: scaling vertical/horizontal, stateless/stateful, the design vocabulary |
| [02](./02-latency-throughput-cap-pacelc/) | Latency / throughput / availability; CAP and PACELC |
| [03](./03-back-of-envelope/) | Back-of-envelope estimation: numbers every developer should know |

### Part II — Networking (the layer below your service)

| # | Topic |
|---|---|
| [04](./04-networking-osi-tcp-udp/) | OSI / TCP/IP, TCP vs UDP, sockets |
| [05](./05-networking-http-https-tls/) | HTTP/1.1 → HTTP/3, HTTPS, TLS handshake, cookies, CORS |
| [06](./06-networking-dns-cdn/) | DNS resolution, caching, CDNs (push/pull) |
| [07](./07-networking-load-balancing/) | L4 vs L7 LB, algorithms, sticky sessions, anycast |
| [08](./08-networking-websockets-grpc/) | WebSockets, gRPC, server-sent events, long polling |

### Part III — Storage

| # | Topic |
|---|---|
| [09](./09-storage-relational/) | Relational (Postgres, MySQL): ACID, normalization, indexing, EXPLAIN |
| [10](./10-storage-nosql/) | NoSQL families (document, wide-column, graph) |
| [11](./11-storage-key-value/) | Key-value (Redis, Memcached, DynamoDB) |
| [12](./12-storage-cache/) | Caching strategies: cache-aside, write-through, write-back, invalidation |
| [13](./13-storage-search-indexes/) | Search: Elasticsearch, inverted indexes, ranking |
| [14](./14-storage-blob/) | Blob/object stores (S3, GCS), CDN integration |
| [15](./15-storage-data-warehouses/) | OLAP, data warehouses (Snowflake, BigQuery), columnar storage |

### Part IV — Distributed-systems building blocks

| # | Topic |
|---|---|
| [16](./16-replication-partitioning/) | Replication (sync/async, leader-follower, multi-leader), sharding/partitioning |
| [17](./17-consensus-leader-election/) | Consensus (Paxos, Raft), leader election, gossip |
| [18](./18-distributed-transactions/) | 2PC, saga, idempotency, exactly-once illusions |
| [19](./19-message-queues-kafka/) | Kafka, RabbitMQ, SQS — when/why/how |

### Part V — Service architecture

| # | Topic |
|---|---|
| [20](./20-microservices-monolith/) | Monolith vs microservices, when each wins |
| [21](./21-api-design/) | REST, GraphQL, gRPC; versioning; pagination; idempotency |
| [22](./22-event-driven/) | Event-driven architecture, event sourcing, CQRS |
| [23](./23-serverless-edge/) | Serverless, edge functions, cold starts |

### Part VI — Operations

| # | Topic |
|---|---|
| [24](./24-observability/) | Logging, metrics, traces, SLO/SLI/SLA |
| [25](./25-security-authn-authz/) | OAuth2, JWT, authn vs authz, secrets management |
| [26](./26-rate-limiting-throttling/) | Token bucket, leaky bucket, distributed rate limiting |
| [27](./27-resilience-circuit-breaker/) | Retries, exponential backoff, bulkheads, circuit breakers |
| [28](./28-deployment-ci-cd/) | CI/CD, blue-green, canary, feature flags |
| [29](./29-containers-kubernetes/) | Containers, K8s primitives, scaling |

### Part VII — HLD case studies

| # | Topic |
|---|---|
| [30](./30-hld-template/) | The standard HLD interview template |
| [31](./31-hld-url-shortener/) | URL shortener (bit.ly) |
| [32](./32-hld-twitter-feed/) | Twitter / X feed |
| [33](./33-hld-chat-whatsapp/) | Chat / WhatsApp |
| [34](./34-hld-uber-cab/) | Uber / ride-hailing |
| [35](./35-hld-youtube-netflix/) | YouTube / Netflix video streaming |
| [36](./36-hld-instagram-feed/) | Instagram feed + stories |
| [37](./37-hld-rate-limiter/) | Distributed rate limiter |
| [38](./38-hld-payment-system/) | Payment / wallet |
| [39](./39-hld-search-autocomplete/) | Search autocomplete |
| [40](./40-hld-distributed-cache/) | Distributed cache (Redis cluster) |
| [41](./41-hld-notification-service/) | Notification system |
| [42](./42-hld-collab-doc/) | Collaborative document editor (Google Docs) |

### Part VIII — LLD

| # | Topic |
|---|---|
| [43](./43-lld-fundamentals/) | LLD interview model + how to think |
| [44](./44-lld-solid-design-patterns/) | SOLID + the design patterns you actually use |
| [45](./45-lld-parking-lot/) | Parking lot |
| [46](./46-lld-elevator/) | Elevator system |
| [47](./47-lld-vending-machine/) | Vending machine |
| [48](./48-lld-library-mgmt/) | Library management |
| [49](./49-lld-splitwise/) | Splitwise |
| [50](./50-lld-snake-ladder/) | Snake and ladder |
| [51](./51-lld-tic-tac-toe/) | Tic-tac-toe |
| [52](./52-lld-logger/) | Multi-level logger |
| [53](./53-lld-cache-lru-lfu/) | LRU / LFU cache (with class design) |
| [54](./54-lld-rate-limiter/) | Rate limiter classes (token bucket / sliding window) |

### Part IX — Putting it together

| # | Topic |
|---|---|
| [55](./55-cap-and-decision-checklists/) | Decision checklists for every common tradeoff |
| [56](./56-roadmap-and-mock-interviews/) | Roadmap + mock interview drills |

---

## How to use this course

- **Read in order.** Modules 01–29 are the foundation. HLD case studies (30–42) draw on all of them. LLD (43–54) is more standalone but reinforces the OOP modules of the Java/Rust courses.
- **Practice on real systems.** After each HLD module, sketch the diagram on paper. After each LLD module, code the solution in Java *or* Rust.
- **The numbers matter.** Module 03 (back-of-envelope) is the unsung hero. Re-read it monthly.

Start at [00-getting-started](./00-getting-started/).
