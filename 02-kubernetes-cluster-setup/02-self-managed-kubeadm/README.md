# Lab 2: Self-Managed Kubernetes Cluster using kubeadm

## 1. Objective

Build a self-managed Kubernetes cluster on AWS EC2 using kubeadm.

The cluster consists of:
- 1 Control Plane
- 2 Worker Nodes
- containerd as the container runtime
- Calico as the Container Network Interface (CNI)

## 2. Infrastructure Architecture

| Component | Private IP | Role |
|---|---|---|
| k8s-master | 172.31.43.56 | Control Plane |
| k8s-worker1 | 172.31.1.137 | Worker |
| k8s-worker2 | 172.31.6.7 | Worker |

Infrastructure:
- Cloud provider: AWS
- Operating System: Ubuntu 24.04.5 LTS
- Instance type: c7i-flex.large
- Kubernetes version: v1.37.3
- Container runtime: containerd v2.4.2
- CNI: Calico v3.33.1

## 3. Prepare the Operating System

On all three nodes:
- Disabled swap.
- Loaded overlay and br_netfilter kernel modules.
- Enabled IPv4 forwarding.
- Enabled bridge netfilter.

## 4. Container Runtime

Installed containerd on all nodes.

Configured:
- CRI enabled.
- SystemdCgroup = true.
- Containerd service enabled and running.

Verified using:

```bash
sudo ctr plugins ls | grep cri
sudo systemctl is-active containerd
```

## 5. Install Kubernetes Components

Installed on all three nodes:
- kubeadm
- kubelet
- kubectl

Version: v1.37.3

Held package versions to prevent unintended upgrades:

```bash
sudo apt-mark hold kubelet kubeadm kubectl
```

## 6. Initialize the Control Plane

Executed on k8s-master:

```bash
sudo kubeadm init \
  --apiserver-advertise-address=172.31.43.56 \
  --pod-network-cidr=10.244.0.0/16 \
  --cri-socket=unix:///run/containerd/containerd.sock
```

Configured kubectl using the kubeadm admin configuration:

```bash
mkdir -p $HOME/.kube
sudo cp /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown ubuntu:ubuntu $HOME/.kube/config
```

## 7. Install Calico Networking

Installed the Tigera Operator and Calico custom resource definitions.

Configured Pod CIDR:

```text
10.244.0.0/16
```

Calico uses this same CIDR to allocate Pod IP addresses.

Verified node readiness:

```bash
kubectl get nodes
```

## 8. Join Worker Nodes

Generated the join command on the control plane:

```bash
sudo kubeadm token create --print-join-command
```

Executed the generated command on both worker nodes, using the control plane's private IP.

## 9. Deploy NGINX

Created a Deployment with three replicas:

```bash
kubectl create deployment nginx --image=nginx:latest --replicas=3
```

Verified:

```bash
kubectl get deployments
kubectl get pods -o wide
```

Observed all three Pods in Running state, distributed across the two worker nodes.

## 10. Troubleshooting Lessons

### Containerd configuration
- Enabled CRI.
- Set SystemdCgroup to true.
- Restarted containerd after configuration changes.

### Pod network CIDR
- kubeadm and Calico must use matching Pod CIDRs.
- Selected 10.244.0.0/16 to avoid the existing Minikube bridge network.

### kubectl context
- The EC2 instance initially retained its Minikube context.
- Switched to the kubeadm cluster using `/etc/kubernetes/admin.conf`.
- Backed up the previous kubeconfig.

### Worker joining
- Worker nodes must join using the control plane IP, not their own IP.
- Bootstrap tokens should be kept private.

## 11. Final Outcome

Successfully created a three-node self-managed Kubernetes cluster on AWS EC2.

- 1 Control Plane
- 2 Worker Nodes
- Containerd runtime
- Calico networking
- NGINX Deployment with 3 running replicas

**Lab 2 completed successfully.**
