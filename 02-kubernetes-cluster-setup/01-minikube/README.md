# Minikube Lab

## Objective
Build and operate a single-node Kubernetes cluster using Minikube on AWS Ubuntu EC2.

## Environment
- OS: Ubuntu 24.04 LTS
- CPU: 2 vCPUs
- Memory: 4 GiB
- Storage: 29 GB
- Platform: AWS EC2

## Learning objectives
1. Understand Minikube architecture.
2. Install Docker and Minikube.
3. Start a Kubernetes cluster.
4. Explore Kubernetes components.
5. Deploy an Nginx application.
6. Practice Pods, Deployments and Services.
7. Troubleshoot cluster issues.

## Installation and Cluster Creation

### Installed tools

- Docker Engine: 29.10.1
- Minikube: v1.39.0
- Kubernetes: v1.37.0
- kubectl: Installed
- Minikube driver: Docker

### Start the cluster


minikube start --driver=docker --cpus=2 --memory=2200mb


### Initial cluster observations

- Minikube control-plane node created successfully.
- API server, etcd, scheduler and controller manager started.
- Initial node status was `NotReady`.
- CoreDNS and storage provisioner were initially `Pending`.

### Learning

A successfully started Minikube cluster is not necessarily immediately Ready. Kubernetes needs time to initialize node conditions and system workloads.

## Cluster Health Verification

After allowing Kubernetes time to initialize, the cluster reached a healthy state.

### Node verification

Command:

kubectl get nodes

Result:
- Node: minikube
- Status: Ready
- Role: control-plane
- Kubernetes version: v1.37.0

### System Pods verification

Command:

kubectl get pods -A

All system Pods reached Running status:

- CoreDNS
- etcd
- kindnet
- kube-apiserver
- kube-controller-manager
- kube-proxy
- kube-scheduler
- storage-provisioner

### Key takeaway

A cluster may initially show NotReady while system components initialize.
Wait and verify node conditions and system Pod health before deploying applications.

## Deploying Nginx

Created an Nginx Deployment with three replicas.

### Command

kubectl create deployment nginx --image=nginx:latest --replicas=3

### Kubernetes resources created

- Deployment: nginx
- ReplicaSet: nginx-598cc96cd9
- Pods: 3 Nginx Pods

### Verification

kubectl get deployments
kubectl get replicasets
kubectl get pods -o wide

### Observations

- All three Nginx Pods reached Running status.
- Each Pod runs one Nginx container.
- All Pods were scheduled on the Minikube node.
- Each Pod received its own internal IP address.

### Key learning

A Deployment manages a ReplicaSet, and the ReplicaSet maintains the desired number of Pods.

If a Pod fails or disappears, Kubernetes attempts to create a replacement.
