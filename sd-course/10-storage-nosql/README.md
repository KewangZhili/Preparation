# 10 — NoSQL Families

> Goal: classify NoSQL stores by data model and use case.

---

## 1. The four families

| Family | Examples | Data model | Best for |
|---|---|---|---|
| **Key-value** | Redis, Memcached, DynamoDB, Riak | `key → value` (any blob) | Caches, sessions, simple lookups |
| **Document** | MongoDB, Couchbase, DynamoDB | JSON / BSON documents | Schema-flexible, nested data |
| **Wide-column** | Cassandra, HBase, Bigtable | Rows with arbitrary columns; row+column indexed | Time series, write-heavy at scale |
| **Graph** | Neo4j, Neptune, JanusGraph | Nodes + edges with properties | Social, recommendation, knowledge graph |

Plus specialized:
- **Search**: Elasticsearch, OpenSearch (inverted index).
- **Time-series**: InfluxDB, TimescaleDB, Prometheus.
- **Vector**: Pinecone, Weaviate, pgvector (for ML embeddings).

---

## 2. Why NoSQL exists

Relational + ACID = expensive at huge scale. NoSQL trades:
- ACID → BASE (Basically Available, Soft state, Eventually consistent).
- Joins → denormalize.
- Schema rigidity → flexible.
- Vertical scale → horizontal scale via sharding.

Most NoSQL stores are designed for horizontal scaling out of the box.

---

## 3. Document stores (MongoDB-style)

```json
// users collection
{
  "_id": "u123",
  "name": "Alice",
  "email": "alice@example.com",
  "addresses": [
    { "street": "...", "city": "..." },
    { "street": "...", "city": "..." }
  ]
}
```

- Each document is JSON-ish; no rigid schema.
- Index by any field.
- Aggregation pipelines for complex queries.
- Single-document operations are atomic; cross-document transactions limited (MongoDB 4.0+ has multi-doc tx).

Use when:
- Data is hierarchical (a user with embedded addresses).
- Schema evolves frequently.
- Joins are rare.

---

## 4. Wide-column (Cassandra-style)

Logical model: `(partition_key, clustering_key) → row`. Rows in the same partition share a node.

```cql
CREATE TABLE messages (
    user_id bigint,
    timestamp timestamp,
    content text,
    PRIMARY KEY (user_id, timestamp)
) WITH CLUSTERING ORDER BY (timestamp DESC);
```

Queries:
- "Get last N messages for user 42" — `SELECT * WHERE user_id = 42 ORDER BY timestamp DESC LIMIT N`. Fast.
- "Search messages globally by content" — bad fit; use Elasticsearch.

Cassandra:
- Linearly scalable writes (~10k/sec per node).
- Tunable consistency (per-query).
- No joins; design queries first, schema second.

Use for: time-series, IoT, large-scale append-heavy logs.

---

## 5. Graph (Neo4j-style)

Nodes + edges with properties. Query language: Cypher.

```cypher
MATCH (a:Person)-[:FRIEND]->(b:Person)-[:FRIEND]->(c:Person)
WHERE a.name = 'Alice'
RETURN c
```

Use for:
- Social graph (friends, followers).
- Recommendation engines (user-item bipartite).
- Knowledge graphs.
- Fraud detection (connection patterns).

Specialized; rarely the primary store. Often a sidecar to a relational DB.

---

## 6. The "polyglot persistence" pattern

Modern systems use multiple stores for different needs:
- **Postgres** — primary OLTP.
- **Redis** — cache + sessions.
- **Elasticsearch** — search.
- **S3** — large blobs.
- **Kafka** — event log.
- **DynamoDB / Cassandra** — high-volume NoSQL data.
- **Neo4j** — graph queries.

Each picked for its sweet spot. Module 30+ HLDs use this constantly.

---

## 7. Aspects to know

- [x] Four NoSQL families
- [x] Document store: schema-flexibility, nested data
- [x] Wide-column: partition + clustering key, write scale
- [x] Graph: traversal-first model
- [x] Polyglot persistence
- [x] When NOT to use NoSQL (small scale + need joins/transactions → Postgres)

---

**Next:** [11-storage-key-value](../11-storage-key-value/)
