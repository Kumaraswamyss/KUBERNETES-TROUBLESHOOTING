# 22. Error: Resource creation timeout

## What it means

A create/update request did not complete within the expected time, often because the API server, admission webhook, controller, storage provisioner, or network path is slow or unhealthy.

## Troubleshooting

- Check API server reachability and readiness, then inspect recent Events for the resource/namespace.
- Check admission webhook availability and timeout errors; a webhook can block API requests.
- Check controller/operator logs for reconciliation failures and CSI/CNI components for provisioning/network errors.
- Check API server load, etcd health/latency, and client-side timeout settings in a self-managed cluster.
## Example commands

```bash
kubectl cluster-info
kubectl get --raw='/readyz?verbose'
kubectl get events -A --sort-by=.metadata.creationTimestamp
kubectl describe pod <pod-name> -n <namespace>
kubectl get validatingwebhookconfigurations,mutatingwebhookconfigurations
kubectl get pods -A -o wide
# Optional: increase client request timeout for a slow operation:
kubectl apply -f <manifest.yaml> --request-timeout=60s
```

## Important notes / practical add-ons

- A longer client timeout may help distinguish a slow request, but it does not fix an unhealthy API server or blocked webhook.
- For managed clusters, use provider control-plane health/diagnostic tools; control-plane logs may not be directly accessible.
Additional production troubleshooting commands
Use these focused commands to narrow down common failure domains.
Workload and container inspection

### Example commands

```bash
kubectl get all -n <namespace>
kubectl get pods -n <namespace> -o wide
kubectl describe pod <pod-name> -n <namespace>
kubectl logs <pod-name> -n <namespace> --all-containers=true
kubectl logs <pod-name> -n <namespace> -c <container-name> --previous
kubectl exec -it <pod-name> -n <namespace> -c <container-name> -- sh
```

Networking and DNS

### Example commands

```bash
kubectl get svc,endpointslice -n <namespace>
kubectl get networkpolicy -A
kubectl get pods -n kube-system -o wide
kubectl run dns-test --image=busybox:1.36 --restart=Never -it --rm -- nslookup kubernetes.default
```

The temporary DNS test requires permission to create pods and access to the image registry.
Storage

### Example commands

```bash
kubectl get pvc,pv -A
kubectl get storageclass
kubectl describe pvc <pvc-name> -n <namespace>
kubectl get pods -A | grep -Ei 'csi|storage'
```

Rollouts and autoscaling

### Example commands

```bash
kubectl get deploy,rs,hpa,pdb -n <namespace>
kubectl rollout status deployment/<deployment-name> -n <namespace>
kubectl rollout history deployment/<deployment-name> -n <namespace>
kubectl get events -n <namespace> --sort-by=.metadata.creationTimestamp
```

Important corrections and version notes
- PodSecurityPolicy (PSP) was removed in Kubernetes v1.25. For modern clusters, investigate Pod Security Admission (PSA) and any installed policy engine.
- Use kubectl get resourcequota and kubectl describe resourcequota to inspect quota usage. kubectl top pods reports live CPU/memory metrics, not quota usage.
- kubectl logs retrieves container logs. For kubelet/system logs on a Linux node, use journalctl -u kubelet (with appropriate node access).
- Pods do not have a phase named Terminating. A terminating pod normally has metadata.deletionTimestamp; the field selector status.phase=Terminating is therefore not the right filter.
- An Ingress object does not itself provide an Ingress controller. A controller must be installed and configured to implement the rules.
- kubectl drain may be blocked by PodDisruptionBudgets. Treat force deletion, bypassing eviction, and deleting storage resources as potentially disruptive operations.
Interview answer framework
When asked how you troubleshoot a Kubernetes issue, answer in this order:
1. Identify scope: cluster, namespace, workload, node, or dependency.
2. Check status: kubectl get <resource> and kubectl get pods -o wide.
3. Inspect details and Events: kubectl describe <resource>.
4. Check logs: kubectl logs, including --previous for restarted containers.
5. Validate dependencies: image registry, ConfigMap/Secret, PVC, Service, DNS, NetworkPolicy, RBAC, and node health.
6. Apply the smallest safe correction; avoid destructive shortcuts.
7. Verify recovery: Ready/Available replicas, successful rollout, healthy endpoints, and application-level response.
8. Prevent recurrence: alerts, resource sizing, probes, policy, capacity, runbooks, and post-incident actions.
Production safety reminders
- Use the correct context and namespace before making changes: kubectl config current-context.
- Prefer declarative, reviewed changes through GitOps or your approved deployment pipeline.
- Do not expose Secret data, kubeconfig credentials, registry passwords, or tokens in logs or screenshots.
- Before deleting pods, PVCs, PVs, or finalizers, understand ownership, controllers, backups, and data-loss implications.
- After a change, verify both Kubernetes health and the application from the user/network path.
