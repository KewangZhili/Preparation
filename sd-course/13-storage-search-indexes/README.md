# 13 — Search and Inverted Indexes

> Goal: how Elasticsearch / Lucene work; how to design search for your service.

---

## 1. The inverted index

For a corpus of documents, an inverted index maps **term → list of documents containing it**:
```
"apple"  → [doc1, doc5, doc23]
"orange" → [doc1, doc11, doc23]
"juice"  → [doc5, doc11]
```

Query "apple AND juice" = intersection of postings lists.

This structure (with sparse encoding, compression, etc.) is what powers full-text search.

---

## 2. Lucene / Elasticsearch / OpenSearch

**Lucene** — the underlying Java library.
**Elasticsearch** / **OpenSearch** — distributed wrappers around Lucene with REST API, sharding, replication.

Common usage:
- Index documents (JSON).
- Query with Boolean / phrase / fuzzy / wildcard.
- Get scored, paginated results.

Sharding: index split into N shards; each shard has replicas. Search broadcasts to all shards, merges results.

---

## 3. The pipeline

When a document is indexed:
1. **Analyzer** breaks text into tokens (lowercase, remove stopwords, stem, etc.).
2. Each token added to the inverted index for the document.
3. Document stored (optional) for retrieval / highlighting.

When a query comes:
1. Query analyzed (same analyzer).
2. Postings looked up.
3. Results scored (BM25, TF-IDF).
4. Top-K returned.

---

## 4. Scoring — BM25

The default ranking function in Elasticsearch. Roughly:

`score(doc, query) = sum over term t in query of:`
`  IDF(t) × ((tf(t, doc) × (k+1)) / (tf(t, doc) + k × (1 - b + b × len(doc) / avg_len)))`

- IDF (inverse document frequency) — rare terms weigh more.
- TF (term frequency) — more occurrences in doc → higher score (with diminishing returns).
- Length normalization — short docs preferred over long.

Custom scoring for business needs (recency boost, popularity boost, etc.).

---

## 5. Common query types

```json
// Match query (full-text)
{ "match": { "title": "apple juice" } }

// Term query (exact, no analysis)
{ "term": { "status": "published" } }

// Boolean
{ "bool": { "must": [...], "filter": [...], "should": [...] } }

// Phrase
{ "match_phrase": { "title": "apple juice" } }

// Range
{ "range": { "price": { "gte": 10, "lte": 100 } } }

// Aggregation
{ "aggs": { "by_category": { "terms": { "field": "category" } } } }
```

---

## 6. When to use Elasticsearch

- Full-text search (search bar in your app).
- Log search (Kibana, ELK stack).
- Autocomplete (with edge n-grams).
- Faceted search (e-commerce filters).
- Analytics dashboards (aggregations).

NOT for:
- Primary storage — ES is a derived view of your DB. Loss of ES is non-fatal; rebuild from source.
- Strong consistency — ES has eventual consistency.
- Heavy writes with strong durability — too expensive.

---

## 7. Architecture pattern

```
[ Postgres (source of truth) ]
        │
        │ (CDC / Kafka / change feed)
        ▼
[ Elasticsearch (search index) ]
        ▲
        │ (queries)
        │
[ App ]
```

Source of truth is your relational DB. Elasticsearch is a *secondary index* updated asynchronously.

---

## 8. Other search options

- **Postgres full-text search** (`tsvector`, `tsquery`) — built into Postgres; fine for moderate scale (millions of docs).
- **Algolia** / **Meilisearch** — managed search; simpler than ES.
- **Vector search** — for semantic search (embeddings). Pinecone, pgvector, Weaviate, OpenSearch's k-NN plugin.

For < 10M documents and simple queries, Postgres full-text is often enough. Don't reach for ES until needed.

---

## 9. Aspects to know

- [x] Inverted index
- [x] Analyzer pipeline
- [x] BM25 / TF-IDF scoring
- [x] Common query types (match, term, bool, phrase, range)
- [x] Elasticsearch sharding and replication
- [x] CDC / async indexing pattern
- [x] When to use ES vs Postgres FTS vs vector search

---

**Next:** [14-storage-blob](../14-storage-blob/)
