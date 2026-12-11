# 17. Error: Custom Resource Definition (CRD) not creating resources

## What it means

The CRD may be invalid or not Established, the custom resource may not match its schema, or the controller/operator may not be reconciling it.

## Troubleshooting

- Check whether the CRD exists and has Established=True.
- Validate apiVersion, kind, metadata, and spec against the CRD's OpenAPI schema.
- Inspect controller/operator pod status and logs; confirm it watches the relevant namespace and resource version.
- Check RBAC permissions, admission webhooks, and conversion webhook health.
## Example commands

```bash
kubectl get crd
kubectl describe crd <crd-name>
kubectl get crd <crd-name> -o yaml
kubectl api-resources
kubectl get <resource-kind> -A
kubectl get pods -n <operator-namespace>
kubectl logs deployment/<operator-deployment> -n <operator-namespace>
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

## Important notes / practical add-ons

- A CRD registers a new API type; a controller/operator usually performs the actual reconciliation or creates dependent resources.
- Check the custom resource's exact group/version/kind before using kubectl get.
