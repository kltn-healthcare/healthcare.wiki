```markdown
# External Secrets Integration: Developer Guide

This guide explains how we manage application environment variables using the External Secrets Operator (ESO) and AWS Secrets Manager.

Key rule: never commit plain-text secrets to Git. Secrets are pulled from AWS and injected into pods at runtime.

---

## 1. How Secrets Flow

The data synchronization flows securely from the AWS Cloud straight into your application containers:

```text
[ AWS Secrets Manager ] (AWS Vault: secrets-dev / secrets-prod)
          │
          ▼
[ ClusterSecretStore ]  (Global cluster pipe using aws-academy-creds token)
          │
          ▼
 [ ExternalSecret ]     (Namespaced resource monitoring AWS keys)
          │
          ▼
  [ K8s Secret ]        (Native Kubernetes Secret: healthcare-global-secret-dev/prod)
          │
          ▼
 [ Application Pod ]    (Injected automatically via envFrom)

```

---

## 2. Manifests Directory Structure

The configuration files are organized neatly inside the `healthcare-manifests` repository:

```text
healthcare-manifests/
│
├── infrastructure/
│   └── external-secrets/
│       └── secretstore.yaml          # Defines the global ClusterSecretStore pointing to AWS region
│
└── apps/
    └── overlays/
        ├── staging/
        │   └── global-externalsecret.yaml  # Fetches 'secrets-dev' from AWS into 'staging' namespace
        │
        └── production/
            └── global-externalsecret.yaml  # Fetches 'secrets-prod' from AWS into 'production' namespace

```

---

## 3. Using Secrets in a Service

When the synchronization is successful, a native Kubernetes Secret is automatically generated in your application's namespace.

* **Staging Secret Name:** `healthcare-global-secret-dev`
* **Production Secret Name:** `healthcare-global-secret-prod`

To expose all variables from this secret into your microservice container, simply map it using `envFrom` inside your service's `deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend-service
  namespace: staging # or production
spec:
  template:
    spec:
      containers:
      - name: server
        image: gitea.kltn.internal/kltn/backend-service:latest
        # Inject all environment variables from the secret
        envFrom:
        - secretRef:
            name: healthcare-global-secret-dev # Use matching name per environment

```

After deploy, each key in AWS Secrets Manager becomes a standard env var (for example `process.env.DB_PASSWORD` or `os.getenv("DB_PASSWORD")`).

---

## 4. Daily Developer Workflows (Crucial Commands)

Because we utilize **AWS Academy Learner Labs**, the AWS security credentials expire every few hours. Follow these simple workflows to keep your local cluster synchronized.

### A. Refresh Expired AWS Tokens

When your secret synchronization breaks due to an `UnrecognizedClientException` (expired token), run our automated helper script located at the repository root:

```bash
./infrastructure/update-keys.sh

```

**Steps:**

1. Open AWS Academy, click **AWS Details**, and **copy the entire text block** inside the box.
2. Run the script above.
3. **Right-click to Paste** the text block directly into your terminal.
4. Press `ENTER` followed by `CTRL + D` to finalize.

The script will automatically parse the token, safely overwrite the K8s core credentials, and safely reload the operator.

### B. Forcing an Instant Sync (Bypass 1-Hour Wait Limit)

By default, the External Secrets Operator checks AWS for changes every **1 hour** (`refreshInterval: 1h`) to avoid exceeding AWS API rate limits.

If you just added or changed a database password or API key in the AWS Secrets Manager web console and need it under Kubernetes **immediately**, execute this trigger command on the master node:

* **For Staging:**
```bash
kubectl annotate externalsecret healthcare-global-secret-dev -n staging secret.reconcile=$(date +%s) --overwrite

```


* **For Production:**
```bash
kubectl annotate externalsecret healthcare-global-secret-prod -n production secret.reconcile=$(date +%s) --overwrite

```



This injects a fresh timestamp annotation, forcing the sync engine to fetch the updated keys from AWS in exactly **1 second**.

### C. Checking Secret Sync Status

To verify if your variables are safely downloaded and synced:

```bash
kubectl get externalsecrets -A

```

Look for **`STATUS: SecretSynced`** and **`READY: True`**. If it displays `True`, your application pods are fully armed with the latest secrets!
