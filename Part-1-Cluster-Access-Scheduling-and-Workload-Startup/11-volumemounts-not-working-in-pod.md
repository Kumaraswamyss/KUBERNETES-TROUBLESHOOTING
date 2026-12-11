# 11. Error: VolumeMounts not working in pod

## What it means

The volume may not exist, may not be bound, may be mounted at the wrong path, or the container may lack required permissions.

## Troubleshooting

- Compare volumes and volumeMounts names in the pod specification; the names must match.
- Check PVC status, PV details, mountPath, readOnly, subPath, and referenced Secret/ConfigMap keys.
- Inspect pod Events for FailedMount, MountVolume.SetUp failed, attach/detach, or permission errors.
- Check filesystem ownership, securityContext runAsUser/fsGroup, and storage backend permissions.
## Example commands

```bash
kubectl describe pod <pod-name> -n <namespace>
kubectl get pod <pod-name> -n <namespace> -o yaml
kubectl get pvc -n <namespace>
kubectl describe pvc <pvc-name> -n <namespace>
kubectl get pv
kubectl get events -n <namespace> --sort-by=.metadata.creationTimestamp
```

## Important notes / practical add-ons

- Do not delete a PVC/PV to troubleshoot until reclaimPolicy, backups, and data-retention impact are understood.
- Check whether the storage driver supports the requested access mode and mount options.
