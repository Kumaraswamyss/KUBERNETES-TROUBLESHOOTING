# 4. Error: ImagePullBackOff / ErrImagePull

## What it means

The kubelet cannot download the container image. Kubernetes retries with backoff.

## Troubleshooting

- Check the image repository, name, tag, and registry hostname for spelling mistakes.
- Confirm the tag exists and the registry is reachable from the worker node.
- For private registries, verify imagePullSecrets exist in the same namespace and are referenced by the pod or ServiceAccount.
- Check registry rate limits, TLS/certificate trust, DNS, proxy, and node egress rules.
## Example commands

```bash
kubectl describe pod <pod-name> -n <namespace>
kubectl get pod <pod-name> -n <namespace> -o jsonpath='{.spec.containers[*].image}'
kubectl get secrets -n <namespace>
kubectl get serviceaccount <serviceaccount-name> -n <namespace> -o yaml
kubectl get events -n <namespace> --sort-by=.metadata.creationTimestamp
```

## Important notes / practical add-ons

- Common Events include unauthorized, manifest unknown, not found, TLS handshake error, and rate limit exceeded.
- Do not put registry passwords directly in a Pod YAML file; use a Kubernetes Secret or an approved external secret integration.
