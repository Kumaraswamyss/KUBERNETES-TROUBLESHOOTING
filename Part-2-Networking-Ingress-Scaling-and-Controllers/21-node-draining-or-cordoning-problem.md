# 21. Error: Node draining or cordoning problem

## What it means

Cordon marks a node unschedulable; drain evicts eligible pods so maintenance can be performed. Drain can be blocked by PodDisruptionBudgets or unmanaged pods.

## Troubleshooting

- Check node conditions, current workloads, DaemonSets, local storage, and PodDisruptionBudgets before draining.
- Cordon first if you want to prevent new pods from scheduling while investigating.
- Drain respects disruption budgets; resolve PDB constraints or perform an approved maintenance plan rather than bypassing them casually.
- After maintenance, uncordon the node and verify workloads are healthy.
## Example commands

```bash
kubectl get nodes
kubectl describe node <node-name>
kubectl get pods -A -o wide --field-selector spec.nodeName=<node-name>
kubectl get pdb -A
kubectl cordon <node-name>
kubectl drain <node-name> --ignore-daemonsets
kubectl uncordon <node-name>
```

## Important notes / practical add-ons

- Add --delete-emptydir-data only when you explicitly accept losing data stored in emptyDir volumes.
- Do not use --disable-eviction as a routine workaround; it bypasses normal eviction safeguards.
- DaemonSet pods are not removed by a normal drain; --ignore-daemonsets tells drain to proceed while leaving them.
