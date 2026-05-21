# 24 — Observability: Logs, Metrics, Traces

> Goal: know what your system is doing in production.

---

## 1. The three pillars

- **Logs** — discrete events. Free-form text or structured JSON.
- **Metrics** — numerical aggregates over time. Counters, gauges, histograms.
- **Traces** — end-to-end request flow across services.

You need all three. Each answers different questions.

---

## 2. Logs

Structured logging (JSON) per line:
```json
{"ts":"2024-01-15T10:00:00Z","level":"INFO","service":"api","trace_id":"abc","msg":"order placed","order_id":42,"user_id":7}
```

Pipeline:
```
App → stdout → Log agent (Fluentd / Filebeat / Vector) → Aggregator (Elasticsearch / Loki / Splunk / Datadog)
```

Query later via Kibana / Grafana / Splunk.

Levels: ERROR, WARN, INFO, DEBUG, TRACE. Production defaults INFO. Sample DEBUG for high-volume services.

Don't log PII / secrets. Don't log every request body — too expensive at scale.

---

## 3. Metrics

Numerical, aggregated, over time.

Types (Prometheus model):
- **Counter**: monotonically increasing. `requests_total{path="/orders",status="200"}`.
- **Gauge**: arbitrary number. `cpu_usage_percent`.
- **Histogram**: distribution; bucketed. `request_duration_seconds_bucket`.
- **Summary**: percentiles (computed client-side).

The four Golden Signals (Google SRE):
- **Latency**: p50, p95, p99 of request duration.
- **Traffic**: requests/sec.
- **Errors**: error rate.
- **Saturation**: how full is the system (queue depth, CPU, etc.).

Tools:
- **Prometheus** + **Grafana** — open-source standard. Pull-based.
- **Datadog**, **New Relic** — managed, push-based.
- **CloudWatch**, **Stackdriver** — cloud-native.

---

## 4. Traces

A trace = end-to-end record of a request. Composed of **spans** (each span = one unit of work).

```
trace_id: abc
├── span: API Gateway (5ms)
└── span: api-service (45ms)
    ├── span: db.query users (10ms)
    ├── span: cache.get session (1ms)
    └── span: payment-service (30ms)
        └── span: stripe.charge (25ms)
```

Standards:
- **OpenTelemetry** — vendor-neutral. Now THE standard.
- Older: Jaeger, Zipkin (still widely used).

Each span carries trace ID, parent span ID, attributes, events. Traces let you debug "why was this request slow?" across services.

Trace context propagated via HTTP headers (`traceparent`, `tracestate` for W3C standard).

---

## 5. SLO / SLI / SLA

- **SLI** (Service Level Indicator): a measured metric. "% of requests with latency < 200ms".
- **SLO** (Service Level Objective): a target on the SLI. "99.9% of requests < 200ms over 30 days".
- **SLA** (Service Level Agreement): contractual commitment, usually with refunds. SLA < SLO < what you actually deliver.

**Error budget**: 100% - SLO. If SLO is 99.9%, error budget is 0.1% = ~ 43 minutes of downtime / month. Spend it on risky deploys, experimentation. When budget is depleted, freeze.

---

## 6. Alerting

Rules of thumb:
- Alert on **symptoms** (user-visible), not causes (a CPU spike alone is rarely alertable).
- **Tunable**: false positives erode trust.
- **Actionable**: a page should have a runbook.
- **Few**: < 5 pages/week sustained.

Alert on the four Golden Signals + custom business metrics (orders/sec collapsed → page).

---

## 7. Distributed tracing in practice

Pattern with OpenTelemetry:
```
[ Service A: instrument with OTel SDK ]
       │
       │ traceparent: 00-abc-span1-01
       ▼
[ Service B: extracts header; creates child span ]
       │
       │ traceparent: 00-abc-span2-01
       ▼
[ Service C: extracts; records DB call as span ]
       
Spans flushed → OTel Collector → Backend (Jaeger / Tempo / Datadog APM)
```

Each backend renders the trace as a Gantt chart. Find slow spans → optimize.

---

## 8. Cost vs signal tradeoff

Logs: $$$ at high volume (TB/day at scale). Sample / drop noisy logs.
Metrics: cheap (low cardinality). Watch out for high-cardinality labels (user_id explosion).
Traces: medium. Sample (e.g., 1% of all + 100% of slow / errored).

---

## 9. Aspects to know

- [x] Logs / metrics / traces — when each
- [x] Structured logging
- [x] Prometheus model (counter, gauge, histogram)
- [x] The four Golden Signals
- [x] OpenTelemetry standard
- [x] SLO / SLI / SLA / error budget
- [x] Alert design (symptoms, actionable, few)
- [x] Cost / signal tradeoff

---

**Next:** [25-security-authn-authz](../25-security-authn-authz/)
