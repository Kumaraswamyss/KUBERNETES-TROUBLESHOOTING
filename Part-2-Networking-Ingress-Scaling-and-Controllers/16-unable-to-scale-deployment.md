# 16. Error: Unable to scale deployment

## What it means

The desired replica count cannot be reached, or an autoscaler/controller is setting a different desired count.

## Troubleshooting

- Check Deployment desired/current/available replicas and its Events.
- Inspect pod scheduling, quota, node capacity, image pulls, and readiness probes.
- If HPA is enabled, inspect its metrics and target values; manual scaling can be overwritten by an HPA.
- Check rollout status and whether a deployment strategy or maxSurge/maxUnavailable setting is delaying progress.
## Example commands

```bash
kubectl get deployments -n <namespace>
kubectl describe deployment <deployment-name> -n <namespace>
kubectl scale deployment/<deployment-name> --replicas=3 -n <namespace>
kubectl get hpa -n <namespace>
kubectl describe hpa <hpa-name> -n <namespace>
kubectl get pods -n <namespace> -o wide
kubectl rollout status deployment/<deployment-name> -n <namespace>
```

## Important notes / practical add-ons

- Replace 3 with the required replica count.
- If an HPA manages the Deployment, update the HPA target/min/max rather than repeatedly scaling the Deployment manually.
