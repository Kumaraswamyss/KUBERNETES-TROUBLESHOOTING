# Part 4 --- Production-Level Kubernetes Interview Questions & Answers

Production-focused interview preparation for DevOps, SRE, Platform
Engineering, and Kubernetes Administrator roles. This section builds on
the uploaded 36-page **Kubernetes Interview Questions** document:
scaling, kube-proxy, HA, node failures, Ingress/Services, headless
Services, init containers, monitoring, GitOps, security/RBAC, node
maintenance, DaemonSets, ConfigMaps/Secrets, Operators, scheduling,
OOMKilled, probes, upgrades, namespaces, and taints/tolerations.

## Version baseline --- 11 December 2026

-   Latest patch: **Kubernetes v1.37.4**
-   Other actively maintained branches: **v1.36.8** and **v1.35.12**
-   If your kubeadm lab is on v1.35, keep it aligned to the v1.35 docs
    and verify CNI/CSI/add-on compatibility before upgrades.
-   `kubectl` should be within one minor version (older or newer) of
    kube-apiserver, subject to the official version-skew policy.
-   Version status changes; verify the official release page before
    planning production changes.

## Repository structure

``` text
Part-4-Production-Level-Kubernetes-Interview-QA/
├── README.md
├── 01-architecture-availability-and-workloads.md
├── 02-scheduling-scaling-and-capacity.md
├── 03-networking-and-platform-traffic.md
├── 04-storage-security-and-disaster-recovery.md
├── 05-observability-gitops-and-upgrades.md
└── 06-real-world-production-scenarios.md
```

## Question index

  -----------------------------------------------------------------------------------------------
  File                                                        Topics
  ----------------------------------------------------------- -----------------------------------
  [01 --- Architecture, availability &                        Control plane, etcd, HA, node
  workloads](01-architecture-availability-and-workloads.md)   failure, controllers, probes,
                                                              Operators

  [02 --- Scheduling, scaling &                               HPA/VPA/KEDA, requests/limits, QoS,
  capacity](02-scheduling-scaling-and-capacity.md)            OOM, affinity, taints, PDB

  [03 --- Networking & platform                               CNI, Services, DNS, Ingress,
  traffic](03-networking-and-platform-traffic.md)             Gateway API, NetworkPolicy, eBPF,
                                                              mesh

  [04 --- Storage, security &                                 PV/PVC/CSI, StatefulSets, Secrets,
  DR](04-storage-security-and-disaster-recovery.md)           RBAC, PSA, image supply chain,
                                                              backups

  [05 --- Observability, GitOps &                             Metrics/logs/traces, SLO,
  upgrades](05-observability-gitops-and-upgrades.md)          incidents, Argo CD, delivery,
                                                              upgrades

  [06 --- Real-world production                               Incident response, rollout
  scenarios](06-real-world-production-scenarios.md)           failures, DNS, capacity, AZ
                                                              failure, production design
  -----------------------------------------------------------------------------------------------

## How to answer at interview level

For every scenario, use: **impact → scope → evidence → mitigation → root
cause → prevention**. State what you would inspect first, the commands
you would run, how you would reduce customer impact safely, and how you
would verify recovery. Do not claim hands-on production experience for
work you have only done in a lab.

## Important corrections and production add-ons to the source document

The uploaded document provides useful foundational topics, but some
short answers need production context: - A liveness probe does not
guarantee a Pod is always available. Use a controller, multiple
replicas, readiness, capacity, PDBs, and failure-domain distribution. -
A worker-node failure does not automatically mean DNS fails. Investigate
CoreDNS, CNI, node networking, policy, and Service routing
independently. - Failover does not have a universal fixed 1--7 minute
guarantee; detection, tolerations, eviction, controllers, PDBs, and
storage detach affect recovery. - Kubernetes Secrets are base64-encoded
in API representation; base64 is not encryption. - kube-proxy is common
but not mandatory in all architectures; some eBPF-based dataplanes
implement Service routing without it. - Ingress/Gateway resources
require a functioning controller implementation; creating the object
alone does not route traffic.

## Official references

-   [Kubernetes Releases](https://kubernetes.io/releases/)
-   [Kubernetes v1.37 release
    series](https://kubernetes.io/releases/1.37/)
-   [Kubernetes v1.36 release
    series](https://kubernetes.io/releases/1.36/)
-   [Kubernetes v1.35 release
    series](https://kubernetes.io/releases/1.35/)
-   [Version Skew
    Policy](https://kubernetes.io/releases/version-skew-policy/)
-   [Kubernetes Concepts](https://kubernetes.io/docs/concepts/)
-   [Gateway API](https://gateway-api.sigs.k8s.io/)
-   [Kubernetes Security](https://kubernetes.io/docs/concepts/security/)
-   [Velero documentation](https://velero.io/docs/)
