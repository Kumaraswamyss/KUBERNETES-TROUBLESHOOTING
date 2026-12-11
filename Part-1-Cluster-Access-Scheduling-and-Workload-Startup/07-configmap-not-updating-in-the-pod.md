# 7. Error: ConfigMap not updating in the pod

## What it means

The ConfigMap object may have changed, but the application may still be using old configuration.

## Troubleshooting

- Confirm that the ConfigMap was updated in the correct namespace and that the pod references the correct name/key.
- Mounted ConfigMap volumes are updated eventually, but the application may need to reload the file.
- ConfigMap values injected as environment variables do not update inside an already-running container; recreate the pods.
- Check whether the volume uses subPath; subPath-mounted ConfigMap content does not receive automatic updates.
## Example commands

```bash
kubectl get configmap <configmap-name> -n <namespace> -o yaml
kubectl describe pod <pod-name> -n <namespace>
kubectl get deployment <deployment-name> -n <namespace> -o yaml
kubectl rollout restart deployment/<deployment-name> -n <namespace>
kubectl rollout status deployment/<deployment-name> -n <namespace>
```

## Important notes / practical add-ons

- Restart only the workload that consumes the changed configuration, and verify that the new pods become Ready.
- Do not assume a ConfigMap update automatically reloads the application process.
