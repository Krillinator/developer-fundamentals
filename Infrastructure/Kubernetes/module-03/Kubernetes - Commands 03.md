---
icon: LiTerminal
---

## Table of Contents

[[#Pod Management|Pod Management]]
[[#Troubleshooting Pods|Troubleshooting Pods]]
[[#Deployments and ReplicaSets|Deployments and ReplicaSets]]
[[#Horizontal Pod Autoscaling|Horizontal Pod Autoscaling]]
[[#Rolling Updates|Rolling Updates]]
[[#ConfigMaps|ConfigMaps]]
[[#Secrets|Secrets]]
[[#Securing Secrets|Securing Secrets]]
[[#Volumes|Volumes]]
[[#Service Binding|Service Binding]]
[[#Working with YAML Files|Working with YAML Files]]
[[#Quick Kubernetes Troubleshooting|Quick Kubernetes Troubleshooting]]
[[#Useful kubectl Options|Useful kubectl Options]]

---

# Kubernetes Command Reference

A quick reference for commonly used Kubernetes and `kubectl` commands covered in Module 03.

This module focuses on **managing applications, scaling Pods, updating Deployments, handling configuration and sensitive information, and working with Volumes**.

---

## Pod Management

| Command | What it does |
| --- | --- |
| `kubectl get pods` | List Pods in the current namespace |
| `kubectl get pods -o wide` | Show Pods and their assigned Nodes |
| `kubectl describe pod <pod-name>` | Show detailed Pod information |
| `kubectl delete pod <pod-name>` | Delete a Pod |
| `kubectl get pods -w` | Watch Pods as their status changes |
| `kubectl get pods -l app=app-one` | List Pods matching a label |
| `kubectl get pods -A` | List Pods across all namespaces |

Example:

```bash
kubectl get pods -o wide
```

This helps us inspect our Pods, their status, IP addresses, and assigned Nodes.

> [!NOTE]
> When a Pod belongs to a ReplicaSet managed by a Deployment, deleting it normally causes the ReplicaSet to create a replacement.
>
> The **ReplicaSet controller** creates the replacement Pod object, the **Scheduler** assigns it to a Node, and the **kubelet** ensures its containers are started.

---

## Troubleshooting Pods

| Command | What it does |
| --- | --- |
| `kubectl logs <pod-name>` | Show logs from a Pod's container |
| `kubectl logs -f <pod-name>` | Follow logs in real time |
| `kubectl logs <pod-name> --previous` | Show logs from the previous container instance |
| `kubectl logs deployment/app-one` | Show logs from a Pod belonging to the Deployment |
| `kubectl describe pod <pod-name>` | Inspect Pod conditions and events |
| `kubectl get events --sort-by=.metadata.creationTimestamp` | Show events in chronological order |
| `kubectl exec -it <pod-name> -- /bin/sh` | Open a shell inside a running container |
| `kubectl exec <pod-name> -- ls /app` | List files inside a container |

Example:

```bash
kubectl logs <pod-name> --previous
```

This is particularly useful when a container repeatedly crashes and restarts.

**Common problems:**

- **CrashLoopBackOff:** A container repeatedly fails and restarts.
- **ImagePullBackOff:** Kubernetes cannot download the container image.
- **Pending:** The Pod has not been scheduled or cannot start yet.
- **CreateContainerConfigError:** A container cannot start because of a configuration problem, such as a missing Secret.

> [!TIP]
> Start with `kubectl get pods`, then inspect the failing Pod using `kubectl describe pod` and `kubectl logs`.

---

## Deployments and ReplicaSets

| Command | What it does |
| --- | --- |
| `kubectl get deployments` | List Deployments |
| `kubectl get rs` | List ReplicaSets |
| `kubectl describe deployment <name>` | Show Deployment details |
| `kubectl describe rs <name>` | Show ReplicaSet details |
| `kubectl scale deployment app-one --replicas=3` | Set the desired replica count to 3 |
| `kubectl get deployment app-one -o yaml` | Show the Deployment configuration |
| `kubectl get deployments -A` | List Deployments across all namespaces |

Example:

```bash
kubectl scale deployment app-one --replicas=3
```

This changes the desired number of Pods to **3**.

The Deployment manages the ReplicaSet, which maintains the requested number of Pods.

> [!NOTE]
> A **ReplicaSet maintains the desired Pod count**, but doesn't independently decide when to autoscale.
>
> A **Deployment manages ReplicaSets**, including application updates.

---

## Horizontal Pod Autoscaling

| Command | What it does |
| --- | --- |
| `kubectl get hpa` | List Horizontal Pod Autoscalers |
| `kubectl get hpa -w` | Watch HPA metrics and replica counts |
| `kubectl describe hpa <name>` | Show HPA configuration and scaling events |
| `kubectl autoscale deployment app-one --cpu=50% --min=2 --max=6` | Create a CPU-based HPA |
| `kubectl top pods` | Show current Pod CPU and memory usage |
| `kubectl top nodes` | Show current Node CPU and memory usage |
| `kubectl delete hpa <name>` | Delete an HPA |

Example:

```bash
kubectl autoscale deployment app-one --cpu=50% --min=2 --max=6
```

This creates an HPA that targets **50% average CPU utilization**, with a minimum of 2 Pods and a maximum of 6.

The CPU utilization percentage is calculated relative to the containers' CPU requests.

Example:

```yaml
resources:
  requests:
    cpu: 100m
    memory: 64Mi
```

If a container uses `80m` CPU against its `100m` request:

`80 ÷ 100 × 100 = 80%`

This is above the 50% target, so HPA may increase the replica count.

> [!NOTE]
> HPA adjusts **the number of Pods**, not the CPU or memory requested by individual containers.
>
> CPU-based utilization scaling requires appropriate CPU requests and a working metrics source, such as Metrics Server.

---

## Rolling Updates

| Command | What it does |
| --- | --- |
| `kubectl rollout status deployment/app-one` | Check rollout progress |
| `kubectl rollout history deployment/app-one` | Show rollout revision history |
| `kubectl rollout undo deployment/app-one` | Roll back to the previous revision |
| `kubectl rollout undo deployment/app-one --to-revision=2` | Roll back to a specific revision |
| `kubectl rollout restart deployment/app-one` | Restart Pods through a new rollout |
| `kubectl rollout pause deployment/app-one` | Pause a rollout |
| `kubectl rollout resume deployment/app-one` | Resume a paused rollout |
| `kubectl set image deployment/app-one app-one=ayrayen/app-one:1.5` | Update the container image |

Example:

```bash
kubectl set image deployment/app-one app-one=ayrayen/app-one:1.5
kubectl rollout status deployment/app-one
```

This updates the Deployment to use image version `1.5`.

Kubernetes gradually replaces the old Pods with new Pods according to the Deployment's rolling update strategy.

Example:

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 1
```

- **maxSurge:** How many extra Pods may temporarily exist during the update.
- **maxUnavailable:** How many desired replicas may be unavailable during the update.

> [!NOTE]
> Updating a Deployment doesn't build or upload a Docker image.
>
> The image must already be available to the cluster, for example through Docker Hub or by loading it into kind.

---

## ConfigMaps

| Command | What it does |
| --- | --- |
| `kubectl get configmaps` | List ConfigMaps |
| `kubectl get cm` | Shorter version of the same command |
| `kubectl describe configmap <name>` | Show ConfigMap details |
| `kubectl get configmap <name> -o yaml` | Show ConfigMap data in YAML |
| `kubectl create configmap app-one-config --from-literal=MESSAGE=Hello` | Create a ConfigMap from a literal |
| `kubectl create configmap app-one-config --from-env-file=config.env` | Create a ConfigMap from an environment file |
| `kubectl apply -f configmap.yaml` | Create or update a ConfigMap using YAML |
| `kubectl delete configmap <name>` | Delete a ConfigMap |

Example:

```bash
kubectl create configmap app-one-config --from-literal=MESSAGE=Hello
```

This creates a ConfigMap containing the key `MESSAGE` and value `Hello`.

A Deployment can reference this value:

```yaml
env:
  - name: MESSAGE
    valueFrom:
      configMapKeyRef:
        name: app-one-config
        key: MESSAGE
```

> [!NOTE]
> ConfigMaps are intended for **non-sensitive configuration**.
>
> Environment variables populated from ConfigMaps are not automatically updated inside existing containers when the ConfigMap changes. The Pods normally need to be restarted to receive updated environment values.

---

## Secrets

| Command | What it does |
| --- | --- |
| `kubectl get secrets` | List Secrets |
| `kubectl get secrets -n default` | List Secrets in the default namespace |
| `kubectl describe secret <name>` | Show Secret metadata and key names |
| `kubectl get secret <name> -o yaml` | Show the Secret resource in YAML |
| `kubectl create secret generic app-one-secret --from-literal=API_KEY=<value>` | Create a Secret from a literal |
| `kubectl create secret generic app-one-secret --from-file=API_KEY=./api-key.txt` | Create a Secret from a file |
| `kubectl apply -f secret.yaml` | Create or update a Secret from YAML |
| `kubectl delete secret <name>` | Delete a Secret |

Example:

```bash
kubectl create secret generic app-one-secret --from-file=API_KEY=./api-key.txt
```

This creates a Secret containing an `API_KEY` entry.

A Deployment can access the Secret as an environment variable:

```yaml
env:
  - name: API_KEY
    valueFrom:
      secretKeyRef:
        name: app-one-secret
        key: API_KEY
```

Or mount it as a file:

```yaml
volumeMounts:
  - name: app-secrets
    mountPath: /app/secrets
    readOnly: true

volumes:
  - name: app-secrets
    secret:
      secretName: app-one-secret
```

The application can then read:

`/app/secrets/API_KEY`

> [!WARNING]
> Avoid placing real API keys directly in commands, source code, or committed YAML files.
>
> Commands containing literal Secret values may expose them through shell history or other local processes.

---

## Securing Secrets

| Command | What it does |
| --- | --- |
| `kubectl auth can-i get secrets` | Check whether your current identity can read Secrets |
| `kubectl auth can-i list secrets -n default` | Check permission to list Secrets in a namespace |
| `kubectl get secret <name> -o jsonpath='{.data.API_KEY}'` | Retrieve the Base64-encoded API_KEY value |
| `kubectl get secret <name> -o jsonpath='{.data.API_KEY}' \| base64 --decode` | Decode the API_KEY value locally |
| `kubectl get serviceaccounts` | List ServiceAccounts |
| `kubectl get roles,rolebindings` | Inspect namespaced RBAC resources |

Example:

```bash
kubectl auth can-i get secrets
```

This checks whether your current Kubernetes identity is allowed to retrieve Secrets.

**Important security concepts:**

- **Base64 is encoding, not encryption.**
- **RBAC** controls which identities can access Secrets through the Kubernetes API.
- **Encryption at rest** can protect Secrets stored in etcd when configured.
- **Secret Volumes** allow applications to read Secret values through mounted files.
- **`.gitignore`** helps prevent accidental commits, but doesn't secure a Secret that has already been committed.

> [!WARNING]
> Decoding a Secret displays its sensitive value in the terminal.
>
> Avoid printing real credentials unless necessary, and never include them in shared logs or screenshots.

---

## Volumes

| Command | What it does |
| --- | --- |
| `kubectl describe pod <pod-name>` | Inspect a Pod's Volumes and mounts |
| `kubectl exec <pod-name> -- ls /app/data` | List files in a mounted directory |
| `kubectl exec <pod-name> -- cat /app/data/report.txt` | Read a file inside a Volume |
| `kubectl exec <pod-name> -- mkdir -p /app/data/reports` | Create a directory in a mounted Volume |
| `kubectl exec <pod-name> -- sh -c 'echo Hello > /app/data/message.txt'` | Write a file into a mounted Volume |
| `kubectl get pvc` | List PersistentVolumeClaims |
| `kubectl get pv` | List PersistentVolumes |

Example:

```yaml
volumeMounts:
  - name: app-data
    mountPath: /app/data

volumes:
  - name: app-data
    emptyDir: {}
```

This creates an `emptyDir` Volume and mounts it at `/app/data`.

We can write a file:

```bash
kubectl exec <pod-name> -- sh -c 'echo Hello > /app/data/message.txt'
```

And read it:

```bash
kubectl exec <pod-name> -- cat /app/data/message.txt
```

**Common Volume types:**

| Volume type | Purpose |
| --- | --- |
| `emptyDir` | Temporary storage shared by containers in a Pod |
| `configMap` | Expose ConfigMap data as files |
| `secret` | Expose Secret data as files |
| `persistentVolumeClaim` | Access storage through a PersistentVolumeClaim |
| `hostPath` | Mount a path from the Node's filesystem |

> [!NOTE]
> An `emptyDir` Volume survives container restarts while the Pod remains on the same Node.
>
> Its contents are removed when the Pod is removed from that Node.
>
> For data that must survive Pod replacement, use suitable persistent storage.

---

## Service Binding

| Command | What it does |
| --- | --- |
| `kubectl get services` | List Kubernetes Services |
| `kubectl describe service <name>` | Inspect a Service |
| `kubectl get configmaps` | List available ConfigMaps |
| `kubectl get secrets` | List available Secrets |
| `kubectl describe pod <pod-name>` | Inspect a Pod's environment and Volume references |
| `kubectl exec <pod-name> -- printenv` | Display environment variables inside a container |
| `kubectl get deployment <name> -o yaml` | Inspect how a Deployment references configuration |

**Service binding** describes providing an application with the connection details and credentials it needs to communicate with another service.

For example, our Flask application may need:

- An API endpoint.
- An API key.
- Configuration values.

We can provide these through ConfigMaps, Secrets, environment variables, or mounted files.

Example:

```yaml
env:
  - name: API_KEY
    valueFrom:
      secretKeyRef:
        name: app-one-secret
        key: API_KEY
```

Our application can then use the API key when connecting to OpenWeather through HTTPS.

> [!NOTE]
> Service binding is a concept and can also refer to specific tooling such as the Service Binding Specification.
>
> Kubernetes doesn't have a universal built-in `kubectl create servicebinding` command.
>
> The commands above help inspect the Kubernetes resources used to supply application configuration and credentials.

---

## Working with YAML Files

| Command | What it does |
| --- | --- |
| `kubectl apply -f deployment.yaml` | Create or update a Deployment |
| `kubectl apply -f configmap.yaml` | Create or update a ConfigMap |
| `kubectl apply -f secret.yaml` | Create or update a Secret |
| `kubectl apply -f hpa.yaml` | Create or update an HPA |
| `kubectl apply -f <directory>/` | Apply YAML configuration files from a directory |
| `kubectl delete -f <file>.yaml` | Delete resources defined in a YAML file |
| `kubectl diff -f <file>.yaml` | Preview differences between the file and live resources |
| `kubectl get deployment <name> -o yaml` | Inspect a Deployment's current API representation |

Example:

```bash
kubectl apply -f deployment.yaml
kubectl rollout status deployment/app-one
```

Kubernetes receives the desired configuration through the API Server.

Controllers then work to reconcile the actual cluster state with the desired state.

> [!NOTE]
> Kubernetes doesn't continuously monitor local YAML files.
>
> Changes must be applied again using `kubectl apply`, or through another deployment process.

---

# Quick Kubernetes Troubleshooting

| Question | Command |
| --- | --- |
| Are my Pods running? | `kubectl get pods` |
| Which Node runs each Pod? | `kubectl get pods -o wide` |
| Why is my Pod failing? | `kubectl describe pod <pod-name>` |
| What error caused my container to crash? | `kubectl logs <pod-name> --previous` |
| How do I follow application logs? | `kubectl logs -f <pod-name>` |
| What events occurred in the cluster? | `kubectl get events --sort-by=.metadata.creationTimestamp` |
| How many replicas are running? | `kubectl get deployments` |
| Which ReplicaSets exist? | `kubectl get rs` |
| Is my HPA working? | `kubectl get hpa` |
| Why isn't HPA scaling? | `kubectl describe hpa <name>` |
| How much CPU are Pods using? | `kubectl top pods` |
| Is my Deployment updating? | `kubectl rollout status deployment/<name>` |
| How do I view rollout history? | `kubectl rollout history deployment/<name>` |
| How do I undo an update? | `kubectl rollout undo deployment/<name>` |
| Which ConfigMaps exist? | `kubectl get configmaps` |
| Which Secrets exist? | `kubectl get secrets` |
| Can my identity read Secrets? | `kubectl auth can-i get secrets` |
| Is my Secret mounted correctly? | `kubectl describe pod <pod-name>` |
| How do I inspect a mounted directory? | `kubectl exec <pod-name> -- ls /app/data` |
| How do I inspect a Deployment's YAML? | `kubectl get deployment <name> -o yaml` |
| How do I inspect a Kubernetes resource? | `kubectl describe <resource> <name>` |

---

## Useful kubectl Options

| Option | What it does |
| --- | --- |
| `-o wide` | Show additional resource information |
| `-o yaml` | Display a resource in YAML format |
| `-A` | Include resources across all namespaces |
| `-n <namespace>` | Work within a specific namespace |
| `-f <file>` | Use a configuration file |
| `-l <label>` | Filter resources using labels |
| `-w` | Watch resources for changes |
| `--previous` | Show logs from a previous container instance |
| `--replicas=<number>` | Specify a desired replica count when scaling |
| `--from-literal` | Create ConfigMap or Secret entries from literal values |
| `--from-file` | Create ConfigMap or Secret entries from files |
| `--from-env-file` | Create ConfigMap or Secret entries from environment files |
| `--cpu=<percentage>` | Specify an HPA CPU utilization target with `kubectl autoscale` |
| `--min=<number>` | Specify the minimum HPA replica count |
| `--max=<number>` | Specify the maximum HPA replica count |

> [!TIP]
> You don't need to memorize every command.
>
> Use `kubectl --help` to explore available commands, `kubectl <command> --help` for command-specific options, and `kubectl explain` to understand Kubernetes resource definitions.
>
> For troubleshooting, start with `get`, continue with `describe`, and use `logs` to investigate application errors.
