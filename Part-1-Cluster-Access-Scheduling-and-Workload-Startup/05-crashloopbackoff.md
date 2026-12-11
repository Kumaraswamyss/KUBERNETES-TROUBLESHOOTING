# 5. Error: CrashLoopBackOff

## What it means

A container starts, exits, and is repeatedly restarted. CrashLoopBackOff is the restart backoff state, not the root cause.

## Troubleshooting

- Read current and previous container logs; the previous logs are especially useful after a restart.
- Inspect pod Events, exit code, termination reason, startup command, arguments, and environment variables.
- Check liveness/readiness/startup probes, application configuration, mounted files, permissions, and dependencies.
- Check memory limits for OOMKilled and investigate application exceptions or failed migrations.
## Example commands

```bash
kubectl logs <pod-name> -n <namespace> -c <container-name>
kubectl logs <pod-name> -n <namespace> -c <container-name> --previous
kubectl describe pod <pod-name> -n <namespace>
kubectl get pod <pod-name> -n <namespace> -o yaml
kubectl get events -n <namespace> --sort-by=.metadata.creationTimestamp
```

## Important notes / practical add-ons

- Exit code 137 often indicates SIGKILL and may be associated with OOM; confirm the Last State reason rather than assuming.
- Use kubectl exec only while the container is running and only when the image contains the required shell/tools.
