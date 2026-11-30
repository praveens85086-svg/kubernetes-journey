# Kubernetes Architecture

## 1. Introduction

A Kubernetes cluster consists of two major parts:

1. Control Plane – The brain of the cluster.
2. Worker Nodes – The machines that run application workloads.

A cluster is a group of machines working together to run containerized applications.

## 2. What is a Pod?

A Pod is the smallest deployable unit in Kubernetes.

Kubernetes does not deploy containers directly. It deploys Pods, which contain one or more containers.

A Pod provides:
- A shared network namespace.
- Shared storage volumes when configured.
- An environment for running application containers.

## 3. Control Plane Components

The Control Plane manages the Kubernetes cluster and maintains its desired state.

It consists of four major components.

### A. API Server

The API Server is the central communication point of Kubernetes.

Responsibilities:
- Receives Kubernetes API requests.
- Authenticates users.
- Checks authorization.
- Validates requests.
- Provides access to cluster information.
- Coordinates communication between control-plane components.

When we execute:

```bash
kubectl apply -f pod.yaml
```

kubectl communicates with the API Server.

**Remember:** The API Server is the only control-plane component that directly communicates with etcd.

### B. etcd

etcd is a distributed key-value database that stores Kubernetes cluster state.

It stores information such as:
- Pod definitions.
- Deployment configurations.
- Node information.
- Secrets.
- ConfigMaps.
- Cluster configuration.

Example (conceptual):

```text
KEY                  VALUE

deployment/nginx     3 replicas
pod/nginx-1          Running
pod/nginx-2          Running
pod/nginx-3          Running
```

#### What is Quorum?

etcd uses the Raft consensus algorithm.

A majority of members must be available to maintain consensus.

| Members | Majority required | Failures tolerated |
|---|---:|---:|
| 1 | 1 | 0 |
| 3 | 2 | 1 |
| 5 | 3 | 2 |
| 7 | 4 | 3 |

Production clusters commonly use three or five etcd members.

#### What happens if etcd fails?

The control plane loses access to its persistent cluster state.

Existing workloads may continue running, but Kubernetes cannot reliably manage or update the cluster until etcd availability is restored.

### C. Scheduler

The Scheduler decides which worker node should run a newly created Pod.

It considers:
- CPU resource requests.
- Memory resource requests.
- Available node resources.
- Node affinity and scheduling constraints.
- Taints and tolerations.

**Important:** The Scheduler selects a suitable node. It does not start the container.

### D. Controller Manager

The Controller Manager runs multiple controllers that monitor cluster resources and reconcile actual state with desired state.

Examples:
- Node Controller.
- Job Controller.
- Deployment-related controllers.
- EndpointSlice Controller.

Example:

```text
Desired replicas: 3
Actual replicas: 2

Controller notices the difference.

A replacement Pod is created.

Desired replicas: 3
Actual replicas: 3
```

This process is called reconciliation.

## 4. Worker Node Components

Worker nodes execute application workloads.

Each worker node has three important components.

### A. Kubelet

Kubelet is the agent running on each worker node.

Responsibilities:
- Watches for Pods assigned to its node.
- Instructs the container runtime to start containers.
- Monitors container and Pod health.
- Reports node and Pod status to the API Server.

Think of kubelet as the local supervisor responsible for running assigned Pods.

### B. Kube-proxy

Kube-proxy helps implement Kubernetes Service networking.

Responsibilities:
- Maintains network rules.
- Helps route traffic to appropriate backend Pods.
- Supports Service communication.

Important: kube-proxy is not responsible for encrypting all cluster communication.

### C. Container Runtime

The container runtime actually executes containers.

Examples:
- containerd
- CRI-O

Responsibilities:
- Pulls container images.
- Creates containers.
- Starts containers.
- Stops containers.

Kubernetes communicates with the container runtime through the Container Runtime Interface (CRI).

Modern Kubernetes does not require Docker Engine as its container runtime.

Docker-built images can still run because they follow the OCI image format.

## 5. How a Pod Gets Deployed

Let's understand what happens when we execute:

```bash
kubectl apply -f pod.yaml
```

### Step 1: Request

We submit a request using kubectl.

### Step 2: API Server

The API Server receives the request and performs authentication, authorization and validation.

### Step 3: etcd

The accepted desired configuration is persisted in etcd.

At this stage, the Pod may not be running yet.

### Step 4: Scheduler

The Scheduler identifies an appropriate worker node.

It assigns the Pod to that node through the API Server.

### Step 5: Kubelet

The kubelet on the selected worker node notices the Pod assignment.

### Step 6: Container Runtime

Kubelet instructs the container runtime to:
- Pull the image if necessary.
- Create the container.
- Start the container.

### Step 7: Status Reporting

Kubelet reports Pod status through the API Server.

Kubernetes records the updated state.

### Complete Flow

```text
USER
  |
  v
kubectl
  |
  v
API SERVER
  |
  v
etcd
  |
  v
SCHEDULER
  |
  v
API SERVER
  |
  v
KUBELET
  |
  v
CONTAINER RUNTIME
  |
  v
CONTAINER RUNNING
  |
  v
STATUS REPORTING
  |
  v
API SERVER
```

Remember:

**REQUEST → RECORD → SCHEDULE → ASSIGN → RUN → REPORT**

## 6. Desired State vs Actual State

This is one of the most important concepts in Kubernetes.

Example:

```text
Desired state: 3 replicas
Actual state:  2 replicas
```

A controller notices the difference and works to restore the desired state.

Eventually:

```text
Desired state: 3 replicas
Actual state:  3 replicas
```

Kubernetes continuously observes and reconciles workloads.

This is the foundation of Kubernetes self-healing.

## 7. Component Memory Map

| Component | Responsibility |
|---|---|
| API Server | Central communication point |
| etcd | Cluster database |
| Scheduler | Selects worker nodes |
| Controller Manager | Reconciles desired state |
| Kubelet | Manages assigned Pods |
| Kube-proxy | Helps implement Service networking |
| Container Runtime | Executes containers |
| Pod | Smallest deployable unit |

## 8. Key Takeaways

1. A Kubernetes cluster has a Control Plane and Worker Nodes.
2. The API Server is the central communication point.
3. etcd stores persistent cluster state.
4. Scheduler selects a suitable worker node.
5. Controller Manager maintains desired state.
6. Kubelet manages Pods assigned to its node.
7. Container Runtime actually starts containers.
8. Kube-proxy helps implement Service networking.
9. Kubernetes uses reconciliation to maintain desired state.

## Interview Explanation

Kubernetes architecture consists of a Control Plane and Worker Nodes.

The Control Plane contains the API Server, etcd, Scheduler and Controller Manager. Worker Nodes contain kubelet, kube-proxy and a container runtime.

When we submit a workload using kubectl, the API Server processes the request, etcd stores the cluster state, the Scheduler selects a suitable worker node, and the kubelet instructs the container runtime to start the application.

Controllers continuously reconcile actual state with desired state to maintain the cluster.

**Core concept: Kubernetes coordinates all these components through its API to manage containerized workloads across a cluster.**
