# Kubernetes `kubectl` Cheat Sheet

A quick-glance command reference for Kubernetes administrators, DevOps engineers, and SREs. This folder expands the original printed cheat sheet with commonly used commands for current Kubernetes operations.

> **Version checked: 11 December 2026**  
> The latest Kubernetes release listed by the official project on this date is **v1.37.4**. This guide follows the current `kubectl` command model and official quick-reference documentation. Commands can vary by cluster configuration, installed extensions, permissions, and enabled APIs.  
> If your kubeadm lab is still running Kubernetes **v1.35**, use the v1.35 documentation link in the References section and keep `kubectl` within one minor version of the API server.

---

## Table of contents

1. [Check versions and cluster health](#1-check-versions-and-cluster-health)
2. [Kubeconfig, contexts, and namespaces](#2-kubeconfig-contexts-and-namespaces)
3. [Create and update resources](#3-create-and-update-resources)
4. [List and filter resources](#4-list-and-filter-resources)
5. [Describe resources and inspect events](#5-describe-resources-and-inspect-events)
6. [Pods, containers, logs, and debugging](#6-pods-containers-logs-and-debugging)
7. [Deployments, ReplicaSets, rollouts, and scaling](#7-deployments-replicasets-rollouts-and-scaling)
8. [Services, endpoints, DNS, and networking](#8-services-endpoints-dns-and-networking)
9. [ConfigMaps and Secrets](#9-configmaps-and-secrets)
10. [Storage: PVCs, PVs, and StorageClasses](#10-storage-pvcs-pvs-and-storageclasses)
11. [Nodes and cluster maintenance](#11-nodes-and-cluster-maintenance)
12. [RBAC and ServiceAccounts](#12-rbac-and-serviceaccounts)
13. [Resource usage, requests, limits, and quotas](#13-resource-usage-requests-limits-and-quotas)
14. [Labels, selectors, annotations, and output formats](#14-labels-selectors-annotations-and-output-formats)
15. [Useful imperative generators](#15-useful-imperative-generators)
16. [Shell productivity](#16-shell-productivity)
17. [Production safety checklist](#17-production-safety-checklist)

---

## 1. Check versions and cluster health

| Command | Purpose |
|---|---|
| `kubectl version` | Show client and server versions |
| `kubectl version --client` | Show only kubectl client version |
| `kubectl cluster-info` | Show cluster control-plane/service information |
| `kubectl get nodes -o wide` | List nodes with IP, OS, runtime, and version |
| `kubectl get componentstatuses` | Legacy component status API; deprecated/removed in modern clusters—do not rely on it |
| `kubectl get --raw='/readyz?verbose'` | Query API server readiness checks (when permitted) |
| `kubectl get --raw='/livez?verbose'` | Query API server liveness checks (when permitted) |
| `kubectl get pods -A` | List pods in all namespaces |
| `kubectl get events -A --sort-by=.metadata.creationTimestamp` | Show cluster events in timestamp order |

```bash
kubectl version
kubectl version --client
kubectl cluster-info
kubectl get nodes -o wide
kubectl get --raw='/readyz?verbose'
kubectl get --raw='/livez?verbose'
kubectl get pods -A -o wide
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

## 2. Kubeconfig, contexts, and namespaces

A **context** combines a cluster, user, and (optionally) namespace. Always confirm the context before making changes.

| Command | Purpose |
|---|---|
| `kubectl config view` | Display merged kubeconfig settings (sensitive values are normally redacted) |
| `kubectl config get-contexts` | List configured contexts |
| `kubectl config current-context` | Show active context |
| `kubectl config use-context <context>` | Switch active context |
| `kubectl config set-context --current --namespace=<namespace>` | Set default namespace for current context |
| `kubectl config view --minify` | Show settings for current context |
| `kubectl get namespaces` | List namespaces |
| `kubectl create namespace <namespace>` | Create a namespace |
| `kubectl delete namespace <namespace>` | Delete a namespace and namespaced resources—high impact |

```bash
kubectl config get-contexts
kubectl config current-context
kubectl config view --minify
kubectl config use-context <context-name>

kubectl get namespaces
kubectl create namespace dev
kubectl config set-context --current --namespace=dev
kubectl get pods
```

**Kubeconfig file locations and selection**

```bash
# Default file
~/.kube/config

# Use a specific kubeconfig for one command
kubectl --kubeconfig=/path/to/config get nodes

# Merge multiple kubeconfig files for this shell session
export KUBECONFIG=~/.kube/config:~/.kube/another-config
kubectl config get-contexts
```

> Never publish kubeconfig files, client keys, tokens, or output from `kubectl config view --raw`.

## 3. Create and update resources

**Prefer declarative YAML and `kubectl apply` for repeatable environments and production.** Imperative commands are useful for quick tests and learning.

| Command | Purpose |
|---|---|
| `kubectl apply -f app.yaml` | Create or update resources from a manifest |
| `kubectl apply -f ./manifests/` | Apply supported manifests in a directory |
| `kubectl create -f app.yaml` | Create resources from a manifest; fails if they already exist |
| `kubectl diff -f app.yaml` | Preview differences between local configuration and live objects |
| `kubectl edit deployment/<name>` | Edit a live Deployment |
| `kubectl patch deployment <name> --type=merge -p '<json>'` | Apply a targeted patch |
| `kubectl delete -f app.yaml` | Delete resources defined in a manifest |
| `kubectl explain pod.spec` | Explain API fields and schema |

```bash
kubectl apply -f namespace.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl diff -f deployment.yaml

kubectl edit deployment/<deployment-name> -n <namespace>
kubectl explain deployment.spec
kubectl explain pod.spec.containers
```

## 4. List and filter resources

| Command | Purpose |
|---|---|
| `kubectl get all` | List common resource types in current namespace; not literally every resource |
| `kubectl get pods` | List pods in current namespace |
| `kubectl get pods -A` | List pods in all namespaces |
| `kubectl get pods -o wide` | Include node and IP details |
| `kubectl get pods -w` | Watch pod changes |
| `kubectl get pods --show-labels` | Display pod labels |
| `kubectl get pods -l app=nginx` | Filter by label |
| `kubectl get pods --field-selector=status.phase=Running` | Filter by supported field |
| `kubectl get deploy,rs,ds,sts` | List common workload controllers |
| `kubectl get svc,ingress,endpointslice` | List common networking resources |
| `kubectl get cm,secret` | List ConfigMaps and Secrets (not their values) |
| `kubectl get pv,pvc,storageclass` | List storage resources |

```bash
kubectl get pods -n <namespace> -o wide
kubectl get pods -A --show-labels
kubectl get pods -n <namespace> -l app=nginx
kubectl get pods -n <namespace> --field-selector=status.phase=Running
kubectl get deploy,rs,ds,sts -A
kubectl get svc,ingress,endpointslice -A
kubectl get pv,pvc,storageclass
```

**Find pods scheduled on a particular node**

```bash
kubectl get pods -A -o wide --field-selector spec.nodeName=<node-name>
```

## 5. Describe resources and inspect events

`get` gives a summary. `describe` gives details, conditions, and often the Events that explain a failure.

```bash
kubectl describe node <node-name>
kubectl describe pod <pod-name> -n <namespace>
kubectl describe deployment <deployment-name> -n <namespace>
kubectl describe service <service-name> -n <namespace>
kubectl describe pvc <pvc-name> -n <namespace>

kubectl get events -n <namespace> --sort-by=.metadata.creationTimestamp
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

Quick investigation pattern:

```bash
kubectl get pod <pod-name> -n <namespace> -o wide
kubectl describe pod <pod-name> -n <namespace>
kubectl logs <pod-name> -n <namespace> --all-containers=true
kubectl get events -n <namespace> --sort-by=.metadata.creationTimestamp
```

## 6. Pods, containers, logs, and debugging

| Command | Purpose |
|---|---|
| `kubectl logs <pod>` | Print pod logs (single-container pod) |
| `kubectl logs <pod> -c <container>` | Print a selected container's logs |
| `kubectl logs <pod> --previous` | Print logs from the previous container instance |
| `kubectl logs -f <pod>` | Follow/stream logs |
| `kubectl logs <pod> --all-containers=true` | Print logs from all containers in a pod |
| `kubectl exec <pod> -- <command>` | Run a command in a container |
| `kubectl exec -it <pod> -- sh` | Open an interactive shell, if the image includes `sh` |
| `kubectl exec -it <pod> -c <container> -- sh` | Open shell in a specific container |
| `kubectl cp <namespace>/<pod>:/path ./local-path` | Copy files from a pod (tar is needed in the container for typical use) |
| `kubectl port-forward pod/<pod> 8080:80` | Forward local port 8080 to pod port 80 |
| `kubectl debug <pod> -it --image=<debug-image>` | Start an ephemeral debugging container when supported and permitted |

```bash
kubectl logs <pod-name> -n <namespace>
kubectl logs <pod-name> -n <namespace> -c <container-name>
kubectl logs <pod-name> -n <namespace> --previous
kubectl logs -f <pod-name> -n <namespace> --all-containers=true

kubectl exec -it <pod-name> -n <namespace> -- sh
kubectl exec -it <pod-name> -n <namespace> -c <container-name> -- sh
kubectl exec <pod-name> -n <namespace> -- printenv

kubectl port-forward pod/<pod-name> 8080:80 -n <namespace>
kubectl cp <namespace>/<pod-name>:/tmp/output.log ./output.log
```

> Minimal/distroless images may not contain `sh`, `bash`, `curl`, or other utilities. Use an approved ephemeral debug container or a temporary diagnostic pod when needed.

## 7. Deployments, ReplicaSets, rollouts, and scaling

| Command | Purpose |
|---|---|
| `kubectl get deployments` | List Deployments |
| `kubectl scale deployment/<name> --replicas=3` | Set desired replica count |
| `kubectl rollout status deployment/<name>` | Watch rollout progress |
| `kubectl rollout history deployment/<name>` | Show rollout revisions |
| `kubectl rollout history deployment/<name> --revision=2` | Inspect a specific revision |
| `kubectl rollout undo deployment/<name>` | Roll back to the previous revision |
| `kubectl rollout undo deployment/<name> --to-revision=2` | Roll back to a specified revision |
| `kubectl rollout restart deployment/<name>` | Trigger a rolling restart |
| `kubectl set image deployment/<name> <container>=<image>` | Update a container image |
| `kubectl autoscale deployment/<name> --min=2 --max=8 --cpu-percent=70` | Create an HPA (requires metrics support) |

```bash
kubectl get deploy,rs,pods -n <namespace>
kubectl scale deployment/<deployment-name> --replicas=3 -n <namespace>
kubectl rollout status deployment/<deployment-name> -n <namespace>
kubectl rollout history deployment/<deployment-name> -n <namespace>
kubectl set image deployment/<deployment-name> <container-name>=nginx:1.27 -n <namespace>
kubectl rollout undo deployment/<deployment-name> -n <namespace>
kubectl rollout restart deployment/<deployment-name> -n <namespace>

kubectl get hpa -n <namespace>
kubectl describe hpa <hpa-name> -n <namespace>
```

> If an HPA manages a Deployment, it may change the replica count after a manual `scale`. Update the HPA configuration when autoscaling is intended.

## 8. Services, endpoints, DNS, and networking

```bash
kubectl get svc -A
kubectl describe svc <service-name> -n <namespace>
kubectl get endpointslice -n <namespace> -l kubernetes.io/service-name=<service-name>
kubectl get ingress -A
kubectl describe ingress <ingress-name> -n <namespace>
kubectl get networkpolicy -A
kubectl get pods -n kube-system -o wide
```

| Service type | Typical use |
|---|---|
| `ClusterIP` | Internal cluster access; default Service type |
| `NodePort` | Exposes a Service on a port on each eligible node |
| `LoadBalancer` | Requests an external load balancer from a supporting environment/provider |
| Headless (`clusterIP: None`) | DNS discovery of individual backing endpoints, often used with StatefulSets |

**Temporary connectivity tests**

```bash
# Forward a local port to a Service
kubectl port-forward service/<service-name> 8080:<service-port> -n <namespace>

# Start a temporary DNS lookup pod (requires permission and image access)
kubectl run dns-test --image=busybox:1.36 --restart=Never -it --rm -- nslookup kubernetes.default
```

> An Ingress resource needs an Ingress controller (or another implementation) to actually route traffic. A Service selector must match pod labels, and its `targetPort` must match the application container port.

## 9. ConfigMaps and Secrets

```bash
kubectl get configmaps -n <namespace>
kubectl describe configmap <configmap-name> -n <namespace>
kubectl get configmap <configmap-name> -n <namespace> -o yaml

kubectl get secrets -n <namespace>
kubectl describe secret <secret-name> -n <namespace>
kubectl create configmap app-config --from-file=./config.properties -n <namespace>
kubectl create secret generic app-secret --from-literal=username='<value>' -n <namespace>
```

**Important behavior**

- ConfigMap values injected as environment variables do not change in an already-running container; recreate the pod to receive changed values.
- ConfigMap volumes update eventually, but the application may need to reload the file.
- A ConfigMap mounted using `subPath` does not receive automatic updates.
- Kubernetes Secret data is base64-encoded, not encrypted merely because it is base64. Enable encryption at rest and restrict RBAC access; do not commit secret values to Git.

## 10. Storage: PVCs, PVs, and StorageClasses

```bash
kubectl get pvc -A
kubectl describe pvc <pvc-name> -n <namespace>
kubectl get pv
kubectl describe pv <pv-name>
kubectl get storageclass
kubectl describe storageclass <storageclass-name>
```

| Resource | Meaning |
|---|---|
| PersistentVolume (PV) | Cluster storage resource |
| PersistentVolumeClaim (PVC) | Workload's request for storage |
| StorageClass | Defines how storage is provisioned |
| CSI driver | Integrates an external storage system with Kubernetes |

> Before deleting a PVC or PV, check backups, the PV reclaim policy, StatefulSet ownership, and data-retention impact.

## 11. Nodes and cluster maintenance

```bash
kubectl get nodes -o wide
kubectl describe node <node-name>
kubectl cordon <node-name>       # Prevent new pods from scheduling on node
kubectl drain <node-name> --ignore-daemonsets
kubectl uncordon <node-name>     # Allow scheduling again
kubectl top nodes
kubectl top pods -A
```

**Drain notes**

- Review PodDisruptionBudgets before draining.
- `--ignore-daemonsets` leaves DaemonSet-managed pods running.
- `--delete-emptydir-data` permits eviction of pods using `emptyDir`, which loses that local ephemeral data.
- Do not routinely bypass eviction protections or force-delete workloads.
- After maintenance, uncordon the node and verify workload health.

**Linux node checks (run on the node with appropriate access)**

```bash
sudo systemctl status kubelet
sudo journalctl -u kubelet -n 200 --no-pager
sudo systemctl status containerd
df -h
free -h
```

## 12. RBAC and ServiceAccounts

```bash
kubectl auth can-i --list
kubectl auth can-i get pods -n <namespace>
kubectl auth can-i create deployments -n <namespace>
kubectl get serviceaccounts -n <namespace>
kubectl get roles,rolebindings -n <namespace>
kubectl get clusterroles,clusterrolebindings
kubectl describe rolebinding <rolebinding-name> -n <namespace>
```

Check permission as a ServiceAccount (requires permission to impersonate):

```bash
kubectl auth can-i list pods -n <namespace> \
  --as=system:serviceaccount:<namespace>:<serviceaccount-name>
```

> Prefer namespace-scoped Roles and least-privilege permissions. Avoid granting `cluster-admin` to application ServiceAccounts.

## 13. Resource usage, requests, limits, and quotas

```bash
kubectl top nodes
kubectl top pods -A
kubectl top pods -n <namespace> --containers
kubectl describe node <node-name>
kubectl get resourcequota -n <namespace>
kubectl describe resourcequota -n <namespace>
kubectl get limitrange -n <namespace>
kubectl describe limitrange -n <namespace>
```

- **Requests** are used by the scheduler to place pods and reserve capacity for scheduling decisions.
- **Limits** cap resource use enforced by the runtime/kernel where applicable.
- **ResourceQuota** limits aggregate namespace consumption or object counts.
- **LimitRange** can set default/minimum/maximum requests and limits within a namespace.
- `kubectl top` requires Metrics Server or a compatible metrics API and reports observed usage, not quota consumption.

## 14. Labels, selectors, annotations, and output formats

```bash
# Labels
kubectl label pod <pod-name> app=frontend -n <namespace>
kubectl label pod <pod-name> app- -n <namespace>   # Remove label
kubectl get pods -l app=frontend -n <namespace>
kubectl get pods -l 'app in (frontend,backend)' -n <namespace>

# Annotations
kubectl annotate pod <pod-name> owner='platform-team' -n <namespace>
kubectl annotate pod <pod-name> owner- -n <namespace>

# Output formats
kubectl get pods -o wide
kubectl get pod <pod-name> -o yaml -n <namespace>
kubectl get pod <pod-name> -o json -n <namespace>
kubectl get pods -o name -n <namespace>
kubectl get nodes -o custom-columns=NAME:.metadata.name,STATUS:.status.conditions[-1].type
```

**Useful JSONPath examples**

```bash
kubectl get pods -A -o jsonpath='{range .items[*]}{.metadata.namespace}{"\t"}{.metadata.name}{"\t"}{.status.phase}{"\n"}{end}'
kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.nodeInfo.kubeletVersion}{"\n"}{end}'
kubectl get pod <pod-name> -n <namespace> -o jsonpath='{.spec.containers[*].image}'
```

## 15. Useful imperative generators

Useful for labs and quick manifests. Review generated YAML before applying it.

```bash
# Generate a Pod manifest without creating the Pod
kubectl run nginx --image=nginx --restart=Never --dry-run=client -o yaml > pod.yaml

# Generate a Deployment manifest
kubectl create deployment nginx --image=nginx --dry-run=client -o yaml > deployment.yaml

# Generate a Service manifest (example: expose a Deployment)
kubectl expose deployment nginx --port=80 --target-port=80 --type=ClusterIP --dry-run=client -o yaml > service.yaml

# Validate a manifest locally against client-side schema where supported
kubectl apply --dry-run=client -f deployment.yaml

# Ask the API server to validate without persisting the object
kubectl apply --dry-run=server -f deployment.yaml
```

## 16. Shell productivity

**Bash alias and completion**

```bash
alias k=kubectl
source <(kubectl completion bash)
complete -o default -F __start_kubectl k
```

To enable completion in future Bash sessions (with bash-completion installed):

```bash
echo 'source <(kubectl completion bash)' >> ~/.bashrc
echo 'alias k=kubectl' >> ~/.bashrc
echo 'complete -o default -F __start_kubectl k' >> ~/.bashrc
source ~/.bashrc
```

Common shorthand:

| Shorthand | Meaning |
|---|---|
| `-n <namespace>` | Select namespace |
| `-A` | All namespaces |
| `-o wide` | Wider output with extra columns |
| `-o yaml` | YAML output |
| `-o json` | JSON output |
| `-w` | Watch changes |
| `-l key=value` | Label selector |
| `--all` | Include all resources of the relevant kind (meaning depends on command) |

## 17. Production safety checklist

Before running a command that changes cluster state:

1. Confirm the context: `kubectl config current-context`.
2. Confirm the namespace: use `-n <namespace>` explicitly.
3. Inspect the target: `kubectl get` and `kubectl describe`.
4. Preview declarative changes: `kubectl diff -f <file.yaml>`.
5. Check the blast radius, owner, replicas, PDBs, storage, and dependencies.
6. Use the approved GitOps/CI/CD workflow for production changes where applicable.
7. Verify after the change: rollout status, pod readiness, Service endpoints, and application response.

**Commands requiring special care**

```bash
kubectl delete namespace <namespace>
kubectl delete pvc <pvc-name> -n <namespace>
kubectl drain <node-name> --ignore-daemonsets
kubectl delete pod <pod-name> --grace-period=0 --force -n <namespace>
```

These can disrupt workloads or cause data loss. Do not use them as routine first-line troubleshooting commands.

---

## References (official Kubernetes documentation)

- [Kubernetes Releases](https://kubernetes.io/releases/) — current release and support status.
- [Kubernetes v1.37 documentation](https://kubernetes.io/docs/home/) — documentation for the current minor release.
- [kubectl Quick Reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/) — official command quick reference.
- [kubectl command reference](https://kubernetes.io/docs/reference/kubectl/) — detailed command syntax.
- [kubectl v1.35 Quick Reference](https://v1-35.docs.kubernetes.io/docs/reference/kubectl/quick-reference/) — use when working with a v1.35 cluster.
- [kubectl version skew policy](https://kubernetes.io/releases/version-skew-policy/) — supported client/server version differences.

### Version note

The Kubernetes project supports a limited set of recent minor releases. Confirm the release status and patch version before production upgrades. Keep `kubectl` within one minor version of the API server; ideally use a client version matching the cluster minor version.
