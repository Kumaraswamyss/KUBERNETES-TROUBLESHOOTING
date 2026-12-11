# 15. Error: Ingress not routing traffic

## What it means

Ingress rules are not being translated into working proxy/load-balancer configuration, or the request does not match the configured host/path/backend.

## Troubleshooting

- Verify an Ingress controller is installed and its pods are Ready; an Ingress resource alone does not implement routing.
- Check ingressClassName, host, path, pathType, backend Service name, and backend Service port.
- Confirm the backend Service has ready endpoints and that DNS points to the controller/load balancer.
- Inspect TLS Secret, controller logs, annotations, NetworkPolicy, and cloud load balancer/firewall rules.
## Example commands

```bash
kubectl get ingress -A
kubectl describe ingress <ingress-name> -n <namespace>
kubectl get ingressclass
kubectl get svc,endpointslice -n <namespace>
kubectl get pods -n <ingress-controller-namespace> -o wide
kubectl logs deployment/<controller-deployment> -n <ingress-controller-namespace>
kubectl get secret <tls-secret-name> -n <namespace>
```

## Important notes / practical add-ons

- Controller names and namespaces differ by implementation (for example, NGINX or a cloud-provider controller).
- Test DNS, TLS, host header, and path independently to isolate where routing fails.
