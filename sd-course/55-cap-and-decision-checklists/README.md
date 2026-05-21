# 55 — Decision Checklists

> Quick reference for "which option do I pick?" — the most common HLD decisions.

---

## 1. Storage decision tree

| Need | Choose |
|---|---|
| Transactional, joins, structured | Postgres / MySQL |
| Schema-flexible, hierarchical | MongoDB / DynamoDB documents |
| Massive write scale, time-series | Cassandra / Bigtable |
| Key-value, blazing fast | Redis / Memcached / DynamoDB |
| Full-text search | Elasticsearch / Postgres FTS |
| Blobs / images / videos | S3 / GCS |
| Analytics / OLAP | Snowflake / BigQuery / ClickHouse |
| Graph traversal | Neo4j |
| Time-series | InfluxDB / TimescaleDB |
| Vector / semantic search | Pinecone / pgvector / Weaviate |

---

## 2. Communication decision

| Need | Choose |
|---|---|
| Browser ↔ server REST | HTTP + JSON |
| Browser ↔ server real-time | WebSocket |
| Browser ↔ server push only | SSE |
| Server ↔ server low latency | gRPC |
| Async / decoupled | Kafka / RabbitMQ / SQS |
| Browser, rich queries | GraphQL |

---

## 3. Caching decision

| Need | Choose |
|---|---|
| Per-app cache | Caffeine (Java) / in-memory |
| Shared cache | Redis cluster |
| Edge caching | CDN |
| Database-driven cache | DB query cache (built-in) |

---

## 4. Consistency decision

| Need | Choose |
|---|---|
| Bank account / payment | Strong consistency (Postgres + transactions) |
| Social timeline | Eventual consistency |
| Counter / view count | Eventual + periodic flush |
| User profile read | Read-your-writes consistency |
| Search results | Eventually consistent index |

---

## 5. Scaling decision

| Bottleneck | Fix |
|---|---|
| Single DB write throughput | Shard by key |
| Single DB read throughput | Read replicas / cache |
| App server CPU | Horizontal scale (more instances) |
| Single hot key in cache | Replicate hot key / local cache |
| Cross-region latency | CDN / regional replicas |
| Massive image bandwidth | CDN |
| Slow analytics on OLTP | Replicate to warehouse |

---

## 6. Reliability checklist

For any production service:
- [ ] Health checks (liveness + readiness)
- [ ] Timeouts on every external call
- [ ] Retries with exponential backoff
- [ ] Circuit breaker
- [ ] Bulkhead / rate limit on downstreams
- [ ] Graceful degradation
- [ ] Idempotency on writes
- [ ] Dead letter queue for failed messages
- [ ] Multi-AZ deployment
- [ ] Automated rollback path
- [ ] Backups + tested restores
- [ ] Tracing + metrics + structured logs
- [ ] Alerts on the four Golden Signals
- [ ] Runbooks for common incidents

---

## 7. Common interview tradeoffs to verbalize

- "Cassandra has higher write throughput than Postgres but no joins; we'll denormalize."
- "We'll cache aggressively (90% hit rate target) at the cost of staleness up to TTL."
- "Sharding by user_id keeps a user's data co-located but creates hot users; mitigate with cache."
- "Eventual consistency on the timeline is acceptable; users will see a friend's post within seconds."
- "We'll use SQS for asynchronous email; if it fails we'll DLQ + retry. Loss of the message has limited business impact."

Saying these out loud is what gets you hired.

---

**Next:** [56-roadmap-and-mock-interviews](../56-roadmap-and-mock-interviews/)
