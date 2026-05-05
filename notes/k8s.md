# 🌌 Kubernetes (k8s)

---

## 💠 Core Architecture: Nodes & Pods

### 🧪 Intuition (Why)

- Kubernetes abstracts infrastructure so apps run **reliably across machines** 🖥️
- Instead of managing containers manually, it groups them into **Pods** for orchestration ⚙️

---

### ⚡ Formal Logic (How)

| Component    | Role                                       |
| ------------ | ------------------------------------------ |
| 🖥️ Node      | A worker machine running workloads         |
| 📦 Pod       | Smallest deployable unit (wraps container) |
| 🐳 Container | Actual runtime (e.g., Docker)              |

- Each Node contains multiple Pods 📡
- Each Pod:
  - Has its own IP 🌐
  - Typically runs **1 application** 🎯
  - Gets a **new IP on recreation** 🔄

---

### 🛠️ Applied Example (Metal)

```bash
# Pod runs application container
kubectl run my-app --image=my-app-image

# Each pod gets its own IP internally
kubectl get pods -o wide
```

**System Impact:** Pods isolate workloads while enabling scalable deployment across nodes.

---

### 🏁 Recap (Takeaway)

- Pod = abstraction over container
- Node = machine running Pods
- Dynamic IPs require stable access layers (→ Services)

---

## 🌐 Service & Ingress Networking

### 🧪 Intuition (Why)

- Pods are **ephemeral** → IP changes frequently 🔄
- Services provide **stable access points** 🌉

---

### ⚡ Formal Logic (How)

| Component           | Purpose                    |
| ------------------- | -------------------------- |
| 🔗 Service          | Stable IP + load balancing |
| 🌍 External Service | Accessible from outside    |
| 🔒 Internal Service | Cluster-only communication |
| 🚪 Ingress          | HTTP/HTTPS routing layer   |

- Service = **permanent IP**
- Ingress sits **above services** and routes traffic 🌐

---

### 🛠️ Applied Example (Metal)

```yaml
# Service definition
apiVersion: v1
kind: Service
metadata:
  name: my-app-service
spec:
  type: ClusterIP # internal service
```

```yaml
# Ingress routing
host: my-app.com # external access
```

**System Impact:** Services stabilize communication; Ingress enables domain-based routing.

---

### 🏁 Recap (Takeaway)

- Service = stable networking
- Ingress = external entrypoint
- Enables scalable and user-friendly access

---

## 🔐 ConfigMap & Secret Management

### 🧪 Intuition (Why)

- Apps need **configuration + sensitive data** ⚙️
- Separation improves security & flexibility 🔒

---

### ⚡ Formal Logic (How)

| Resource     | Use Case                        |
| ------------ | ------------------------------- |
| 🗂️ ConfigMap | Non-sensitive config            |
| 🔑 Secret    | Sensitive data (Base64 encoded) |

---

### 🛠️ Applied Example (Metal)

```yaml
# ConfigMap
DB_URL=mongodb # non-sensitive config
```

```yaml
# Secret
DB_USER=mongo-user
DB_PWD=mongo-pwd # encoded in Base64
```

**System Impact:** Decouples config from code, enabling secure and dynamic deployments.

---

### 🏁 Recap (Takeaway)

- ConfigMap = public config
- Secret = sensitive credentials
- Both injected into Pods dynamically

---

## 💾 Volumes & Persistence

### 🧪 Intuition (Why)

- Pods are temporary → data can be lost ⚠️
- Need **persistent storage outside cluster lifecycle** 💾

---

### ⚡ Formal Logic (How)

- Storage can be:
  - Local disk 🖥️
  - Remote storage ☁️

- Kubernetes **does NOT manage persistence automatically**

---

### 🛠️ Applied Example (Metal)

```yaml
# Volume mount example
volumeMounts:
  - mountPath: /data
```

**System Impact:** Ensures data survives Pod restarts and failures.

---

### 🏁 Recap (Takeaway)

- Pods are stateless by default
- Volumes enable persistence
- Critical for databases

---

## ⚙️ Deployment vs StatefulSet

### 🧪 Intuition (Why)

- Different workloads need different guarantees 🎯

