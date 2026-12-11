# 13. Error: ServiceAccount permissions / RBAC failure

## What it means

A pod's ServiceAccount identity does not have permission to perform the requested Kubernetes API operation.

## Troubleshooting

- Confirm which ServiceAccount the pod uses; if none is specified, the namespace default ServiceAccount is used.
- Check Role/RoleBinding for namespace-scoped access or ClusterRole/ClusterRoleBinding for cluster-wide access.
- Test the exact permission as the ServiceAccount identity.
- Check automountServiceAccountToken and token projection if the application needs to call the API.
## Example commands

```bash
kubectl get pod <pod-name> -n <namespace> -o jsonpath='{.spec.serviceAccountName}'
kubectl get serviceaccount -n <namespace>
kubectl auth can-i list pods -n <namespace> --as=system:serviceaccount:<namespace>:<serviceaccount-name>
kubectl get roles,rolebindings -n <namespace>
kubectl get clusterroles,clusterrolebindings
kubectl describe rolebinding <rolebinding-name> -n <namespace>
```

## Important notes / practical add-ons

- RBAC permissions for a ServiceAccount are different from the permissions of the human user running kubectl.
- Grant only the minimum verbs and resources required; avoid binding cluster-admin to application ServiceAccounts.
