# 20. Error: Rolling update stuck or not progressing

## What it means

A Deployment rollout cannot make progress because new pods are not becoming Ready, old pods cannot be replaced, or the Deployment is paused/blocked.

## Troubleshooting

- Check rollout status, Deployment conditions, ReplicaSets, and pod Events.
- Inspect new pod image, pull errors, startup failures, readiness probes, resource requests, and scheduling constraints.
- Check maxSurge/maxUnavailable, PodDisruptionBudget interactions, and available cluster capacity.
- Compare the new image/configuration with the previous working revision; roll back if the release is confirmed bad.
## Example commands

```bash
kubectl rollout status deployment/<deployment-name> -n <namespace>
kubectl describe deployment <deployment-name> -n <namespace>
kubectl get rs -n <namespace>
kubectl get pods -n <namespace> -o wide
kubectl describe pod <new-pod-name> -n <namespace>
kubectl rollout history deployment/<deployment-name> -n <namespace>
kubectl rollout undo deployment/<deployment-name> -n <namespace>
# Set a new image when that is the intended fix:
kubectl set image deployment/<deployment-name> <container-name>=<new-image> -n <namespace>
```

## Important notes / practical add-ons

- Use a valid immutable image tag or digest in production rather than relying on a mutable latest tag.
- Roll back only after confirming the previous ReplicaSet is the desired safe version.
