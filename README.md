# kubernetes-notes
Great list 👍 — these are **core Kubernetes interview + real-world concepts**.
I’ll explain each in **simple + practical + with types wherever applicable**.

---

# 1️⃣ ReplicaSet

## ✅ What it is

A **ReplicaSet ensures a fixed number of identical Pods are always running**.

👉 If a pod dies → ReplicaSet creates a new one automatically.

---

## ✅ Why needed

* High availability
* Self-healing
* Scaling

---

## ✅ Example

If replicas = 3:

* If 1 pod crashes → new pod created automatically.

---

## ⚠️ Important

In real projects, you **don’t create ReplicaSets directly** → Deployment manages them.

---

# 2️⃣ Cluster, Node, Pod

## 🧠 Cluster

A **Kubernetes Cluster = entire system**.

Contains:

* Control Plane (Master)
* Worker Nodes

---

## 🧠 Node

A **Node = machine (VM or physical)** where pods run.

Types:

* Master node (control plane)
* Worker node

---

## 🧠 Pod (Smallest unit)

A Pod = one or more containers.

Think:
👉 Pod = wrapper around container.

Contains:

* Containers
* Storage
* Network IP

---

# 3️⃣ Service, Endpoints & kube-proxy

## ✅ Service

Provides a **stable IP + DNS** to access pods.

Because:
Pods are ephemeral → their IP changes.

---

## ✅ Endpoints

Stores **actual Pod IP addresses** behind a service.

Example:
Service → points to → Endpoint list → actual pods.

---

## ✅ kube-proxy

Runs on every node.

Role:

* Routes traffic to correct pods
* Maintains service networking rules

---

# 4️⃣ Types of Services

Very important interview question 🚨

## 🔹 ClusterIP (default)

* Internal access only
* Used for microservices communication

---

## 🔹 NodePort

* Exposes service via node IP + port

Access:

```
NodeIP:NodePort
```

---

## 🔹 LoadBalancer

* Creates cloud load balancer
* Used in AWS/EKS

---

## 🔹 ExternalName

Maps service to external DNS.

---

# 5️⃣ Deployment & Rolling Update

## ✅ Deployment

Manages:

* ReplicaSets
* Pod updates
* Scaling

---

## ✅ Rolling Update

Updates pods **without downtime**.

Process:

* Creates new pods gradually
* Deletes old pods gradually

---

## Types of update strategies

### 🔹 RollingUpdate (default)

Zero downtime deployment.

---

### 🔹 Recreate

Kills old pods → then creates new ones.

⚠️ Causes downtime.

---

# 6️⃣ ConfigMap & Secrets

## ✅ ConfigMap

Stores **non-sensitive config data**.

Example:

* DB URL
* App settings

---

## ✅ Secret

Stores **sensitive data**.

Examples:

* Passwords
* Tokens
* API keys

---

## Difference

| ConfigMap     | Secret         |
| ------------- | -------------- |
| Plain text    | Base64 encoded |
| Non-sensitive | Sensitive      |

---

# 7️⃣ DaemonSet

## ✅ What it is

Ensures **one pod runs on every node**.

---

## Use cases

* Logging agents
* Monitoring tools
* Node exporters

Example:

* Fluentd
* Prometheus node exporter

---

# 8️⃣ PV, PVC & StorageClass

## ✅ PV (Persistent Volume)

Actual storage in cluster.

Examples:

* EBS
* NFS
* Disk

---

## ✅ PVC (Persistent Volume Claim)

Request for storage by pod.

Think:
PVC = storage request.

---

## ✅ StorageClass

Defines:

* Storage type
* Provisioning rules

Used for:
👉 Dynamic volume creation.

---

# 9️⃣ StatefulSet vs Stateless

## ✅ Stateless App

No memory of previous state.

Examples:

* API servers
* Web apps

---

## ✅ StatefulSet

Used for apps needing:

* Stable hostname
* Persistent storage
* Ordered startup

Examples:

* Databases
* Kafka
* Redis cluster

---

# 10️⃣ Probes (Health Checks)

## 🔹 Liveness Probe

Checks:
👉 Is container alive?

If fails → pod restarted.

---

## 🔹 Readiness Probe

Checks:
👉 Is app ready to receive traffic?

If fails → removed from service.

---

## 🔹 Startup Probe

Used when:
App takes long time to start.

Prevents premature restarts.

---

# 11️⃣ Three-Tier Architecture in Kubernetes

Classic architecture:

## 🔹 Presentation Layer

Frontend pods.

---

## 🔹 Application Layer

Backend services.

---

## 🔹 Data Layer

Database StatefulSets + PVs.

---

# 12️⃣ Ingress & Ingress Controller

## ✅ Ingress

Manages:

* HTTP routing
* Path based routing
* Host based routing

---

## ✅ Ingress Controller

Actual component that implements ingress.

Examples:

* NGINX Ingress
* AWS ALB controller

---

# 13️⃣ RBAC (Security)

## 🔹 Role

Defines permissions inside namespace.

---

## 🔹 RoleBinding

Assigns role to user/service account.

---

## 🔹 ServiceAccount

Identity for pods.

Used for:

* API access
* Permissions

---

# 14️⃣ Taints & Tolerations

Used to control **which pods run on which nodes**.

---

## 🔹 Taint

Applied on node.

Meaning:
👉 "Don’t schedule pods here"

---

## 🔹 Toleration

Applied on pod.

Meaning:
👉 "I can run on tainted node"

---

# 15️⃣ Pod Affinity & Anti-Affinity

Controls pod placement.

---

## 🔹 Pod Affinity

Pods should be scheduled **together**.

Example:
Frontend near backend.

---

## 🔹 Pod Anti-Affinity

Pods should be scheduled **apart**.

Example:
Avoid single node failure.

---

# 16️⃣ Resource Requests & Limits

## 🔹 Request

Minimum resources guaranteed.

---

## 🔹 Limit

Maximum allowed usage.

---

## Example

```
request: 500m CPU
limit: 1 CPU
```

---

# ⭐ Quick Interview Memory Trick

Think Kubernetes in layers:

```
Pods → ReplicaSet → Deployment
Storage → PV/PVC
Networking → Service/Ingress
Security → RBAC
Scheduling → Taints/Affinity
Health → Probes
```

---

✅ If you want, I can also give:

• Real EKS production examples
• YAML samples for each concept
• Interview questions on these topics
• A visual diagram cheat sheet

Just tell me 👍
