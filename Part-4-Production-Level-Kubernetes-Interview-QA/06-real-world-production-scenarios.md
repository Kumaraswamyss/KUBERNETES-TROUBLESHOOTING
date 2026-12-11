# 06 --- Real-World Production Scenarios

Use this response flow: **impact → scope → evidence → mitigation → root
cause → prevention**.

## Scenario 1 --- Traffic increased 5x and API latency is rising

Confirm user impact and request rate, p95/p99 latency, error rate,
CPU/memory, queue depth, and dependencies. Check HPA, metrics API,
Pending Pods, node capacity, autoscaler events, and cloud quotas. Scale
the constrained tier; inspect DB connection pools/cache/downstream
limits. More API Pods can worsen a database bottleneck.

``` bash
kubectl get hpa -A
kubectl describe hpa <hpa> -n <namespace>
kubectl top pods -n <namespace>
kubectl get pods -n <namespace> -o wide
```

## Scenario 2 --- Deployment rollout is stuck

``` bash
kubectl rollout status deploy/<name> -n <namespace>
kubectl describe deploy <name> -n <namespace>
kubectl get rs,pods -n <namespace> -o wide
kubectl get events -n <namespace> --sort-by=.metadata.creationTimestamp
```

Check image pull, readiness, quota, scheduling, PVC, admission, startup
time, and rolling strategy. If customer impact is ongoing and prior
revision is healthy, use the approved rollback and verify customer
recovery.

## Scenario 3 --- All Pods in one namespace cannot resolve DNS

Determine whether issue is Pod/node/namespace/cluster scoped. Check
CoreDNS Pods/Service/logs, DNS policy, egress NetworkPolicy, CNI,
upstream resolvers, and recent policy changes. Test `kubernetes.default`
from a diagnostic Pod. Collect evidence before restarting CoreDNS.

## Scenario 4 --- Pods Pending after a node pool upgrade

Inspect scheduler events for insufficient CPU/memory, taints, affinity,
topology constraints, PVC topology, PDBs, and cloud quota. Verify node
labels/taints and capacity. Do not remove scheduling constraints
blindly.

## Scenario 5 --- Container is OOMKilled repeatedly

Inspect previous logs, memory metrics, limits, heap/native memory,
leak/cache/concurrency, and recent releases. Right-size based on
measured peaks and node capacity; add alerts for restart rate and memory
headroom.

## Scenario 6 --- A node must be patched

Check redundancy, PDBs, spare capacity, and storage behavior.
Cordon/drain gracefully, patch/reboot, validate kubelet/runtime/CNI/CSI
and workloads, uncordon, then continue to the next node.

``` bash
kubectl get pdb -A
kubectl cordon <node>
kubectl drain <node> --ignore-daemonsets
# perform approved OS maintenance
kubectl uncordon <node>
kubectl get nodes -o wide
```

If drain is blocked by a PDB, understand the availability impact before
changing policy.

## Scenario 7 --- Public endpoint returns 502/503/504

Trace DNS → external LB → Gateway/Ingress → route → Service →
EndpointSlice → Pod → dependency. Check controller logs, listener/route
status, TLS, health checks, endpoint readiness, timeout, connection
limits, and app saturation. Identify which layer emitted the response.

## Scenario 8 --- Kubernetes Secret may have leaked

Treat as a security incident. Identify scope/window; revoke or rotate
the credential at the source system; update the secret integration and
restart/reload consumers if needed; inspect audit logs; remove exposed
copies from Git/artifacts where feasible; add scanning/prevention.
Deleting the Kubernetes Secret does not revoke credentials already
copied elsewhere.

## Scenario 9 --- One Availability Zone is unavailable

Check control plane, nodes, load balancers, storage, and dependencies
across zones. Verify surviving zones have capacity and topology rules
permit rescheduling. Check storage attachment and database quorum. Do
not assume three replicas equal three-zone resilience unless actually
distributed.

## Scenario 10 --- Upgrade caused an add-on outage

Check the add-on's supported Kubernetes version matrix, CRDs, admission
webhooks, APIService status, controller logs, and API changes. Restore a
compatible add-on or follow its supported migration. Treat cluster and
add-on versions as a tested compatibility set.

## Scenario 11 --- GitOps keeps reverting an emergency live fix

Identify the owning Application/Kustomization/Helm release and source
path. Make the durable correction in Git through review. If emergency
live intervention is necessary, follow incident procedure and reconcile
Git immediately afterward. Clarify field ownership to avoid competing
controllers.

## Scenario 12 --- Design a production Kubernetes platform

Use HA control plane (or managed control plane), worker pools across
AZs, separate system/app pools, autoscaling and spare capacity, CNI with
policy, Gateway/Ingress and external LB, encrypted CSI storage, GitOps,
CI tests/scanning/signing, workload identity, RBAC, Pod Security
Admission, admission policy, audit logs, metrics/logs/traces, SLO
alerts, backups, and restore drills. Define RPO/RTO. Add multi-region
only when business objectives justify the cost and complexity.

## Scenario 13 --- First 15 minutes of a Sev-1 incident

Declare severity; appoint incident commander and communications owner;
establish impact and timeline; freeze risky releases; inspect
dashboards/events/logs/traces; choose a reversible mitigation; verify
customer recovery; send regular status updates; preserve evidence.
Afterward, run a blameless review with owners and due dates for
corrective actions.

## Strong interview closing

A production Kubernetes engineer demonstrates more than command
knowledge: customer-impact awareness, failure-domain thinking, safe
reversible changes, evidence-based troubleshooting, recovery validation,
clear communication, and measurable reliability improvements.
