# What Does Kubernetes Actually Orchestrate?

## Introduction

Kubernetes is a container orchestration platform that manages containerized workloads across a cluster of machines.

It coordinates how applications run, recover, scale and communicate.

## 1. Placement (Scheduling)

Kubernetes decides which worker node should run a workload based on available resources and scheduling rules.

We don't manually assign every application instance to a machine.

## 2. Health (Self-healing)

Kubernetes monitors workloads and works to restore the desired state when failures occur.

For example, if a Pod crashes, Kubernetes can create a replacement through its workload controller.

## 3. Scaling

Kubernetes manages the number of application replicas.

- Scale up: Increase replicas when more capacity is needed.
- Scale down: Reduce replicas when less capacity is needed.

Autoscaling requires appropriate configuration and metrics.

## 4. Networking

Kubernetes provides networking mechanisms that allow workloads to communicate.

For example:

Frontend → Backend → Database

Services provide stable ways to reach application workloads.

## 5. Rolling Updates

Kubernetes can gradually replace old application versions with new ones.

Example:

- v1 v1 v1 v1
- v2 v1 v1 v1
- v2 v2 v1 v1
- v2 v2 v2 v1
- v2 v2 v2 v2

This helps minimize application disruption during updates.

## 6. Desired State and Reconciliation

One of the most important Kubernetes principles is desired state.

Example:

Desired state: 5 replicas.

If one replica fails, Kubernetes works to restore the number of replicas to five.

This continuous process is called reconciliation.

## 7. Docker vs Kubernetes

**Docker:**
- Builds container images.
- Provides tools to run containers.

**Container Runtime:**
- Actually executes containers.

**Kubernetes:**
- Orchestrates workloads across multiple machines.
- Schedules workloads.
- Maintains desired state.
- Manages scaling and networking.

Modern Kubernetes does not require Docker Engine as its container runtime.

## Key Takeaway

Kubernetes orchestrates containerized workloads through:

1. Scheduling
2. Self-healing
3. Scaling
4. Networking
5. Rolling updates
6. Desired-state reconciliation

**Core concept:** Kubernetes continuously works to make the actual state match the desired state.
