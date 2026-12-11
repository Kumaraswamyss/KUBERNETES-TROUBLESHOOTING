# 01 --- Architecture, Availability & Workloads

## Q1. Explain Kubernetes architecture and what happens after `kubectl apply`.

The API server authenticates/authorizes the request, runs admission and
validation, then persists desired state in etcd. Controllers reconcile
objects: a Deployment controller creates/updates a ReplicaSet; the
ReplicaSet controller creates Pods. The scheduler assigns unscheduled
Pods to nodes. Kubelet asks the container runtime to pull images and
start containers, then reports status. CNI provides Pod networking; CSI
integrates storage; kube-proxy or an alternative dataplane implements
Service routing.

``` bash
kubectl get deploy,rs,pods -n <namespace>
kubectl describe pod <pod> -n <namespace>
kubectl get events -A --sort-by=.metadata.creationTimestamp
kubectl get --raw='/readyz?verbose'
```

## Q2. What happens if a control-plane node fails?

In an HA control plane, remaining healthy API servers can continue if
etcd quorum and dependencies remain healthy. Existing workloads usually
keep running, but scheduling and reconciliation may be degraded. If etcd
loses quorum, new state changes cannot be reliably committed. HA
therefore requires more than multiple API servers: protect etcd, API
load balancing, certificates, networking, DNS, identity, and backups.

A three-member etcd cluster tolerates one member failure; a five-member
cluster tolerates two. Spread members across failure domains where
supported and monitor disk fsync/commit latency, database size, leader
changes, and quorum.

## Q3. What happens when a worker node becomes NotReady?

The node controller updates node conditions and taints; after configured
detection and eviction behavior, Pods may be evicted or replaced by
their owning controllers. A Deployment can create replacement Pods if
capacity and scheduling constraints permit. A standalone Pod is not
automatically recreated by a controller.

``` bash
kubectl get nodes -o wide
kubectl describe node <node>
kubectl get pods -A -o wide --field-selector spec.nodeName=<node>
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

There is no universal failover time. Node-monitor settings, tolerations,
PDBs, controller behavior, storage detach, and available capacity all
affect recovery.

## Q4. Deployment vs ReplicaSet vs StatefulSet vs DaemonSet vs Job?

-   **Deployment:** stateless services, declarative rollouts and
    ReplicaSet management.
-   **ReplicaSet:** maintains a desired number of matching Pods; usually
    managed by Deployment.
-   **StatefulSet:** stable Pod identity and per-replica storage,
    commonly for stateful systems.
-   **DaemonSet:** node-level agents on every matching node, such as
    logging or CNI agents.
-   **Job/CronJob:** finite and scheduled batch work.

StatefulSet does not make a database highly available by itself;
database replication, quorum, backups, and recovery remain application
responsibilities.

## Q5. Readiness vs liveness vs startup probes?

-   **Readiness:** controls whether a Pod receives Service traffic; it
    does not restart the container.
-   **Liveness:** detects a container that is stuck/unhealthy and
    restarts it after repeated failures.
-   **Startup:** allows slow-starting applications time to initialize
    before liveness/readiness checks begin.

Do not make liveness depend on every downstream service. A brief
database outage should not trigger a restart storm across all
application Pods.

``` yaml
startupProbe:
  httpGet: { path: /health/startup, port: 8080 }
  failureThreshold: 30
  periodSeconds: 10
readinessProbe:
  httpGet: { path: /health/ready, port: 8080 }
  periodSeconds: 5
livenessProbe:
  httpGet: { path: /health/live, port: 8080 }
  periodSeconds: 10
```

## Q6. Is a liveness probe enough to keep an application always available?

No. A liveness probe only restarts an unhealthy container. Use a
Deployment/StatefulSet, multiple replicas, readiness probes, capacity
headroom, PDBs, topology spread, and resilient dependencies. Design and
test for node/AZ loss.

## Q7. What is kube-proxy? Is it mandatory?

kube-proxy traditionally watches Services and EndpointSlices and
programs node packet-forwarding rules (iptables/IPVS depending on mode)
so ClusterIP/NodePort traffic reaches backend endpoints. It is not an
HTTP proxy in the application path. Some eBPF dataplanes, such as
certain Cilium configurations, implement Service routing without
kube-proxy. Identify the cluster's actual dataplane before
troubleshooting.

## Q8. What is an Operator?

An Operator combines a CRD and a controller that encodes operational
knowledge for an application. It can automate lifecycle tasks such as
deployment, backup, failover, and upgrades. Review its RBAC, supported
versions, failure modes, and restore procedure. Automation does not
replace understanding the data recovery process.

## Q9. What are namespaces used for?

Namespaces logically scope namespaced resources and support
team/environment separation, RBAC, quotas, and policy boundaries. They
are not a strong security boundary by themselves. Combine namespaces
with least-privilege RBAC, NetworkPolicies, Pod Security Admission,
quotas, and admission policy.

## Q10. What is the difference between init containers and sidecar containers?

Init containers run to completion before application containers start.
Sidecars run alongside the application to provide supporting functions
such as proxying, log shipping, or telemetry. Kubernetes supports native
sidecar lifecycle behavior in modern releases; verify the target version
and feature/API support before relying on it.
