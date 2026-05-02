
# Executive Summary

This document records the technical challenges and solutions encountered while deploying Longhorn storage (v1.11.1) using ArgoCD and Kustomize on an on-premise Kubernetes cluster. It serves as a guide for resolving synchronization hangs and resource conflicts in a GitOps workflow.

# Issue 1: Resource Finalizer Deadlock (Namespace stuck in Terminating)

## 1.1 Problem Description

The longhorn-system namespace and the ArgoCD Application were stuck in a Terminating or Syncing state indefinitely. This occurred because Longhorn resources contain "finalizers" - protective metadata that prevents deletion until cleanup logic is executed. When the controller fails, these finalizers block the deletion process.

## 1.2 Debugging Commands

To identify if finalizers are the cause, use:

```bash
# Check namespace status and look for the "finalizers" section
kubectl get ns longhorn-system -o yaml
```

## 1.3 Resolution (The Fix)

We must manually patch the metadata to remove the finalizer array, allowing Kubernetes to release the resource.

```bash
# Step 1: Force remove finalizer from the ArgoCD Application
kubectl patch app longhorn-storage -n argocd --type json -p '[{"op": "remove", "path": "/metadata/finalizers"}]'

# Step 2: Loop through Longhorn CRDs and remove finalizers from stuck resources
for crd in $(kubectl get crd -o name | grep longhorn.io); do
    kubectl get $crd -n longhorn-system -o name | xargs -I {} kubectl patch {} -n longhorn-system --type json -p '[{"op": "remove", "path": "/metadata/finalizers"}]' 2>/dev/null
done

# Step 3: Use the RAW API to finalize the namespace deletion if still stuck
kubectl get ns longhorn-system -o json | jq '.spec.finalizers = []' | kubectl replace --raw "/api/v1/namespaces/longhorn-system/finalize" -f -
```

# Issue 2: Infinite Loop of longhorn-pre-upgrade Job

## 2.1 Problem Description

ArgoCD repeatedly attempted to run a batch job named longhorn-pre-upgrade. This is a Helm Hook meant to verify environment readiness. In a Kustomize-based ArgoCD setup, this hook can loop if it fails to detect a successful completion or if there are metadata conflicts from previous failed installs.

## 2.2 Debugging Commands

Check the logs of the specific job pod to see why it is failing or waiting:

```bash
# Find the pod name
kubectl get pods -n longhorn-system | grep pre-upgrade

# Check logs for environment errors (e.g., missing iSCSI)
kubectl logs <pod-name> -n longhorn-system
```

## 2.3 Resolution (The Fix)

Since the environment was verified manually as healthy, the solution was to disable the pre-upgrade checker in the kustomization.yaml file to allow the main installation to proceed.

```yaml
# infrastructure/longhorn/kustomization.yaml
helmCharts:
  - name: longhorn
    repo: https://charts.longhorn.io
    version: 1.11.1
    releaseName: longhorn
    valuesInline:
      preUpgradeChecker:
        jobEnabled: false # Disables the looping hook
```

# Issue 3: Cluster-Scoped Resource Conflicts (Already Exists)

## 3.1 Problem Description

ArgoCD reported SyncFailed because resources like ClusterRole and ClusterRoleBinding already existed on the cluster. These resources are global and are not deleted automatically when a namespace is deleted.

## 3.2 Resolution (The Fix)

Manual cleanup: remove the orphaned global resources.

ArgoCD configuration: enable the Replace option in the Application manifest to allow ArgoCD to overwrite existing resources.

Cleanup commands:

```bash
kubectl delete clusterrole longhorn-role
kubectl delete clusterrolebinding longhorn-bind longhorn-support-bundle
```

ArgoCD Application sync policy:

```yaml
syncPolicy:
  automated:
    prune: true
    selfHeal: true
  syncOptions:
    - CreateNamespace=true
    - Replace=true  # Crucial for overwriting existing resources
    - ServerSideApply=true
```

# Final Verification

After applying these fixes, the system reached a stable state:

- StorageClass status: longhorn (default) and longhorn-static created successfully.
- Pod status: all components (Manager, CSI Plugins, UI) are in Running state across nodes k8s-worker-1 and k8s-worker-2.