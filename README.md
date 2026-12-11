# Kubernetes Troubleshooting

A practical, command-focused Kubernetes troubleshooting reference for
DevOps, SRE, Kubernetes administrators, and interview preparation.

Each issue is maintained as a separate Markdown file so it can be
searched, reviewed, and updated independently.

## Repository structure

``` text
KUBERNETES-TROUBLESHOOTING/
├── README.md
├── CONTRIBUTING.md
├── Part-1-Cluster-Access-Scheduling-and-Workload-Startup/
│   ├── 01-unable-to-connect-to-the-cluster.md
│   ├── 02-pod-stuck-in-pending-state.md
│   ├── ...
│   └── 14-nodeselector-not-working.md
└── Part-2-Networking-Ingress-Scaling-and-Controllers/
    ├── 15-ingress-not-routing-traffic.md
    ├── ...
    └── 22-resource-creation-timeout.md
```

## Troubleshooting index

### Part 1 --- Cluster access, scheduling & workload startup

  -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
                           No. Topic                   File
  ---------------------------- ----------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------
                             1 Unable to connect to    [01-unable-to-connect-to-the-cluster.md](Part-1-Cluster-Access-Scheduling-and-Workload-Startup/01-unable-to-connect-to-the-cluster.md)
                               the cluster             

                             2 Pod stuck in Pending    [02-pod-stuck-in-pending-state.md](Part-1-Cluster-Access-Scheduling-and-Workload-Startup/02-pod-stuck-in-pending-state.md)
                               state                   

                             3 Insufficient resources  [03-insufficient-resources-to-schedule-pod.md](Part-1-Cluster-Access-Scheduling-and-Workload-Startup/03-insufficient-resources-to-schedule-pod.md)
                               to schedule pod         

                             4 ImagePullBackOff /      [04-imagepullbackoff-errimagepull.md](Part-1-Cluster-Access-Scheduling-and-Workload-Startup/04-imagepullbackoff-errimagepull.md)
                               ErrImagePull            

                             5 CrashLoopBackOff        [05-crashloopbackoff.md](Part-1-Cluster-Access-Scheduling-and-Workload-Startup/05-crashloopbackoff.md)

                             6 Unauthorized access /   [06-unauthorized-access-forbidden.md](Part-1-Cluster-Access-Scheduling-and-Workload-Startup/06-unauthorized-access-forbidden.md)
                               Forbidden               

                             7 ConfigMap not updating  [07-configmap-not-updating-in-the-pod.md](Part-1-Cluster-Access-Scheduling-and-Workload-Startup/07-configmap-not-updating-in-the-pod.md)
                               in the pod              

                             8 Service not reachable   [08-service-not-reachable.md](Part-1-Cluster-Access-Scheduling-and-Workload-Startup/08-service-not-reachable.md)

                             9 Node not Ready          [09-node-not-ready.md](Part-1-Cluster-Access-Scheduling-and-Workload-Startup/09-node-not-ready.md)

                            10 PersistentVolumeClaim   [10-persistentvolumeclaim-pvc-pending.md](Part-1-Cluster-Access-Scheduling-and-Workload-Startup/10-persistentvolumeclaim-pvc-pending.md)
                               (PVC) Pending           

                            11 VolumeMounts not        [11-volumemounts-not-working-in-pod.md](Part-1-Cluster-Access-Scheduling-and-Workload-Startup/11-volumemounts-not-working-in-pod.md)
                               working in pod          

                            12 Pod Security Policy     [12-pod-security-policy-psp-blocking-pod.md](Part-1-Cluster-Access-Scheduling-and-Workload-Startup/12-pod-security-policy-psp-blocking-pod.md)
                               (PSP) blocking pod      

                            13 ServiceAccount          [13-serviceaccount-permissions-rbac-failure.md](Part-1-Cluster-Access-Scheduling-and-Workload-Startup/13-serviceaccount-permissions-rbac-failure.md)
                               permissions / RBAC      
                               failure                 

                            14 NodeSelector not        [14-nodeselector-not-working.md](Part-1-Cluster-Access-Scheduling-and-Workload-Startup/14-nodeselector-not-working.md)
                               working                 
  -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### Part 2 --- Networking, Ingress, scaling & controllers

  ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
                           No. Topic                 File
  ---------------------------- --------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
                            15 Ingress not routing   [15-ingress-not-routing-traffic.md](Part-2-Networking-Ingress-Scaling-and-Controllers/15-ingress-not-routing-traffic.md)
                               traffic               

                            16 Unable to scale       [16-unable-to-scale-deployment.md](Part-2-Networking-Ingress-Scaling-and-Controllers/16-unable-to-scale-deployment.md)
                               deployment            

                            17 Custom Resource       [17-custom-resource-definition-crd-not-creating-resources.md](Part-2-Networking-Ingress-Scaling-and-Controllers/17-custom-resource-definition-crd-not-creating-resources.md)
                               Definition (CRD) not  
                               creating resources    

                            18 Pod stuck in          [18-pod-stuck-in-terminating-state.md](Part-2-Networking-Ingress-Scaling-and-Controllers/18-pod-stuck-in-terminating-state.md)
                               Terminating state     

                            19 Resource quota        [19-resource-quota-exceeded.md](Part-2-Networking-Ingress-Scaling-and-Controllers/19-resource-quota-exceeded.md)
                               exceeded              

                            20 Rolling update stuck  [20-rolling-update-stuck-or-not-progressing.md](Part-2-Networking-Ingress-Scaling-and-Controllers/20-rolling-update-stuck-or-not-progressing.md)
                               or not progressing    

                            21 Node draining or      [21-node-draining-or-cordoning-problem.md](Part-2-Networking-Ingress-Scaling-and-Controllers/21-node-draining-or-cordoning-problem.md)
                               cordoning problem     

                            22 Resource creation     [22-resource-creation-timeout.md](Part-2-Networking-Ingress-Scaling-and-Controllers/22-resource-creation-timeout.md)
                               timeout               
  ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Standard format used in every troubleshooting file

