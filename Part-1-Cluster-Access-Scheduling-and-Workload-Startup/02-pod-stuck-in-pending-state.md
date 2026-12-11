# 2. Error: Pod stuck in Pending state

## What it means

The scheduler has not assigned the pod to a node, or a volume/setup dependency is preventing it from progressing.

## Troubleshooting

- Read pod Events first; look for FailedScheduling, unbound PVC, taints, affinity mismatch, or topology constraints.
- Check CPU/memory requests against node allocatable capacity; scheduling is based primarily on requests, not current usage.
- Verify node selectors, node affinity, taints/tolerations, topology spread constraints, and namespace quota.
- Check whether the PVC is Bound and whether the StorageClass/provisioner is functioning.
## Example commands

```bash
kubectl get pods -n <namespace> -o wide
kubectl describe pod <pod-name> -n <namespace>
kubectl get events -n <namespace> --sort-by=.metadata.creationTimestamp
kubectl get nodes --show-labels
kubectl describe nodes
kubectl get pvc -n <namespace>
kubectl get resourcequota -n <namespace>
```

## Important notes / practical add-ons

- Pending is a pod phase, not a diagnosis. The Events section of describe pod usually identifies the blocker.
- Check init containers and scheduling constraints separately if the pod has been assigned to a node.