---

### ⚡ Formal Logic (How)

| Type           | Use Case                           |
| -------------- | ---------------------------------- |
| 🚀 Deployment  | Stateless apps (e.g., web servers) |
| 🧬 StatefulSet | Stateful apps (e.g., databases)    |

---

### 🛠️ Applied Example (Metal)

```bash
# Deploy stateless app
kubectl create deployment my-app

# Stateful DB requires StatefulSet
```

**System Impact:** Ensures correct handling of identity and storage for different workloads.

---

### 🏁 Recap (Takeaway)

- Deployment = scalable stateless apps
- StatefulSet = stable identity + storage

---

## 🧠 Kubernetes Architecture (Cluster Brain)

### 🧪 Intuition (Why)

- Need a **central control system** to manage cluster state 🧠

---

### ⚡ Formal Logic (How)

### Worker Node Processes

| Process              | Role               |
| -------------------- | ------------------ |
| 🤖 kubelet           | Manages Pods       |
| 🔀 kube-proxy        | Handles networking |
| 🐳 container runtime | Runs containers    |

---

### Master Node Processes

| Component             | Role                            |
| --------------------- | ------------------------------- |
| 🌐 API Server         | Entry point                     |
| 📅 Scheduler          | Assigns Pods to Nodes           |
| 🎛️ Controller Manager | Maintains desired state         |
| 🧠 etcd               | Key-value store (cluster state) |

---

### 🔄 Workflow

```text
Client → API Server → Scheduler → kubelet → Pod
```

**System Impact:** Centralized control ensures automated orchestration and self-healing.

---

### 🏁 Recap (Takeaway)

- API Server = gateway
- Scheduler = decision-maker
- etcd = cluster memory

---

## 📡 Scheduling & Self-Healing

### 🧪 Intuition (Why)

- System must **auto-recover from failures** ⚡

---

### ⚡ Formal Logic (How)

- Scheduler decides:
  - Where Pods run 📍

- Controller ensures:
  - Desired state is maintained 🔄

- kubelet:
  - Restarts failed Pods ♻️

---

### 🛠️ Applied Example (Metal)

```bash
# Node fails → Pod rescheduled automatically
kubectl get nodes
```

**System Impact:** Enables resilience and fault tolerance without manual intervention.

---

### 🏁 Recap (Takeaway)

- Self-healing = core strength
- Automatic scheduling = efficiency

---

## 🌍 Scalability & High Availability

### 🧪 Intuition (Why)

- Systems must handle **traffic spikes + failures** 🚀

---

### ⚡ Formal Logic (How)

- Multiple Nodes 🖥️
- Replicated components 🔁
- Load balancing ⚖️
- Ingress distributes traffic 🌐

---

### 🛠️ Applied Example (Metal)

```text
User → Ingress → Service → Multiple Pods
```

**System Impact:** Eliminates bottlenecks and ensures continuous availability.

---

### 🏁 Recap (Takeaway)

- Horizontal scaling
- No single point of failure
- Built-in load balancing

---

## 💥 Disaster Recovery

### 🧪 Intuition (Why)

- Failures happen → need fast recovery ⛑️

---

### ⚡ Formal Logic (How)

- Backup:
  - etcd snapshots 📸

- Restore:
  - Cluster state recovery 🔄

- External storage for app data ☁️

---

### 🛠️ Applied Example (Metal)

```bash
# Backup etcd
etcdctl snapshot save backup.db
```

**System Impact:** Enables rapid cluster restoration with minimal downtime.

---

### 🏁 Recap (Takeaway)

- etcd = critical backup target
- Combine with external storage
- Ensures business continuity

---

## ⚡ Advantages of Kubernetes

- 🔁 Easy replication
- ♻️ Self-healing systems
- 🧠 Smart scheduling
- ☁️ Cloud-native scalability (e.g., AWS)

---

# 🏁 Final Synthesis

Kubernetes is a **distributed orchestration engine** that transforms infrastructure into a **self-healing, scalable, and declarative system**.

> 💡 Think of it as:
> _"A brain (Master) controlling many hands (Nodes), executing perfectly synchronized actions."_