1.  **What it means** --- short explanation of the symptom.
2.  **Troubleshooting** --- investigation steps in a practical order.
3.  **Example commands** --- `kubectl` and, where appropriate, Linux
    commands.
4.  **Important notes / practical add-ons** --- production
    considerations and common pitfalls.

## Recommended troubleshooting workflow

``` bash
kubectl config current-context
kubectl cluster-info
kubectl get nodes -o wide
kubectl get pods -A -o wide
kubectl get events -A --sort-by=.metadata.creationTimestamp
kubectl get deployments,services,ingress -A
kubectl top nodes
kubectl top pods -A
```

> Note: `kubectl top` requires Metrics Server or a compatible metrics
> API. A failure of `kubectl top` alone does not prove that the cluster
> is unhealthy.

## Part 3 --- kubectl Cheat Sheet

Quick-reference commands for current Kubernetes operations, based on the
official kubectl reference.

[Open the kubectl Cheat Sheet](Part-3-Kubectl-Cheat-Sheet/README.md)


### Part 4 --- Production-level Kubernetes interview questions & answers

Production-oriented interview preparation with real-world scenarios,
investigation commands, operational trade-offs, and current platform
engineering topics.

[Open Part 4 --- Production-Level Kubernetes Interview
Q&A](Part-4-Production-Level-Kubernetes-Interview-QA/README.md)

## How to use

-   Open the relevant error file and follow the investigation steps in
    order.
-   Replace placeholders such as `<namespace>`, `<pod-name>`, and
    `<node-name>` before running commands.
-   Confirm the active Kubernetes context before making changes.
-   Prefer the smallest safe correction and verify recovery after each
    change.
-   Treat force deletion, storage deletion, and security-policy changes
    as potentially disruptive operations.

## Scope

This repository is a learning and operational reference. Commands may
require cluster-specific permissions, names, and adjustments. Always
follow your organization's change-management and production-access
procedures.


