# 18. Error: Pod stuck in Terminating state

## What it means

The pod has not completed graceful shutdown, is blocked by a finalizer, is unable to unmount storage, or the node/kubelet is unreachable.

## Troubleshooting

- Inspect pod Events, deletion timestamp, finalizers, and container termination state.
- Check preStop hooks and terminationGracePeriodSeconds; investigate stuck processes or volume unmounts.
- Verify node and kubelet health, and check storage detach/mount operations.
- Use force deletion only after understanding the impact and confirming the workload/data safety.
## Example commands

```bash
kubectl get pods -A --field-selector=status.phase=Running
kubectl get pod <pod-name> -n <namespace> -o yaml
kubectl describe pod <pod-name> -n <namespace>
kubectl get events -n <namespace> --sort-by=.metadata.creationTimestamp
# Last resort only, after impact assessment:
kubectl delete pod <pod-name> -n <namespace> --grace-period=0 --force
```

## Important notes / practical add-ons

- The field selector status.phase=Terminating is not a reliable way to list terminating pods; Terminating is reflected by deletionTimestamp, not a Pod phase.
- Force deletion removes the API object without waiting for confirmation that the process stopped on the node. It can risk duplicate processes or data corruption.
