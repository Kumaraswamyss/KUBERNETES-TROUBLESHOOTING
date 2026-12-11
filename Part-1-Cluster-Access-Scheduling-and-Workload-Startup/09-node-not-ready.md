# 9. Error: Node not Ready

## What it means

The control plane is not receiving a healthy status from the node, or a node condition such as memory/disk/PID pressure is affecting readiness.

## Troubleshooting

- Inspect node conditions, Events, capacity, and allocatable resources.
- Check kubelet and container runtime service status and logs on the affected node.
- Verify node-to-control-plane connectivity, certificates, DNS, CNI networking, disk space, and clock synchronization.
- Check for MemoryPressure, DiskPressure, PIDPressure, NetworkUnavailable, and runtime errors.
## Example commands

```bash
kubectl get nodes -o wide
kubectl describe node <node-name>
kubectl get events -A --sort-by=.metadata.creationTimestamp
# Run on the affected Linux node:
sudo systemctl status kubelet
sudo journalctl -u kubelet -n 200 --no-pager
sudo systemctl status containerd
df -h
free -h
```

## Important notes / practical add-ons

- kubectl logs is for container logs; it does not retrieve kubelet system logs from a node.
- Use SSH or your approved node access method to inspect journalctl. In managed Kubernetes, use the provider's node diagnostics/logging facilities.
