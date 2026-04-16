Markdown

**Date:** April 16, 2026  
**Project:** Healthcare KLTN - Staging Environment Deployment

## 1. Executive Summary
This report documents the technical solutions implemented to stabilize the Kubernetes cluster, optimize the Next.js application containerization, and establish a fully automated GitOps pipeline. All major blockers, including image pull failures and application runtime crashes, have been successfully resolved.

---

## 2. Infrastructure & Registry Configuration

### A. Insecure Registry Setup (Containerd)

> [!IMPORTANT]  
> **Note:** These configurations were applied **exclusively to the Worker Nodes** (`k8s-worker-1`, `k8s-worker-2`). The Master Node remains on a standard configuration to maintain control-plane integrity.

* **Problem:** The Kubelet failed to pull images from the local Gitea Registry because it defaulted to HTTPS, while the registry was hosted on HTTP (Port 80). 
* **Error:** `http: server gave HTTP response to HTTPS client`.
* **Solution:** Migrated `containerd` to use the `certs.d` directory for modular registry management and forced the use of the HTTP protocol for the local domain.
* **Implementation Commands:**

```bash
# 1. Reset containerd to default configuration
containerd config default | sudo tee /etc/containerd/config.toml > /dev/null

# 2. Enable SystemdCgroup (Required for K8s stability)
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/g' /etc/containerd/config.toml

# 3. Enable certs.d config path
sudo sed -i 's|config_path = ""|config_path = "/etc/containerd/certs.d"|g' /etc/containerd/config.toml

# 4. Create registry-specific configuration directory
sudo mkdir -p /etc/containerd/certs.d/gitea.kltn.internal:80

# 5. Define host-specific rules for the Insecure Registry
sudo tee /etc/containerd/certs.d/gitea.kltn.internal:80/hosts.toml <<EOF
server = "[http://gitea.kltn.internal:80](http://gitea.kltn.internal:80)"

[host."[http://gitea.kltn.internal:80](http://gitea.kltn.internal:80)"]
  capabilities = ["pull", "resolve"]
  skip_verify = true
EOF

# 6. Restart Containerd to apply changes
sudo systemctl restart containerd
```
### B. Internal DNS Resolution (CoreDNS)
Action: Modified the CoreDNS ConfigMap to include a static host mapping for gitea.kltn.internal pointing to the Gitea server IP (192.168.120.131).

Impact: Ensures all pods within the cluster can resolve the internal Git repository domain without an external DNS provider.

## 3. Application Optimization
Next.js Multi-stage Dockerfile (Node 20+)
Optimization: Implemented a Multi-stage build strategy to minimize image size and ensure compatibility with Alpine Linux.

Standalone Mode: Enabled output: 'standalone' in next.config.mjs to reduce the runtime footprint.

Dockerfile
```bash
# Stage 1: Install dependencies
FROM node:20-alpine AS deps
WORKDIR /app
RUN corepack enable
COPY package.json pnpm-lock.yaml ./
RUN pnpm install --frozen-lockfile

# Stage 2: Build app
FROM node:20-alpine AS builder
WORKDIR /app
RUN corepack enable
COPY --from=deps /app/node_modules ./node_modules
COPY . .
ENV NEXT_TELEMETRY_DISABLED=1
RUN pnpm build

# Stage 3: Run app
FROM node:20-alpine AS runner
WORKDIR /app
RUN corepack enable

ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1
ENV PORT=3000

COPY package.json pnpm-lock.yaml ./
RUN pnpm install --prod --frozen-lockfile --ignore-scripts

COPY --from=builder /app/.next ./.next
COPY --from=builder /app/public ./public
COPY --from=builder /app/next.config.mjs ./next.config.mjs

EXPOSE 3000
CMD ["pnpm", "start"]
```
## 4. GitOps & CI/CD Pipeline Setup
### A. Jenkins Pipeline Features
Isolated Tooling: Used Python Virtual Environments (venv) within the Jenkins agent to install yamllint and kube-linter, bypassing PEP 668 restrictions on modern Linux distros.

Validation Stages: * kubectl diff: Visualizes exactly what lines will change in the cluster.

dry-run=server: Validates manifests against the K8s API schema before committing.

When creating a commit on the healthcare repo triggered a healthcare pipeline, after built images will update the build number tag on a temp branch and create a pull-request to main of the manifest repo.   

### B. ArgoCD Deployment & MetalLB
GitOps Workflow: ArgoCD monitors the manifest repository and automatically synchronizes the state to the cluster.

External Access: Integrated with MetalLB by configuring the Service as type: LoadBalancer. This assigns a dedicated local IP to the frontend, making it accessible via standard web browsers.