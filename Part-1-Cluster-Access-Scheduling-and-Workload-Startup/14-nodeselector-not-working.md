# 14. Error: NodeSelector not working

## What it means

The pod cannot be scheduled because no eligible node has all labels required by nodeSelector, or other scheduling constraints conflict.

## Troubleshooting

- Inspect the pod's nodeSelector and node affinity requirements.
- List node labels and confirm exact key/value spelling and case.
- Check taints/tolerations, resource availability, and other scheduling constraints.
- Confirm labels are applied to the intended nodes and have not been removed.
## Example commands

```bash
kubectl get pod <pod-name> -n <namespace> -o yaml
kubectl get nodes --show-labels
kubectl describe pod <pod-name> -n <namespace>
kubectl describe node <node-name>
kubectl get nodes -L <label-key>
```

## Important notes / practical add-ons

- nodeSelector requires every specified label to match. For more expressive rules, use nodeAffinity.
- Do not add labels blindly in production; verify the node pool and workload placement policy first.
