# 6. Error: Unauthorized access / Forbidden

## What it means

The API server rejected the request. Unauthorized usually means authentication failed; Forbidden usually means the identity is authenticated but lacks authorization.

## Troubleshooting

- Confirm the current context and identity; verify kubeconfig credentials or token/certificate validity.
- Check RBAC Role/ClusterRole rules and RoleBinding/ClusterRoleBinding subjects.
- Test the exact verb, resource, namespace, and identity using kubectl auth can-i.
- For cloud-managed clusters, also verify cloud IAM-to-Kubernetes identity mapping and provider-specific access configuration.
## Example commands

```bash
kubectl config current-context
kubectl auth whoami
kubectl auth can-i --list
kubectl auth can-i get pods -n <namespace>
kubectl get roles,rolebindings -n <namespace>
kubectl get clusterroles,clusterrolebindings
kubectl config view --minify
```

## Important notes / practical add-ons

- Use --as only when you are authorized to impersonate the specified identity.
- Never share bearer tokens, client private keys, or unredacted kubeconfig files.
