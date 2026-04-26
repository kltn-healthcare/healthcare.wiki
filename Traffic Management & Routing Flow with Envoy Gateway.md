# 🚀 Envoy Gateway Routing & Traffic Flow

## 📖 Deployment Methodology
Our infrastructure is managed using a strict GitOps approach via **ArgoCD**. To deploy the Envoy Gateway controller, we utilize **Kustomize + Helm**. 

Instead of manually executing Helm commands, Kustomize acts as the orchestrator. It dynamically pulls the official Envoy Gateway Helm chart (OCI registry), applies our custom resource limits (CPU/Memory), and injects the `Gateway` resource simultaneously. This ensures that our entire ingress infrastructure is declarative, version-controlled, and self-healing.

---

## 🚦 End-to-End Traffic Flow

To understand how a user's request reaches the internal application, we map out the lifecycle of an HTTP request based on our current cluster state.

### **Current Cluster State:**
- **Service:** `envoy-default-eg-e41e7b31`
- **Type:** `LoadBalancer`
- **External IP:** `192.168.10.233` (Provided by MetalLB)

### **Step-by-Step Flow:**
1. **Client Request:** A user makes an HTTP `GET` request to `http://192.168.10.233/api`.
2. **L2 Routing (MetalLB):** MetalLB, operating in Layer 2 mode, announces the MAC address for `192.168.10.233` to the local network. The router forwards the physical packet to the Kubernetes Node hosting the Envoy Data Plane pod.
3. **The LoadBalancer Service:** The request hits the Envoy Proxy service (`envoy-default-eg-e41e7b31`). Kubernetes maps this external IP to the internal ClusterIP (`10.111.238.237`) and forwards the traffic to port `80` of the Envoy proxy container.
4. **Gateway API Inspection:** The Envoy proxy intercepts the request. It looks up its routing table (which was translated by the Envoy Controller from our `HTTPRoute` definitions).
5. **Target Resolution:** The proxy matches the `/api` path prefix and identifies the target internal Kubernetes Service (`backend-svc`).
6. **Final Hop:** Envoy forwards the request directly to the healthy Pods backing the `backend-svc`.

---

## 🧩 Core Components of Envoy Gateway

| Component | Type | Actual Name in Cluster | Role & Function |
| :--- | :--- | :--- | :--- |
| **Envoy Gateway Controller** | Control Plane | `envoy-gateway` <br>*(Namespace: `envoy-gateway-system`)* | **The Brain:** Reads YAML manifests (`Gateway`, `HTTPRoute`) and translates them into technical configurations to send to the proxy instances. |
| **Envoy Proxy** | Data Plane | `envoy-default-eg-...` <br>*(Namespace: `envoy-gateway-system`)* | **The Executor:** The actual Pods acting as the front door, receiving inbound internet traffic and forwarding it to the appropriate backend services. |
| **GatewayClass** | Template | `eg` | **The Blueprint:** Defines that any Gateway belonging to the `eg` class will be provisioned and managed by the Envoy Gateway controller. |
| **Gateway** | Entry Point | `eg` <br>*(Namespace: `default`)* | **The Front Door:** Requests an external IP from MetalLB and opens specific ports (e.g., Port 80) to accept incoming client requests. |
| **HTTPRoute** | Routing Rule | `kltn-backend-route` <br>*(Namespace: `default`)* | **The Signpost:** Dictates the routing logic, specifying which path (e.g., `/api`) is directed to which internal service (e.g., `backend-svc`). |

## 🛣️ Routing Logic: Understanding `HTTPRoute`

In the Gateway API standard, the infrastructure (the Gateway/IP) is completely decoupled from the routing logic. Developers control how traffic reaches their apps using the `HTTPRoute` resource.

### **Anatomy of Our Routing Configuration:**

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: kltn-backend-route
  namespace: default
spec:
  parentRefs:
    - name: eg 
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /api 
      backendRefs:
        - name: backend-svc 
          port: 80
```

### 🔍 **Configuration Breakdown:**

- **`parentRefs` (The Attachment Point):**
  This tells Kubernetes: *"Attach these routing rules to the Gateway named `eg`."* Because our `eg` Gateway holds the IP `192.168.10.233`, this route immediately becomes active on that public IP.

- **`matches` (The Filter):**
  Using `PathPrefix: /api`, this rule ensures that ONLY requests starting with `/api` (e.g., `/api/users`, `/api/login`) are captured. If a user visits `/frontend`, this route ignores it, allowing another `HTTPRoute` to handle it.

- **`backendRefs` (The Destination):**
  Once a request passes the match filter, it is handed over to the Kubernetes `Service` named `backend-svc` on port `80`. Envoy natively handles the load balancing between all Pods sitting behind this service.

---

## 💡 Why This Approach is Superior

If our team develops a new Microservice (e.g., `payment-svc`), we do not need to modify this existing file or touch the NGINX core configurations. We simply create a new `route-payment.yaml` with `value: /payment` and push it to Git. ArgoCD syncs it, and Envoy updates its routing table dynamically with **zero downtime**.
