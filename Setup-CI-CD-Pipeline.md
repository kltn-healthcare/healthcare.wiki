# ⚙️ Healthcare Frontend CI/CD Pipeline Documentation

## 📖 Overview
This repository contains the declarative Jenkins pipeline for the `healthcare-frontend` service. The pipeline is designed with a **Dual-Flow Architecture**, handling both Continuous Delivery to the **Staging** environment and Gated GitOps deployments to the **Production** environment.

It integrates seamlessly with a self-hosted Gitea instance for source code management, Docker registry, and API-driven Pull Request automation.

---

## 🛡️ Security & Quality Gates
Before any artifact is built or deployed, the pipeline enforces a strict DevSecOps standard through parallel execution stages:

1. **SonarQube (SAST):** Scans source code for bugs, vulnerabilities, and code smells. Validated against a predefined Quality Gate.
2. **Hadolint:** Lints the `Dockerfile` to ensure it adheres to best practices and security standards.
3. **Trivy:** Scans the local filesystem and dependencies for `HIGH` and `CRITICAL` CVEs (Common Vulnerabilities and Exposures) and leaked secrets.

*(Note: Currently, linting and vulnerability scans are configured with soft-fails (`|| true`, `--exit-code 0`) to prevent pipeline blocking during initial integration. These must be hardened in the future).*

---

## 🔄 Dual-Flow Execution Guide

The pipeline execution path is determined entirely by the `RELEASE_TAG` parameter provided at runtime.

### Flow 1: Staging Deployment (Continuous Delivery)
**Trigger Condition:** The pipeline is run on the `main` branch **AND** the `RELEASE_TAG` parameter is left **EMPTY**.

**Workflow:**
1. **Build & Push:** Compiles the Docker image tagged with the Jenkins `${BUILD_NUMBER}` (e.g., `healthcare-frontend:42`) and pushes it to the Gitea Registry.
2. **Manifest Update:** Clones the `healthcare-manifests` repository.
3. **Direct Commit:** Modifies the Kustomize configuration (`apps/overlays/staging/frontend/kustomization.yaml`) with the new image tag.
4. **Auto-Deploy:** Commits and pushes directly to the `main` branch. ArgoCD will instantly detect this and sync the Staging environment.

### Flow 2: Production Release (Gated GitOps)
**Trigger Condition:** The `RELEASE_TAG` parameter is entered manually in the Jenkins UI (e.g., `v1.2.0`).

**Workflow:**
1. **Source Tagging:** Creates a Git tag (`v1.2.0`) on the application source code and pushes it to Gitea.
2. **Immutable Build:** Builds the Docker image tagged explicitly with the release version (`healthcare-frontend:v1.2.0`) and pushes it to the registry.
3. **Gitea Release API:** Calls the Gitea API to generate an official Release Note tied to the source tag.
4. **Manifest Branching:** Clones the `healthcare-manifests` repository and creates a temporary branch (`release-prod-v1.2.0`).
5. **Kustomize Update:** Modifies `apps/overlays/production/frontend/kustomization.yaml` with the release tag.
6. **Pull Request Automation:** Pushes the temporary branch and calls the Gitea API to open a **Pull Request** against the `main` branch.
7. **Manual Gate:** Deployment halts. A Tech Lead must review the PR in Gitea, merge it, and subsequently trigger a manual sync in ArgoCD.

---

## 🗺️ Architecture Flow Diagrams

### Staging Flow (Direct Commit)
```text
[ Developer ] -> Merges to 'main'
       |
[ Jenkins ] -> Run without parameters
       |-- 1. SAST & Security Scans
       |-- 2. Build Image: ${BUILD_NUMBER}
       |-- 3. Push to Gitea Registry
       |-- 4. git push origin main (Updates Staging Manifests)
       v
[ ArgoCD ]  -> Auto-Sync -> [ K8s Staging Cluster ]
```

### Production Flow (PR-Based)
```text
[ Release Manager ] -> "Build with Parameters" (RELEASE_TAG: v1.0.0)
       |
[ Jenkins ] 
       |-- 1. SAST & Security Scans
       |-- 2. git tag v1.0.0 & API: Create Gitea Release
       |-- 3. Build Image: v1.0.0
       |-- 4. Push to Gitea Registry
       |-- 5. Create branch 'release-prod-v1.0.0' in Manifest Repo
       |-- 6. Update Prod Kustomize configs
       |-- 7. API: Open Pull Request to 'main'
       v
[ Tech Lead ] -> Reviews PR in Gitea -> Merges PR
       v
[ ArgoCD ] -> Manual Sync -> [ K8s Production Cluster ]
```

---

## ⚙️ Jenkins Configuration Requirements

To run this `Jenkinsfile` successfully, the Jenkins controller must have the following configured:

### 1. Global Tools
* **SonarQube Scanner:** Configured under Global Tool Configuration with the exact name `sonar-scanner`.
* **SonarQube Server:** Configured under System Configuration with the exact name `sonar-server`.

### 2. Credentials Binding
* `gitea-token-admin` (Secret Text): A Gitea Personal Access Token (PAT) belonging to an admin or a bot account with `write` access to both the application and manifest repositories, as well as API access to create Releases and Pull Requests.

### 3. Node Dependencies
The Jenkins agent executing this pipeline must have the following binaries installed and accessible in the system `$PATH`:
* `docker` (with permissions to access `/var/run/docker.sock`)
* `git`
* `curl`
* `lscpu`, `free`, `df` (for system information logging)