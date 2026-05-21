# 28 — CI/CD, Blue-Green, Canary, Feature Flags

> Goal: deploy code safely, reversibly, and frequently.

---

## 1. CI/CD pipeline

```
git push → CI runs:
  1. Lint
  2. Build
  3. Unit tests
  4. Integration tests
  5. Static analysis / security scan
  6. Build artifact (Docker image, JAR)
  7. Push to registry
       ↓
CD:
  8. Deploy to staging
  9. Run smoke tests
  10. Manual approval (or automatic if mature)
  11. Deploy to prod (blue-green / canary / rolling)
  12. Monitor for issues
  13. Rollback or proceed
```

Tools:
- **GitHub Actions**, **GitLab CI**, **CircleCI**, **Jenkins** for CI.
- **Argo CD**, **Flux**, **Spinnaker** for K8s GitOps.
- **AWS CodeDeploy**, **GCP Cloud Deploy**.

---

## 2. Deployment strategies

### 2.1 Recreate

Stop old, start new. Downtime. Simple. Use only for non-critical / dev.

### 2.2 Rolling update

Replace old instances one (or a batch) at a time. No downtime. Default in Kubernetes.

```
[v1, v1, v1, v1] → [v2, v1, v1, v1] → [v2, v2, v1, v1] → ... → [v2, v2, v2, v2]
```

Runs both versions briefly. APIs must be backward-compatible.

### 2.3 Blue-Green

Two environments — Blue (current) and Green (new). Deploy to Green; switch all traffic to Green; keep Blue as instant rollback.

Pros: instant rollback, zero downtime.
Cons: 2× resource cost during deploy; database changes must be backward-compatible.

### 2.4 Canary

Gradually shift traffic to new version: 1% → 10% → 50% → 100%. Monitor metrics at each step.

Pros: catches issues with small blast radius.
Cons: more orchestration; needs traffic-splitting load balancer.

### 2.5 Shadow / mirror

New version receives a copy of production traffic (read-only); responses discarded. Compare to old.

Used for risk-free behavioral comparison.

---

## 3. Database migrations during deploys

Schema changes are the hardest deploy issue. Rules:
- **Backward-compatible only** during deploys.
- **Add column nullable** in deploy 1; populate; deploy 2 uses it; deploy 3 makes it NOT NULL.
- **Don't drop** columns in the deploy that stops using them; leave for a later cleanup.
- **Renames** = add new + dual-write + switch reads + remove old.
- **Big tables** require online migration (e.g., `ALTER TABLE` with concurrent options or pt-online-schema-change).

---

## 4. Feature flags

Decouple "deploy code" from "release feature":

```java
if (featureFlags.isEnabled("new-checkout-flow", user)) {
    return newCheckout(user);
} else {
    return oldCheckout(user);
}
```

Tools: LaunchDarkly, Split, Unleash, ConfigCat. Or build your own (config in DB / Redis).

Benefits:
- **Kill switch**: turn off broken feature without rollback.
- **Gradual rollout**: enable for 1% → 10% → 100%.
- **A/B testing**: enable for half the users; compare metrics.
- **Per-user / per-segment**: enable for beta users only.

Hygiene: flags accumulate cruft. Schedule cleanup.

---

## 5. Health checks (recap from module 07)

- **Liveness**: is the process alive? Failing → restart.
- **Readiness**: ready to receive traffic? Failing → remove from LB.

K8s probes are the standard.

---

## 6. Configuration management

- **Don't deploy config in code**. Externalize.
- Per-environment values via env vars / Spring profiles / config files.
- **Secrets** separate from config (module 25).

Twelve-factor app principle.

---

## 7. Rollback

Always have a fast rollback path. Goals:
- < 5 minutes from "something's broken" to "back to good".
- One command (or one button).

For database changes, rollback is harder. That's why migrations are forward-only and backward-compatible.

---

## 8. GitOps

Cluster state defined in git. CI updates manifests; Argo CD / Flux applies them. Audit trail = git log.

Pros: clear history, declarative, easy rollback (revert commit).
Cons: branching strategy complexity; some delays.

---

## 9. Aspects to know

- [x] CI/CD pipeline stages
- [x] Recreate / rolling / blue-green / canary
- [x] DB migrations during deploys
- [x] Feature flags (kill switch + gradual rollout)
- [x] Health checks
- [x] Config externalization
- [x] Fast rollback
- [x] GitOps

---

**Next:** [29-containers-kubernetes](../29-containers-kubernetes/)
