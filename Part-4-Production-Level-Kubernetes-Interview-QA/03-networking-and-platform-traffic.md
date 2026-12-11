# 03 --- Networking & Platform Traffic

## Q1. Explain Pod networking and Services.

The cluster network implementation gives Pods routable IPs. A Service
provides a stable virtual IP/DNS name for a changing set of endpoints.
CNI configures Pod networking; kube-proxy or an alternative dataplane
implements Service forwarding. NetworkPolicies may restrict traffic when
supported by the CNI.

## Q2. What does a CNI plugin do?

The Container Network Interface integrates the runtime/node with Pod
networking and often IPAM. Implementations differ in overlay/routing,
encryption, policy, observability, and dataplane. Examples include
Calico, Cilium, and cloud-provider CNIs. Check CNI Pods/logs, node
routes/interfaces, and Pod events when sandbox/network setup fails.

## Q3. ClusterIP vs NodePort vs LoadBalancer vs ExternalName vs headless Service?

-   ClusterIP: internal virtual IP, default.
-   NodePort: port exposed on each eligible node.
-   LoadBalancer: requests an external load balancer through provider
    integration.
-   ExternalName: DNS CNAME-style mapping; does not proxy traffic.
-   Headless (`clusterIP: None`): DNS returns endpoint records, useful
    for peer discovery and StatefulSets.

## Q4. Ingress vs Gateway API?

Ingress is a widely used HTTP(S) routing API. Gateway API offers a more
extensible, role-oriented model using GatewayClass, Gateway, and route
resources such as HTTPRoute. Both require a controller implementation.
Check listener/route status, address, certificate, DNS, Service
endpoints, and firewall/security rules. The resource alone does not
route traffic.

## Q5. Service has no endpoints. What do you check?

Check Service selector vs Pod labels, readiness, namespace,
EndpointSlice controller, and endpoint conditions.

``` bash
kubectl describe svc <service> -n <namespace>
kubectl get pods -n <namespace> --show-labels
kubectl get endpointslice -n <namespace> -l kubernetes.io/service-name=<service>
```

## Q6. How do you troubleshoot CoreDNS?

Determine whether DNS failure affects one Pod, one node, one namespace,
or the whole cluster. Check CoreDNS Pods/Service/logs, Pod DNS policy,
upstream forwarding, NetworkPolicy, CNI, node resolver configuration,
and packet drops.

``` bash
kubectl get pods -n kube-system -l k8s-app=kube-dns
kubectl get svc -n kube-system kube-dns
kubectl logs -n kube-system deploy/coredns
kubectl run dns-check --image=busybox:1.36 --restart=Never -it --rm -- nslookup kubernetes.default
```

## Q7. What is NetworkPolicy?

NetworkPolicy defines allowed ingress/egress for selected Pods.
Enforcement requires CNI support. Policies are additive; design a
baseline, explicitly allow DNS and required app flows, then test. A
policy blocking DNS can make healthy workloads appear broken.

## Q8. What is eBPF in Kubernetes networking?

eBPF runs programs in the Linux kernel at defined hooks. Platforms can
use it for packet processing, Service load balancing, policy, and
observability. It can reduce reliance on some traditional iptables
paths, but kernel compatibility, support, operational skill, and upgrade
planning still matter.

## Q9. What is a service mesh?

A mesh provides workload-to-workload capabilities such as mTLS,
identity, retries/timeouts, traffic splitting, and telemetry, commonly
using data-plane proxies and a control plane. Use it when requirements
justify the latency, resource overhead, and operational complexity.

## Q10. Users see 502/503/504. How do you investigate?

Trace the path: client → DNS → external LB → Ingress/Gateway → route →
Service → EndpointSlice → Pod → dependency. Correlate request
IDs/timestamps. Check health checks, readiness, endpoint churn, TLS,
upstream timeouts, connection limits, saturation, and dependency
latency. Identify which layer generated the response before changing
timeouts.
