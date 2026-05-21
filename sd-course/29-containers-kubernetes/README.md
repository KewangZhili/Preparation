# 29 — Containers and Kubernetes

> Goal: package your app, deploy and scale it on a cluster.

---

## 1. Containers

A **container** is a process (group) in an isolated namespace + filesystem layer. **Docker** popularized them; today most use OCI-compliant runtimes (containerd, runc).

Image: a frozen filesystem + metadata. Built from a Dockerfile:
```dockerfile
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY target/app.jar /app/app.jar
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

Properties:
- **Reproducible**: same image runs identically anywhere.
- **Lightweight**: ~MB of disk; ms startup (vs VMs at GB and seconds).
- **Isolated**: separate filesystem, network, processes.

Image registries: Docker Hub, ECR, GCR, GAR, Artifactory.

---

## 2. Kubernetes basics

K8s is a container orchestrator. Schedules containers on a cluster of nodes; restarts failed; load-balances; rolls deploys.

### 2.1 Core objects

- **Pod**: smallest unit; one or more containers sharing network/storage.
- **Deployment**: declarative spec for N pod replicas; handles rolling updates.
- **Service**: stable virtual IP for a set of pods (load-balanced).
- **Ingress**: HTTP routing to services.
- **ConfigMap / Secret**: config / secrets injected as env vars or files.
- **Namespace**: logical grouping (per environment / team).
- **Node**: a VM running pods.

### 2.2 Sample Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: api, namespace: prod }
spec:
  replicas: 5
  selector: { matchLabels: { app: api } }
  template:
    metadata: { labels: { app: api } }
    spec:
      containers:
      - name: api
        image: registry.example.com/api:v1.2.3
        ports: [{ containerPort: 8080 }]
        env:
        - name: DB_URL
          valueFrom: { secretKeyRef: { name: db-creds, key: url } }
        resources:
          requests: { cpu: "200m", memory: "512Mi" }
          limits:   { cpu: "1000m", memory: "1Gi" }
        livenessProbe:
          httpGet: { path: /health, port: 8080 }
          periodSeconds: 10
        readinessProbe:
          httpGet: { path: /ready, port: 8080 }
```

---

## 3. Resource requests vs limits

- **Request**: guaranteed amount (used by scheduler to place pods).
- **Limit**: hard cap (CPU throttled; memory exceeded → OOMKilled).

Common mistake: setting `request = limit` without testing. Set request to typical use; limit to ~ 1.5× to absorb spikes. Don't set CPU limits too low (causes throttling).

---

## 4. Autoscaling

### 4.1 Horizontal Pod Autoscaler (HPA)

Scale replicas up/down based on metrics (CPU, memory, custom).

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: api }
  minReplicas: 3
  maxReplicas: 20
  metrics:
  - type: Resource
    resource: { name: cpu, target: { type: Utilization, averageUtilization: 70 } }
```

### 4.2 Vertical Pod Autoscaler (VPA)

Adjust requests/limits per pod. Useful for "right-sizing".

### 4.3 Cluster Autoscaler

Add/remove nodes when pending pods can't be scheduled.

---

## 5. Networking

- **ClusterIP service**: internal only.
- **NodePort**: exposes on each node's IP.
- **LoadBalancer**: provisions cloud LB.
- **Ingress**: L7 routing — `app.example.com/api` → service A, `/web` → service B.

Service discovery: `<service>.<namespace>.svc.cluster.local`. Pods can resolve each other by service name.

---

## 6. Storage

- **EmptyDir**: scratch (lost on pod death).
- **PersistentVolume / PVC**: durable storage (EBS, GCE PD, NFS) — for stateful pods (databases, in-cluster Kafka).
- **Most apps are stateless**; state lives outside K8s in managed DBs / object stores.

Stateful workloads in K8s use **StatefulSets** (stable pod names, ordered start, persistent storage).

---

## 7. Operators / CRDs

A **Custom Resource Definition** extends K8s with new types (e.g., `KafkaCluster`).
An **Operator** is a controller that manages those CRs (e.g., Strimzi for Kafka, Postgres Operator).

Pattern: encode operational knowledge ("how to take a Postgres backup", "how to scale Kafka brokers safely") into the operator.

---

## 8. Observability in K8s

- `kubectl logs <pod>` — recent logs.
- `kubectl describe pod <pod>` — events.
- `kubectl exec -it <pod> -- bash` — shell into pod.
- `kubectl top pods` — resource usage.
- Prometheus + Grafana for cluster-wide metrics; node-exporter, kube-state-metrics.

---

## 9. Aspects to know

- [x] Container = process + filesystem layer
- [x] Kubernetes objects (Pod, Deployment, Service, Ingress, ConfigMap)
- [x] Requests vs limits
- [x] HPA / VPA / Cluster Autoscaler
- [x] Service types (ClusterIP, NodePort, LoadBalancer, Ingress)
- [x] StatefulSets for stateful workloads
- [x] Operators / CRDs
- [x] Observability commands

---

**Next:** [30-hld-template](../30-hld-template/)
