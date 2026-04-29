# Project Documentation: Data Layer Infrastructure

## 1) Storage Layer: Longhorn Distributed Storage
**Purpose:** Replace the HostPath limitation where data is tied to a single VM by using distributed block storage.

**Why we need it:** In a 3-node cluster, we need high availability. If one VM fails, Longhorn keeps replicas on the remaining nodes so the database can restart without data loss.

**How it works (flow):**
1. A PostgreSQL StatefulSet requests a PVC.
2. The PVC uses `storageClassName: longhorn`.
3. Longhorn dynamically provisions a PV and attaches it to the scheduled node.
4. Longhorn maintains volume replicas across nodes for HA.

**Setup overview:**
- Installed `open-iscsi` and `nfs-common` on all three nodes.
- Deployed Longhorn via manifests to manage local disks.
- Used the `longhorn` StorageClass for dynamic provisioning.

**How to check:**
```bash
kubectl get storageclass
kubectl get pvc -n healthcare-db
kubectl get pv
kubectl get pods -n longhorn-system
```

---

## 2) Database Architecture: Kustomize (Base and Overlays)
**Pattern:** DRY (Don't Repeat Yourself) with a shared base and per-service overlays.

**Base:** Generic PostgreSQL template (StatefulSet + Headless Service).

**Overlays:** Service-specific configuration for:
- auth
- payment
- appointment
- medical-record
- clinic

**Technical highlights:**
- **StatefulSet** is used to preserve stable network identities and PVC binding.
- **PGDATA subpath** fixes `initdb` errors caused by `lost+found` on the mount point by writing data to `/var/lib/postgresql/data/pgdata`.

**Deployment flow:**
1. Update the Git repository.
2. ArgoCD detects changes and syncs.
3. The overlay renders a unique DB instance.
4. The StatefulSet creates a PVC and Pod.
5. Longhorn provisions storage and attaches it to the Pod.

---

## 3) Security: Secrets Management
**Approach:** Credentials are not stored in Git.

**Execution:** Each service has its own Secret in the `healthcare-db` namespace, created out-of-band (for example with `kubectl create secret`).

**Injection:** Secrets are referenced via `secretKeyRef` and injected as environment variables in the PostgreSQL containers.

# 1. Secret cho Appointment
kubectl create secret generic appointment-db-secret \
  --from-literal=POSTGRES_DB=appointment_db \
  --from-literal=POSTGRES_USER=admin \
  --from-literal=POSTGRES_PASSWORD=adminpassword123 \
  -n healthcare-db

# 2. Secret cho Auth
kubectl create secret generic auth-db-secret \
  --from-literal=POSTGRES_DB=auth_db \
  --from-literal=POSTGRES_USER=admin \
  --from-literal=POSTGRES_PASSWORD=adminpassword123 \
  -n healthcare-db

# 3. Secret cho Clinic
kubectl create secret generic clinic-db-secret \
  --from-literal=POSTGRES_DB=clinic_db \
  --from-literal=POSTGRES_USER=admin \
  --from-literal=POSTGRES_PASSWORD=adminpassword123 \
  -n healthcare-db

# 4. Secret cho Medical Record
kubectl create secret generic medical-record-db-secret \
  --from-literal=POSTGRES_DB=medical_db \
  --from-literal=POSTGRES_USER=admin \
  --from-literal=POSTGRES_PASSWORD=adminpassword123 \
  -n healthcare-db

# 5. Secret cho Payment
kubectl create secret generic payment-db-secret \
  --from-literal=POSTGRES_DB=payment_db \
  --from-literal=POSTGRES_USER=admin \
  --from-literal=POSTGRES_PASSWORD=adminpassword123 \
  -n healthcare-db

**How to verify Secret references:**
```bash
kubectl describe statefulset -n healthcare-db | grep -A5 POSTGRES_
kubectl get secret -n healthcare-db
```

---

## 4) Deployment Workflow: ArgoCD (GitOps)
**Role:** ArgoCD is the single source of truth, syncing manifests from Gitea to the cluster.

**Configuration decisions:**
- **Namespace strategy:** `healthcare-db` is used to isolate the data layer.
- **Auto-create namespace:** Enabled to ensure the namespace exists.
- **Sync policy:** Configured with prune and retry to keep cluster state aligned with Git.

**How to check ArgoCD sync:**
```bash
kubectl get applications -n argocd
kubectl describe application <app-name> -n argocd
```

---

## 5) Redis Cache (Shared)
**Why we use it:** Shared cache for cross-service performance and rate-limiting use cases.

**Architecture:** Single Deployment and Service in the `healthcare-db` namespace. It is cache-only and does not use persistent storage.

**How to check:**
```bash
kubectl get deployment,svc -n healthcare-db | grep redis
kubectl get pods -n healthcare-db -l app=healthcare-redis
```

---

## 6) Connecting and Validating

### Connect to PostgreSQL
```bash
kubectl get svc -n healthcare-db
kubectl port-forward -n healthcare-db svc/auth-db-postgres 5432:5432
psql "host=127.0.0.1 port=5432 user=<user> dbname=<db>"
```

### Connect to Redis
```bash
kubectl port-forward -n healthcare-db svc/healthcare-redis 6379:6379
redis-cli -h 127.0.0.1 -p 6379 ping
```

### Health checks
```bash
kubectl get pods -n healthcare-db
kubectl describe pod -n healthcare-db <pod-name>
kubectl logs -n healthcare-db <pod-name>
```

---

## 7) Common Issues and Fixes

**initdb fails with `lost+found`:** Ensure `PGDATA` points to `/var/lib/postgresql/data/pgdata` in the base StatefulSet.

**PVC stuck in Pending:** Confirm Longhorn pods are running and `storageClassName: longhorn` exists.

**Auth failure:** Check the service Secret exists and keys match `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`.
