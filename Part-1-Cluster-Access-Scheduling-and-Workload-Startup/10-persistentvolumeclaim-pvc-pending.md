# 10. Error: PersistentVolumeClaim (PVC) Pending

## What it means

The claim has not been bound to a suitable PersistentVolume, or dynamic provisioning has failed.

## Troubleshooting

- Describe the PVC and inspect Events for storage capacity, access mode, topology, or provisioner errors.
- Verify the requested StorageClass exists and its provisioner/controller is healthy.
- Check volume size, accessModes, volumeMode, allowed topology, and whether a matching static PV exists.
- For cloud disks, check CSI driver health, cloud permissions, quotas, and zone constraints.
## Example commands

```bash
kubectl get pvc -n <namespace>
kubectl describe pvc <pvc-name> -n <namespace>
kubectl get pv
kubectl get storageclass
kubectl describe storageclass <storageclass-name>
kubectl get pods -A | grep -i csi
```

## Important notes / practical add-ons

- kubectl describe storageclass is valid when a StorageClass name is supplied; use kubectl get storageclass to list them.
- Some volume types are zone-specific and may not attach to a node in another availability zone.
