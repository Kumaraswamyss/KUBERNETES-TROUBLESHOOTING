# 3. Error: Insufficient resources to schedule pod

## What it means

No node has enough schedulable CPU or memory (or another requested resource such as ephemeral storage) to satisfy the pod's requests.

## Troubleshooting

- Inspect requests and limits in every container, including init containers.
- Compare pod requests with node Allocatable and already requested resources.
- Check whether namespace ResourceQuota or LimitRange restrictions are involved.
- Consider right-sizing requests, adding node capacity, or using a suitable node pool; do not simply remove limits without capacity planning.
## Example commands

```bash
kubectl describe pod <pod-name> -n <namespace>
kubectl describe nodes
kubectl top nodes
kubectl get resourcequota -n <namespace>
kubectl describe resourcequota -n <namespace>
kubectl get limitrange -n <namespace>
kubectl get pod <pod-name> -n <namespace> -o yaml
```

## Important notes / practical add-ons

- kubectl top shows observed usage; scheduler placement is driven by resource requests and allocatable capacity.
- Check extended resources such as GPUs and ephemeral-storage requests when relevant.
