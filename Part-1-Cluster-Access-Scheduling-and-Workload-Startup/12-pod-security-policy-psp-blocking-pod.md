# 12. Error: Pod Security Policy (PSP) blocking pod

## What it means

On older Kubernetes clusters, PodSecurityPolicy could reject pods that violated security requirements. PSP was removed in Kubernetes v1.25.

## Troubleshooting

- For Kubernetes v1.25 and later, inspect Pod Security Admission (PSA) namespace labels and audit/warn/enforce settings.
- Check securityContext settings such as privileged, runAsNonRoot, allowPrivilegeEscalation, capabilities, seccomp, and hostPath usage.
- Inspect admission-controller Events and API server audit logs where available.
- Use an approved policy engine such as Kyverno or Gatekeeper if the cluster uses one.
## Example commands

```bash
kubectl version
kubectl get namespace <namespace> --show-labels
kubectl describe namespace <namespace>
kubectl get pod <pod-name> -n <namespace> -o yaml
kubectl get events -n <namespace> --sort-by=.metadata.creationTimestamp
# Older clusters only (PSP existed before Kubernetes v1.25):
kubectl get podsecuritypolicies
```

## Important notes / practical add-ons

- The source notes mention kubectl get psp. This command is not applicable to Kubernetes v1.25+ because PSP was removed.
- Do not weaken namespace security enforcement as a quick fix; identify the specific policy violation and correct the workload.
