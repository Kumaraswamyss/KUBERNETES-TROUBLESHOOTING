# 04 --- Storage, Security & Disaster Recovery

## Q1. Explain PV, PVC, StorageClass, and CSI.

PV represents provisioned storage; PVC requests storage; StorageClass
defines dynamic provisioning parameters; CSI integrates Kubernetes with
a storage system. Check access mode, capacity, volume mode, topology,
reclaim policy, expansion, encryption, IOPS/throughput, and snapshot
support.

## Q2. Why is PVC Pending?

Inspect StorageClass/default class, CSI controller/node plugin,
capacity/access mode, topology, quota, cloud permissions, and events.
`WaitForFirstConsumer` may delay provisioning until a Pod is scheduled
so storage can be created in a compatible zone.

``` bash
kubectl describe pvc <claim> -n <namespace>
kubectl get storageclass
kubectl get pods -n kube-system
kubectl get events -n <namespace> --sort-by=.metadata.creationTimestamp
```

## Q3. Why StatefulSet for databases? Does it guarantee HA?

StatefulSet gives stable ordinal identity, stable network identity with
a headless Service, and per-replica PVCs. It does not guarantee database
HA. Replication, quorum, consistency, fencing, backup, failover, and
restore remain database responsibilities.

## Q4. Snapshot vs backup?

A storage snapshot may be crash-consistent and tied to the same storage
system/failure domain. A backup needs retention, integrity checks,
isolation/off-site copy, and a tested restore path. Coordinate with
database-native backup or quiescing for application consistency.

## Q5. How do you design Kubernetes backup and DR?

Back up the right layers: etcd/control-plane state for self-managed
clusters, manifests/Helm/GitOps source, persistent data, secrets/keys,
and external dependencies (DNS, certificates, IAM, KMS, registries, load
balancers). Velero may help with Kubernetes resources and supported
volume backups, but validate coverage. Run restore drills.

Define **RPO** (maximum acceptable data loss) and **RTO** (maximum time
to restore service). Example: RPO 15 minutes, RTO 2 hours. Verify the
architecture can meet those targets.

## Q6. Explain etcd quorum.

etcd uses consensus; a majority must be available to commit changes.
Quorum is `floor(N/2)+1`. Three members tolerate one failure; five
tolerate two. Protect snapshots and follow the version-specific etcd
restore procedure. Never improvise etcd recovery during an incident.

## Q7. How do you secure a production Kubernetes cluster?

Use least-privilege RBAC, identity federation, short-lived credentials,
Pod Security Admission, NetworkPolicies, image scanning/signing,
admission policies, Secrets encryption at rest, audit logs, runtime
monitoring, patching, node hardening, and tested backups.

## Q8. Are Kubernetes Secrets encrypted?

Base64 encoding is not encryption. Configure API data encryption at rest
(KMS/envelope encryption where supported), restrict RBAC and etcd
access, rotate credentials, avoid exposing values in logs/Git/images,
and consider an external secret manager.

## Q9. Explain RBAC.

Role grants permissions within a namespace; ClusterRole can define
cluster-scoped or reusable permissions; RoleBinding binds subjects in
one namespace; ClusterRoleBinding binds a ClusterRole cluster-wide. RBAC
is additive. Verify with:

``` bash
kubectl auth can-i list pods -n <namespace>
kubectl auth can-i create secrets -n <namespace>
kubectl get roles,rolebindings -n <namespace>
```

## Q10. What is Pod Security Admission?

Built-in namespace-level enforcement of Pod Security Standards using
`enforce`, `audit`, and `warn` modes and levels such as `privileged`,
`baseline`, and `restricted`. It replaced the removed PodSecurityPolicy
API. Start with audit/warn, remediate workloads, then enforce.

## Q11. How do you secure the container supply chain?

Use maintained minimal images, immutable digests, vulnerability
scanning, SBOMs, build provenance, image signing and verification,
trusted registries, non-root users, read-only root filesystems where
possible, and drop unnecessary Linux capabilities. A scanner finding
requires risk triage, not blind ignore or automatic emergency rebuild.
