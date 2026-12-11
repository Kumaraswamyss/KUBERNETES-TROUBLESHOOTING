# 02 --- Scheduling, Scaling & Capacity

## Q1. HPA vs VPA vs Cluster Autoscaler?

  --------------------------------------------------------------------------
  Tool                    Scales                     Typical input
  ----------------------- -------------------------- -----------------------
  HPA                     Pod replica count          CPU, memory,
                                                     custom/external metrics

  VPA                     Pod resource               Observed resource usage
                          requests/recommendations   

  Cluster Autoscaler      Worker node count          Unschedulable Pods and
                                                     node utilization
  --------------------------------------------------------------------------

A traffic spike can cause HPA to add replicas. If no nodes have
capacity, Cluster Autoscaler may add nodes, subject to cloud quotas and
limits. VPA helps right-size requests; avoid conflicting HPA/VPA control
over the same resource metrics.

## Q2. Traffic increased 5x. How do you scale safely?

First identify the bottleneck using request rate, latency, errors, CPU,
memory, network, queue depth, and dependency metrics. Check HPA, node
capacity, quotas, and Pending Pods. Scale the constrained tier, then
verify database connection pools, cache, downstream limits, and load
balancer capacity. More API replicas can worsen a database bottleneck.

``` bash
kubectl get hpa -A
kubectl describe hpa <hpa> -n <namespace>
kubectl top pods -n <namespace>
kubectl get pods -n <namespace> -o wide
```

## Q3. Why is HPA not scaling?

Check Metrics Server / metrics API, CPU requests, HPA min/max and
target, custom metrics adapter, controller events, and whether GitOps or
another controller is resetting replicas. CPU utilization-based scaling
requires CPU requests to calculate utilization.

``` bash
kubectl describe hpa <name> -n <namespace>
kubectl top pods -n <namespace>
kubectl get deploy <name> -n <namespace> -o yaml
```

## Q4. Requests vs limits and QoS classes?

Requests guide scheduling and capacity decisions. Limits cap resource
use where enforced. Guaranteed QoS requires every container to have
equal non-zero CPU and memory requests/limits; Burstable has some
requests/limits but does not meet Guaranteed; BestEffort has none. QoS
influences eviction behavior, but Guaranteed is not immune to node
failure or all OOM conditions.

## Q5. What is OOMKilled?

A container can exceed its memory cgroup limit; the kernel OOM mechanism
may kill a process (commonly SIGKILL). Investigate termination reason,
previous logs, memory metrics, heap/native memory, leak, cache growth,
concurrency, and requests/limits.

``` bash
kubectl describe pod <pod> -n <namespace>
kubectl logs <pod> -n <namespace> --previous
kubectl top pod <pod> -n <namespace> --containers
```

Do not blindly increase the limit without checking node capacity and
root cause.

## Q6. nodeSelector vs node affinity vs taints/tolerations?

`nodeSelector` is a simple hard label match. Node affinity supports
required/preferred rules. Taints repel Pods unless tolerated. A
toleration permits scheduling but does not force a Pod onto that node.
For GPU nodes, use labels/affinity plus a taint/toleration so only
intended workloads consume the specialized pool.

## Q7. What is a PodDisruptionBudget?

A PDB limits voluntary disruptions, such as node drains, using
`minAvailable` or `maxUnavailable`. It does not prevent involuntary
failures and does not create replicas. Ensure enough healthy replicas
exist or maintenance can be blocked indefinitely.

## Q8. How do you spread replicas across nodes and zones?

Use topology spread constraints and/or Pod anti-affinity with topology
labels such as `topology.kubernetes.io/zone` and
`kubernetes.io/hostname`. Combine with sufficient capacity and PDBs.
`DoNotSchedule` enforces spread but can leave Pods Pending when a zone
has no capacity; `ScheduleAnyway` prefers balance without guaranteeing
it.

## Q9. What is KEDA?

KEDA is event-driven autoscaling that can expose external event metrics
to Kubernetes autoscaling, often HPA. It is useful when queue length or
event lag is a better scaling signal than CPU. Set maximum replicas and
protect downstream dependencies.

## Q10. What does production capacity planning include?

Peak and baseline CPU/memory, Pod density, system/DaemonSet overhead,
node reservations, storage IOPS/throughput, IP address capacity, network
bandwidth, cloud quotas, and at least one node/AZ failure scenario.
Review real usage and growth rather than sizing only for average load.
