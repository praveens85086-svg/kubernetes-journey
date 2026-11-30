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
