# 19. Error: Resource quota exceeded

## What it means

The namespace has reached a configured quota for CPU, memory, storage, object count, or another resource, so Kubernetes rejects additional requests.

## Troubleshooting

- Inspect ResourceQuota hard limits and current usage in the affected namespace.
- Check LimitRange defaults/minimums/maximums and the resource requests/limits of the rejected workload.
- Identify stale workloads or unused PVCs; obtain approval before deleting resources.
- Request a quota increase or right-size the workload if the workload legitimately needs more resources.
## Example commands

```bash
kubectl get resourcequota -n <namespace>
kubectl describe resourcequota -n <namespace>
kubectl get limitrange -n <namespace>
kubectl get pods -n <namespace>
kubectl get pvc -n <namespace>
kubectl get events -n <namespace> --sort-by=.metadata.creationTimestamp
```

## Important notes / practical add-ons

- kubectl top pods shows observed CPU/memory usage; it does not show quota consumption and is not a substitute for kubectl describe resourcequota.
- Quota admission errors often appear in the command output or namespace Events.
