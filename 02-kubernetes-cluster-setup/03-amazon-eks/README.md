
# Lab 3: Amazon Elastic Kubernetes Service (EKS)

## Overview

This lab demonstrates how to provision and operate a Kubernetes cluster using Amazon Elastic Kubernetes Service (Amazon EKS).

Unlike a self-managed Kubernetes cluster, Amazon EKS manages the Kubernetes control plane, while the worker compute is provisioned through an EKS Managed Node Group backed by Amazon EC2.

The objective was to understand how AWS infrastructure integrates with Kubernetes and how to deploy, expose, scale, and maintain an application running on EKS.

## Learning objectives

- Understand the architecture of Amazon EKS.
- Create an EKS cluster using the AWS Management Console.
- Understand the purpose of the EKS cluster IAM role.
- Configure a Managed Node Group.
- Understand the worker node IAM role.
- Provision EC2 worker nodes.
- Connect to the cluster using AWS CloudShell and kubectl.
- Deploy an NGINX application.
- Expose the application using a Kubernetes ClusterIP Service.
- Scale application replicas.
- Demonstrate Kubernetes self-healing.
- Understand AWS resource cleanup and cost management.

## Lab environment

| Component | Configuration |
|---|---|
| Cloud provider | Amazon Web Services |
| Region | ap-southeast-2 (Sydney) |
| Kubernetes service | Amazon EKS |
| Cluster name | eks-kubernetes-lab |
| Kubernetes version | 1.37 |
| Cluster management | AWS-managed control plane |
| EKS Auto Mode | Disabled |
| Authentication mode | EKS API |
| Networking | IPv4 |
| VPC | Existing VPC |
| Availability Zones | ap-southeast-2a, ap-southeast-2b, ap-southeast-2c |
| Worker management | EKS Managed Node Group |
| Node group | eks-worker-group |
| Worker instance type | t3.medium |
| Desired worker capacity | 2 |
| Operating system image | Amazon Linux 2023 |
| Root volume | 20 GiB |
| Application | NGINX |
| Application replicas | 3 |
| Kubernetes Service | ClusterIP |

## Architecture

The lab uses the following architecture:

1. Amazon EKS provides the managed Kubernetes control plane.
2. An EKS Managed Node Group provisions and manages EC2 worker instances.
3. The worker nodes register with the Kubernetes control plane.
4. AWS CloudShell provides the administration environment.
5. kubectl communicates with the EKS API server.
6. Kubernetes schedules NGINX Pods onto the available worker nodes.
7. A ClusterIP Service provides internal access to the NGINX application.

See [Architecture](architecture.md) for details.

## Implementation

| Stage | Description | Documentation |
|---|---|---|
| 1 | EKS cluster creation | [Cluster Creation](cluster-creation.md) |
| 2 | IAM roles and worker configuration | [Node Groups](node-groups.md) |
| 3 | Application deployment and operations | [Workloads](workloads.md) |
| 4 | Troubleshooting and cleanup | [Troubleshooting](troubleshooting.md) |

## Kubernetes operations performed

The following operations were completed during the lab:

- Connected to the EKS cluster using CloudShell.
- Verified Kubernetes worker nodes.
- Inspected cluster system Pods.
- Created an NGINX Deployment with three replicas.
- Exposed the Deployment through a ClusterIP Service.
- Tested internal HTTP connectivity.
- Scaled the Deployment from three to five replicas.
- Scaled it back to three replicas.
- Deleted an application Pod and observed Kubernetes recreate it.

## Key concepts learned

### Managed control plane

AWS manages the Kubernetes control plane, including the underlying control-plane infrastructure and its availability.

### Managed Node Group

An EKS Managed Node Group provisions EC2 instances and integrates them with the EKS cluster.

### Kubernetes Deployment

A Deployment maintains the desired number of application replicas through its ReplicaSet.

### Kubernetes Service

A Service provides a stable network endpoint for accessing a group of Pods.

### Scaling

Changing the desired replica count causes Kubernetes to create or remove Pods to match the requested state.

### Self-healing

When a Pod managed by a Deployment is deleted, Kubernetes creates a replacement to maintain the desired replica count.

## Labs completed

| Lab | Platform | Status |
|---|---|---|
| Lab 1 | Minikube | Completed |
| Lab 2 | Self-managed Kubernetes using kubeadm | Completed |
| Lab 3 | Amazon EKS | Completed |

## Important notes

- This is a learning lab, not a production-ready architecture.
- The EKS control plane and EC2 worker instances incur AWS charges while running.
- The API server public access allowlist should be restricted to trusted IP addresses.
- IAM permissions should follow least-privilege principles in production.
- AWS resources should be deleted after the lab to avoid unnecessary charges.
- Do not commit credentials, access keys, kubeconfig files, private keys, or Kubernetes tokens to GitHub.

## Conclusion

This lab provided hands-on experience with Amazon EKS, AWS IAM, EC2 worker infrastructure, Kubernetes Deployments, Services, scaling, and self-healing.

It demonstrated the difference between operating a self-managed Kubernetes control plane and using an AWS-managed Kubernetes service.

