# 23 — Serverless and Edge Compute

> Goal: when "no servers" actually wins, and when it doesn't.

---

## 1. Serverless basics

You upload code. The cloud provider runs it on demand. You pay per invocation + execution time. No server management.

Examples:
- **AWS Lambda**, **Google Cloud Functions**, **Azure Functions**.
- **Cloudflare Workers** (edge), **Fastly Compute@Edge**.

Triggers: HTTP, queue messages, scheduled, file upload, DB change.

---

## 2. Pros

- **Zero ops**: no servers, autoscaling.
- **Pay per use**: 0 calls = $0. Great for spiky / unpredictable workloads.
- **Fast time-to-deploy**: write function, push, live.
- **Built-in event integrations** (S3 PUT → Lambda; SQS → Lambda; etc.).

---

## 3. Cons

- **Cold starts**: a function not recently invoked has to start its container — adds 100ms–10s. JVM cold starts especially bad. Mitigations: provisioned concurrency, snapshot startup (SnapStart), GraalVM native-image.
- **Limits**: max execution time (15 min on Lambda), memory limits, no persistent state.
- **Vendor lock-in**: each provider's API is different.
- **Cost at scale**: above ~50% utilization of an equivalent VM, Lambda is more expensive.
- **Debugging / observability**: distributed; harder to trace.

---

## 4. Use cases that win

- **Event-driven glue**: file uploaded → trigger thumbnail generation.
- **Cron-like batch jobs**: nightly report.
- **APIs with low / unpredictable traffic**: small startup, hobby project.
- **Webhook receivers**: low volume, unpredictable bursts.
- **Edge personalization** (Cloudflare Workers): A/B testing at edge with sub-10ms latency.

## 5. Use cases that don't fit

- **Sustained high traffic**: VM/container is cheaper.
- **Long-running** (>15 min): batch on EC2/EKS.
- **Stateful services**: WebSockets (use App Runner / ECS instead).
- **Cold-start-sensitive**: heavy frameworks (Java Spring Boot can be 5–10s cold).

---

## 6. Edge functions

Serverless run at the CDN edge, < 50ms of users globally.

- **Cloudflare Workers**: V8 isolates (not containers); ~ 0ms cold start; JS / WASM.
- **Fastly Compute@Edge**: WASM; ~ms cold start.
- **Vercel / Netlify Edge Functions**: JS at edge.
- **AWS Lambda@Edge**: Lambda at CloudFront edge; cold-start issues.

Edge functions are ideal for:
- Personalization (geo-aware content).
- Authentication checks.
- A/B testing routing.
- Header rewriting.
- Light API responses.

Limitations: smaller runtime, often no DB access (stateless), bundle size limits.

---

## 7. The "FaaS + DB" pattern

```
Client → API Gateway → Lambda → DynamoDB
                              → S3
                              → SQS
                              → Step Functions for flows
```

The "all serverless" architecture. Works well for many apps; fewer ops but more complex pricing.

---

## 8. Aspects to know

- [x] Serverless model
- [x] Pros (zero ops, pay-per-use, fast deploy)
- [x] Cons (cold start, limits, vendor lock-in, cost at scale)
- [x] Edge functions (V8 isolates, WASM)
- [x] When serverless wins, when it doesn't
- [x] Cold-start mitigations

---

**Next:** [24-observability](../24-observability/)
