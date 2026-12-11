# 8. Error: Service not reachable

## What it means

The Service has no usable backend endpoints, selects the wrong pods, targets the wrong port, or traffic is blocked along the network path.

## Troubleshooting

- Check Service selector labels against the actual pod labels.
- Verify EndpointSlices contain ready pod IPs and confirm port/targetPort/protocol.
- Test connectivity from a pod inside the cluster; distinguish DNS failure from TCP connection failure and application failure.
- Check NetworkPolicy, CNI health, node firewall/security rules, and cloud load balancer configuration where applicable.
## Example commands

```bash
kubectl get svc <service-name> -n <namespace> -o yaml
kubectl describe svc <service-name> -n <namespace>
kubectl get endpointslice -n <namespace> -l kubernetes.io/service-name=<service-name>
kubectl get pods -n <namespace> --show-labels
kubectl get networkpolicy -n <namespace>
kubectl get pods -n <namespace> -o wide
```

## Important notes / practical add-ons

- An empty Endpoints/EndpointSlice list commonly points to selector mismatch or pods that are not Ready.
- Check service port versus targetPort carefully; clients connect to the Service port, while traffic is forwarded to targetPort.
