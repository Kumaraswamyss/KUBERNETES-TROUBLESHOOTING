# 05 --- Observability, GitOps & Upgrades

## Q1. Explain metrics, logs, and traces.

Metrics are numeric time series (rate, errors, latency, saturation);
logs are timestamped events; traces connect spans across services.
Correlate with consistent service/environment labels and trace IDs.
Kubernetes events and API audit logs add platform context.

## Q2. How would you monitor production Kubernetes?

A common stack: Prometheus for metrics, Alertmanager for routing,
Grafana for dashboards, kube-state-metrics for object state, node
exporter for host metrics, Loki or Elasticsearch-based logging, and
OpenTelemetry collectors/instrumentation for traces and telemetry.
Managed cloud services may replace components.

Monitor API server, etcd, nodes, Pods, restarts, Pending time,
throttling, OOM, ingress/gateway latency and errors, and business
SLIs/SLOs.

## Q3. Pod is Running but application is unavailable. What do you check?

Running is a Pod phase, not proof of readiness or reachability. Check
readiness, Service selector, EndpointSlices, app logs, probes, DNS,
NetworkPolicy, Gateway/Ingress, TLS, and dependencies.

``` bash
kubectl get pod <pod> -n <namespace> -o wide
kubectl describe pod <pod> -n <namespace>
kubectl get svc,endpointslice -n <namespace>
kubectl get ingress -n <namespace>
kubectl logs <pod> -n <namespace> --all-containers
```

## Q4. How do you troubleshoot CrashLoopBackOff?

Inspect events/exit code, current and previous logs, command/args,
config/Secret mounts, permissions, dependencies, probes, and resource
limits. Compare recent changes and roll back if the new release is the
cause.

``` bash
kubectl describe pod <pod> -n <namespace>
kubectl logs <pod> -n <namespace> --previous
kubectl get pod <pod> -n <namespace> -o yaml
```

## Q5. What is CPU throttling?

A container can be throttled when it reaches its CPU limit even if the
node has spare CPU. High CPU usage is consumption; throttling is quota
enforcement. Inspect throttled time, latency, requests/limits, and
application concurrency. Do not remove limits without considering
multi-tenancy and node contention.

## Q6. Explain SLI, SLO, and error budget.

SLI is a measured indicator (successful request ratio, p95 latency). SLO
is the target over a time window. Error budget is the tolerated
unreliability implied by the SLO. Use burn-rate alerts to balance
release velocity and reliability work.

## Q7. What is GitOps?

GitOps treats Git as the reviewed source of desired state and uses a
reconciliation controller (Argo CD or Flux) to converge the cluster. Use
protected branches, pull-request review, environment overlays, scoped
RBAC, secret integration, drift alerts, and a recovery process.
Automatic prune/self-heal can be destructive; scope and test it.

## Q8. Helm vs Kustomize?

Helm packages reusable charts with templates, values, and release
lifecycle. Kustomize composes/patches plain YAML overlays. Choose based
on reuse, reviewability, team skills, and complexity. Always inspect
rendered manifests.

## Q9. How do you perform zero-downtime deployment?

Use multiple ready replicas, readiness probes, suitable rolling update
`maxUnavailable`/`maxSurge`, graceful shutdown, sufficient spare
capacity, backward-compatible schema changes, and validation. A rolling
Deployment does not guarantee zero downtime if readiness or dependencies
fail.

## Q10. Blue-green vs canary?

Blue-green maintains old/new environments and switches traffic; rollback
is fast but may require double capacity and compatible data. Canary
gradually routes a small percentage to the new version and promotes
based on SLOs; it needs traffic control and reliable analysis.

## Q11. How do you upgrade kubeadm Kubernetes safely?

Read release notes, supported upgrade path, version skew, and
provider/add-on compatibility. Back up etcd and application data and
verify restore. Test in staging. Upgrade one minor version at a time
using kubeadm guidance, control planes in documented order, workers in
batches with drain/PDB/capacity checks, and
CNI/CSI/CoreDNS/Gateway/metrics add-ons per their compatibility
matrices. Validate APIs, workloads, networking, storage, monitoring, and
backups. A downgrade is not always a supported rollback.

## Q12. What current platform trends should a Kubernetes engineer know?

GitOps and policy-as-code; Gateway API; OpenTelemetry; eBPF
networking/security/observability; workload identity; SBOM and image
provenance; event-driven autoscaling (KEDA); internal developer
platforms; and Dynamic Resource Allocation (DRA) for specialized devices
where cluster version and drivers support it. Choose patterns based on
requirements, not fashion.
