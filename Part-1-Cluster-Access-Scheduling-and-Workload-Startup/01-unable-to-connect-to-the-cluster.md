# 1. Error: Unable to connect to the cluster

## What it means

The kubectl client cannot reach the Kubernetes API server, or the selected kubeconfig context/credentials are incorrect.

## Troubleshooting

- Confirm the active context, cluster endpoint, and user credentials in kubeconfig.
- Check DNS, routing, VPN/bastion access, firewall rules, and security groups between the client and API endpoint.
- On a self-managed cluster, verify the API server and control-plane health; on a managed cluster, check provider-side cluster status.
- Check whether the certificate has expired or the API endpoint has changed.
## Example commands

```bash
kubectl config current-context
kubectl config get-contexts
kubectl config view --minify
kubectl cluster-info
kubectl get --raw='/readyz?verbose'
# From a host with network access to the API endpoint:
nc -vz <api-server-host> 6443
```

## Important notes / practical add-ons

- Do not paste kubeconfig contents into tickets or chat; it may contain credentials.
- Port 6443 is the common Kubernetes API port, but the actual endpoint/port may differ.
