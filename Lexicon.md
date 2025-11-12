

# Common Components of Kubernetes

Kubernetes (often abbreviated as *K8s*) is an open-source platform that automates deploying, scaling, and managing containerized applications. It’s made up of several core components that work together to provide a stable, self-healing system for running workloads.

---
## Node

A Node is a worker machine in Kubernetes (either a VM or physical host).
Each node runs containers through the kubelet and reports to the control plane.

⸻

## Control Plane

The control plane manages the overall state of the cluster:
	•	kube-apiserver – the main API entry point
	•	etcd – the cluster’s key-value store (the “brain” of Kubernetes)
	•	controller-manager – maintains the desired state
	•	scheduler – decides which node runs each pod
  
## Worker
The worker can be on a controll plane but if there are more than a few apps it is better to have one or more dedicated worker nodes who host the pods and services. 

⸻

## Storage in Kubernetes

Storage is an essential part of Kubernetes, as containers are ephemeral by nature.
Kubernetes uses a Persistent Volume (PV) and Persistent Volume Claim (PVC) system to manage data storage.

#### Persistent Volume (PV)

A PersistentVolume is a piece of storage in the cluster that has been provisioned by an administrator or dynamically by a storage class.

#### Persistent Volume Claim (PVC)

A PersistentVolumeClaim is a request for storage by a user or pod.
When a pod needs storage, it references a PVC, which automatically binds to a PV that matches its requirements (size, access mode, storage class, etc.).

#### Storage Classes

A StorageClass defines how dynamic provisioning of storage should happen — which backend to use, and what parameters to pass to it.

⸻

### Common Kubernetes Storage Types


- Local Storage	Uses a local disk or directory on a specific node. Fast but not portable — data stays tied to the node.	Temporary workloads, cache, testing.
- NFS (Network File System)	Shared network storage accessible by multiple pods and nodes. Simple and widely supported.	Shared media storage, file hosting, persistent app data.
- Longhorn	Lightweight, distributed block storage system built for Kubernetes. Provides replication, snapshots, and backups.	Home labs or clusters without a cloud storage backend.
- Rook + Ceph / MicroCeph	Provides fully distributed, replicated, and fault-tolerant storage. MicroCeph is an easy-to-deploy version for small clusters.	Enterprise-grade or HA storage for production clusters.
- CSI Drivers (Cloud Storage)	Cloud-native integrations like EBS (AWS), Persistent Disks (GCP), or Azure Disks.	Cloud-based clusters with managed storage.


⸻

#### How Storage Fits Into Kubernetes
	1.	A StorageClass defines a storage backend (e.g., NFS, Longhorn, Ceph).
	2.	A user or deployment creates a PersistentVolumeClaim (PVC) that requests a certain size and class.
	3.	Kubernetes automatically provisions or binds a PersistentVolume (PV).
	4.	The Pod mounts the PVC to access the data.

Example Flow:

Pod → PVC → PV → Storage Backend (NFS / Longhorn / Ceph)

⸻

## Namespace
A **namespace** is like a virtual folder inside your cluster.  
It groups resources (pods, services, secrets, etc.) so multiple environments — like *dev*, *test*, and *prod* — can exist side by side without interfering with each other.

**Example:**
```bash
kubectl create namespace dev
```

This keeps your development workloads separate from production or applications seporate from tools. 

⸻
## Load Balancer

A load balancer spreads network traffic across multiple backend pods or nodes.
In cloud environments, Kubernetes automatically provisions one (via your cloud provider).
On bare metal, tools like MetalLB provide the same behavior.

⸻

## Reverse Proxy

A reverse proxy (like NGINX or Traefik) sits in front of your services and routes incoming requests to the right pod or service.
In Kubernetes, reverse proxies are usually implemented through the Ingress Controller.

⸻

## ReplicaSet

A ReplicaSet ensures a specific number of pod replicas are running at all times.
Deployments use ReplicaSets under the hood to manage scaling.

⸻



## Pod

A pod is the smallest deployable unit in Kubernetes.
It usually contains one container (sometimes more if they need to work closely together, such as a web app and a log collector).
Pods are ephemeral — if one crashes, Kubernetes recreates it automatically.

Think of a pod as a wrapper around your container that Kubernetes knows how to manage.

⸻

## Deployment

A deployment defines how many replicas (copies) of a pod you want and manages updates.
It ensures that the desired number of pods are running and automatically rolls out changes.

Example:
If one pod crashes, the deployment controller creates a new one to replace it.

⸻

## ConfigMap

A ConfigMap stores configuration data — like environment variables, URLs, or app settings — separate from your container image.
This allows you to reuse the same image in multiple environments with different configs.

How it ties in:
Pods can mount ConfigMaps as environment variables or files.

⸻

## Secret

A Secret is like a ConfigMap, but for sensitive data — passwords, API tokens, SSH keys, etc.
Secrets are base64-encoded by default (not fully encrypted unless encryption is enabled).

How it ties in:
Secrets can be mounted into pods or used as environment variables securely.

⸻

## Service

A Service exposes your pods to the network (internal or external) and keeps traffic balanced across healthy pods.
Because pods can come and go, the service gives them a stable DNS name or IP.

Types of services:
	•	ClusterIP – internal only (default)
	•	NodePort – exposes on each node’s IP
	•	LoadBalancer – connects to an external load balancer (cloud provider or MetalLB)

⸻

## Ingress

An Ingress defines rules for routing external HTTP/HTTPS traffic to your services.
It acts like a “router” for your cluster — deciding which service handles which domain or path.

Example:
	•	myapp.example.com → web service
	•	api.example.com → API service

Ingress relies on an Ingress Controller, such as NGINX, Traefik, or HAProxy.

⸻

## IngressRoute (Traefik-specific)

An IngressRoute is Traefik’s custom resource that replaces the standard Ingress object.
It provides more advanced routing rules — like path rewrites, middleware, headers, and authentication.

⸻



⸻

## How It All Fits Together

Here’s a simplified view of how traffic and resources flow in a Kubernetes cluster:

User
 │
 ▼
Ingress (reverse proxy / load balancer)
 │
 ▼
Service (ClusterIP / NodePort)
 │
 ▼
Pod (container)
 │
 ▼
PVC → PV → Storage Backend

And configuration management flows like this:

ConfigMap + Secret → Pod environment
Namespace → isolates workloads
Deployment → manages Pods and ReplicaSets
Control Plane → maintains desired state


⸻

## In Short

Kubernetes is a layered system:
	•	Pods run containers.
	•	Services & Ingress expose them.
	•	ConfigMaps & Secrets configure them.
	•	Deployments manage their lifecycle.
	•	Namespaces organize everything.
	•	PVs & PVCs handle persistent data.
Storage backends (NFS, Longhorn, Ceph) provide the actual data layer.

⸻

Kubernetes turns containers into reliable, scalable, and self-healing applications — no matter where they run.
