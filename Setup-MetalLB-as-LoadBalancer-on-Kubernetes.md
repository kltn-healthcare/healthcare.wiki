This documentation outlines the process of implementing **MetalLB** in a bare-metal/on-premise Kubernetes cluster to provide `LoadBalancer` services, specifically for exposing **ArgoCD** through an **Nginx Reverse Proxy**.

Links to documents:
[MetalLB](https://metallb.io/concepts/)
## 1. MetalLB Installation & Configuration
* MetalLB is a network load-balancer for Kubernetes clusters that do not run on a public cloud provider.
* If you are using kube-proxy in IPVS mode, you must enable Strict ARP so that MetalLB can properly broadcast the LoadBalancer IPs.

### 1.1 Check and Update kube-proxy Config
Run the following command to edit the kube-proxy configuration:

Bash
kubectl edit configmap -n kube-system kube-proxy
Find the ipvs section and set strictARP to true:

YAML
apiVersion: kubeproxy.config.k8s.io/v1alpha1
kind: KubeProxyConfiguration
mode: "ipvs"
ipvs:
  strictARP: true # Change this from false to true
1.2 Apply Changes
After saving the ConfigMap, restart the kube-proxy pods to apply the new settings:

Bash
kubectl rollout restart daemonset -n kube-system kube-proxy
### 1.2 Installation
Deploy MetalLB using the official manifests:
```bash
helm install metallb metallb/metallb --namespace metallb-system --create-namespace
```

### 1.3 Layer 2 Configuration
Define the IP pool available for the cluster. In this environment, we use the range `.230` to `.250`.

**File:** `metallb-config.yaml`
```yaml
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: lab-pool
  namespace: metallb-system
spec:
  addresses:
  - 192.168.10.230-192.168.10.250 # Dải IP đã được nới rộng
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: lab-advertisement
  namespace: metallb-system
spec:
  ipAddressPools:
  - lab-pool
```

Apply the configuration:
```bash
kubectl apply -f metallb-config.yaml
```

---

## 2. ArgoCD Service Exposure
To integrate ArgoCD with MetalLB and the external Nginx proxy, follow these steps.

### 2.1 Assigning LoadBalancer IP
Assign the first available IP from the pool (`192.168.10.230`) to the `argocd-server`:
```bash
kubectl patch svc argocd-server -n argocd -p '{"spec": {"type": "LoadBalancer", "loadBalancerIP": "192.168.10.230"}}'
```

### 2.2 Enabling Insecure Mode
By default, ArgoCD enforces HTTPS. To allow the Nginx proxy to communicate with it via HTTP (SSL Termination), enable **Insecure Mode**.

1. **Edit ConfigMap:**
   ```bash
   kubectl edit cm argocd-cmd-params-cm -n argocd
   ```
2. **Update Data:**
   ```yaml
   data:
     server.insecure: "true"
   ```
3. **Restart Service:**
   ```bash
   kubectl rollout restart deployment argocd-server -n argocd
   ```

---

## 3. External Nginx Reverse Proxy
Nginx acts as the entry point (`argocd.lab.internal`) and forwards traffic to the MetalLB LoadBalancer IP.

**File:** `/etc/nginx/conf.d/argocd.conf`
```nginx
server {
    listen 80;
    server_name argocd.lab.internal;

    location / {
        # Forward traffic to MetalLB IP
        proxy_pass http://192.168.10.230:80;

        # Standard Headers
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Websocket Support (Required for ArgoCD UI)
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

        # Timeouts for sync operations
        proxy_read_timeout 90s;
        proxy_connect_timeout 90s;
    }
}
```

---

## 4. Verification and Maintenance

### Connectivity Check
Ensure the `argocd-server` has acquired the external IP:
```bash
kubectl get svc -n argocd argocd-server
```
*Expected Output:* `EXTERNAL-IP: 192.168.10.230`

### Troubleshooting: Login Loop / Unauthorized
If you cannot log in despite correct credentials:
* **Cookie Conflict:** The browser may still store a `Secure` cookie from a previous HTTPS session. **Clear site cookies** and try again in Incognito mode.
* **X-Forwarded-Proto:** Ensure Nginx is correctly passing the protocol to avoid redirect loops.

---

> **Note:** This setup is optimized for a lab environment. For production, consider using `Cert-Manager` for automated internal SSL management.