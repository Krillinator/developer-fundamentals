---
icon: LiTerminal
---
## Table of Contents

- [Cluster Information](#cluster-information)
- [Nodes](#nodes)
- [Pods](#pods)
- [Namespaces](#namespaces)
- [Deployments](#deployments)
- [ReplicaSets](#replicasets)
- [Services](#services)
- [Working with YAML Files](#working-with-yaml-files)
- [Getting Help](#getting-help)
- [Quick Kubernetes Troubleshooting](#quick-kubernetes-troubleshooting)
- [Useful kubectl Options](#useful-kubectl-options)

---
# Kubernetes Command Reference

A quick reference for commonly used Kubernetes and `kubectl` commands covered in Module 02.

---

## Cluster Information

| Command | What it does |
|---|---|
| `kubectl version` | Show Kubernetes client and server version information |
| `kubectl cluster-info` | Show information about the current cluster |
| `kubectl config current-context` | Show which Kubernetes context is currently selected |
| `kubectl config get-contexts` | List available Kubernetes contexts |
| `kubectl config use-context <context>` | Switch to another Kubernetes context |
| `kubectl api-resources` | List resource types supported by the API Server |

> [!NOTE]
> A **context** determines which Kubernetes cluster and user configuration `kubectl` uses.
>
> For our local kind cluster, the context might look like `kind-kubernetes-practice-02`.

---

## Nodes

| Command | What it does |
|---|---|
| `kubectl get nodes` | List Nodes in the cluster |
| `kubectl get nodes -o wide` | Show Nodes with additional information, including IP addresses and container runtimes |
| `kubectl describe node <node-name>` | Show detailed information about a Node |

Example:

```bash
kubectl get nodes -o wide
```

This helps us identify our **control-plane and worker Nodes**, their status, and their available information.

---

## Pods

| Command | What it does |
|---|---|
| `kubectl get pods` | List Pods in the current namespace |
| `kubectl get pods -o wide` | Show Pods with additional information, including their assigned Nodes |
| `kubectl get pods -A` | List Pods across all namespaces |
| `kubectl get pods -n <namespace>` | List Pods in a specific namespace |
| `kubectl describe pod <pod-name>` | Show detailed information about a Pod |
| `kubectl logs <pod-name>` | Show logs from a Pod's container |
| `kubectl delete pod <pod-name>` | Delete a Pod |

Example:

```bash
kubectl get pods -o wide
```

The `NODE` column shows where each Pod has been scheduled.

> [!NOTE]
> When a Pod belongs to a Deployment, deleting it usually causes its ReplicaSet to create a replacement to maintain the desired replica count.

---

## Namespaces

| Command | What it does |
|---|---|
| `kubectl get namespaces` | List namespaces in the cluster |
| `kubectl get ns` | Shorter version of the same command |
| `kubectl get pods -n kube-system` | Show Pods in the `kube-system` namespace |
| `kubectl get pods -A` | Show Pods across all namespaces |

Example:

```bash
kubectl get pods -n kube-system
```

This allows us to inspect system Pods such as **CoreDNS**.

The `-n` option specifies a namespace, while `-A` means `--all-namespaces`.

---

## Deployments

| Command | What it does |
|---|---|
| `kubectl get deployments` | List Deployments |
| `kubectl get deployments -o wide` | Show Deployments with additional information |
| `kubectl describe deployment <name>` | Show detailed information about a Deployment |
| `kubectl scale deployment <name> --replicas=3` | Change the desired replica count to 3 |
| `kubectl delete deployment <name>` | Delete a Deployment |

Example:

```bash
kubectl scale deployment app-one --replicas=3
```

This changes the desired state of the Deployment.

The **Deployment and ReplicaSet controllers** work to maintain three Pods, while the **Scheduler** assigns newly created Pods to suitable Nodes.

---

## ReplicaSets

| Command | What it does |
|---|---|
| `kubectl get replicasets` | List ReplicaSets |
| `kubectl get rs` | Shorter version of the same command |
| `kubectl describe replicaset <name>` | Show detailed information about a ReplicaSet |
| `kubectl get rs -o wide` | Show ReplicaSets with additional information |

> [!NOTE]
> When we create a Deployment, Kubernetes automatically creates and manages a ReplicaSet for it.
>
> The ReplicaSet maintains the desired number of Pods.

---

## Services

| Command | What it does |
|---|---|
| `kubectl get services` | List Services |
| `kubectl get svc` | Shorter version of the same command |
| `kubectl get services -o wide` | Show Services with additional information |
| `kubectl describe service <name>` | Show detailed information about a Service |
| `kubectl port-forward service/<name> 8080:5000` | Forward local port 8080 to port 5000 on the Service |
| `kubectl delete service <name>` | Delete a Service |

Example:

```bash
kubectl port-forward service/app-one-service 8080:5000
```

This allows us to access our application locally through:

```text
http://localhost:8080
```

> [!NOTE]
> A Service uses label selectors to identify matching Pods. It doesn't select Pods based on their Deployment name.

---

## Working with YAML Files

| Command | What it does |
|---|---|
| `kubectl apply -f <file>.yaml` | Create or update resources using a YAML configuration |
| `kubectl apply -f <directory>/` | Apply configuration files from a directory |
| `kubectl delete -f <file>.yaml` | Delete resources defined in a YAML file |
| `kubectl get deployment <name> -o yaml` | Show a Deployment's current API representation in YAML |
| `kubectl get service <name> -o yaml` | Show a Service's current API representation in YAML |

Example:

```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

The configuration describes the **desired state** of our resources.

Kubernetes receives the configuration through the API Server, and its controllers work to reconcile the cluster with that desired state.

> [!NOTE]
> Kubernetes doesn't continuously monitor local YAML files.

---

## Getting Help

| Command | What it does |
|---|---|
| `kubectl --help` | Show available commands and general help |
| `kubectl get --help` | Show help and examples for the `get` command |
| `kubectl describe --help` | Show help and examples for the `describe` command |
| `kubectl explain pod` | Explain the Pod resource and its fields |
| `kubectl explain deployment.spec` | Explain the `spec` field of a Deployment |
| `kubectl explain deployment.spec.replicas` | Explain the Deployment replica count field |

Example:

```bash
kubectl explain deployment.spec.replicas
```

This allows us to explore Kubernetes resource definitions directly from the command line.

---

# Quick Kubernetes Troubleshooting

| Question | Command |
|---|---|
| Which cluster am I currently using? | `kubectl config current-context` |
| Is my cluster accessible? | `kubectl cluster-info` |
| What Nodes are available? | `kubectl get nodes` |
| Which Nodes are hosting my Pods? | `kubectl get pods -o wide` |
| Are all my Pods running? | `kubectl get pods` |
| Why isn't a Pod running correctly? | `kubectl describe pod <pod-name>` |
| What is my application outputting? | `kubectl logs <pod-name>` |
| What system Pods are running? | `kubectl get pods -n kube-system` |
| How many Deployment replicas are ready? | `kubectl get deployments` |
| What ReplicaSets exist? | `kubectl get rs` |
| What Services exist? | `kubectl get services` |
| How do I access my Service locally? | `kubectl port-forward service/<name> 8080:5000` |
| How do I apply my YAML configuration? | `kubectl apply -f <file>.yaml` |
| How do I investigate a resource? | `kubectl describe <resource> <name>` |
| How do I learn about a resource field? | `kubectl explain <resource>.<field>` |

---

## Useful kubectl Options

| Option | What it does |
|---|---|
| `-o wide` | Show additional information in the output |
| `-o yaml` | Display a resource in YAML format |
| `-A` | Include resources across all namespaces |
| `-n <namespace>` | Work within a specific namespace |
| `-f <file>` | Use a configuration file |
| `--replicas=<number>` | Specify a desired replica count when scaling |

> [!TIP]
> You don't need to memorize every command.
>
> Start with `kubectl --help`, explore commands using `--help`, and use `kubectl explain` to understand Kubernetes resource definitions.
