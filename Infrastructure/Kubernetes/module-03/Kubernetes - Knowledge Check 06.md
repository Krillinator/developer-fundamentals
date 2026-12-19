---
icon: ☑
---
# Knowledge Check

![[quiz-test-img.jpg|361]]


Test your understanding of: 
* Deployments, 
* ReplicaSets, 
* ConfigMaps, 
* Secrets, 
* Services, 
* Volumes, 
* Horizontal Pod Autoscaling (HPA).

Choose the correct answer for each question. Some questions may have more than one correct answer.

---

### 1. Understanding Deployments and ReplicaSets

**True or False?**
Before you create a Deployment, you must manually create its associated ReplicaSet.

- [ ] True
- [ ] False

---

### 2. Understanding Secrets

**True or False?**
You can use a Kubernetes resource called `SecretMap` to store and manage sensitive information, such as passwords.

- [ ] True
- [ ] False

---

### 3. Understanding ConfigMaps

**Select all that apply.**
Which two of the following can be used to create ConfigMaps that provide configuration to Pods and Deployments?

- [ ] String literals
- [ ] YAML configuration files
- [ ] Container runtimes
- [ ] Service bindings
- [ ] Bash scripts

---

### 4. Understanding Horizontal Pod Autoscaling

What does the Kubernetes Horizontal Pod Autoscaler (HPA) do?

- [ ] Automatically scales the cluster's worker Nodes when more Pods are needed.
- [ ] Automatically increases or decreases the number of Pods based on observed metrics.
- [ ] Automatically rolls out new Deployments when application code changes.
- [ ] Automatically increases or decreases the memory allocated to each container.

---

### 5. Understanding ReplicaSets

**Which of the following statements describes what a ReplicaSet does?**

- [ ] Maintains a stable set of Pods in a cluster, spinning up or deleting Pods as needed.
- [ ] Provides configuration details to Deployments.
- [ ] Rolls out application changes in an automated and controlled manner.
- [ ] Replicates a Deployment.
- [ ] Autoscales an application.

---

### 6. Understanding Kubernetes Services

Why do we use a Kubernetes Service instead of connecting directly to a Pod's IP address?

- [ ] Services automatically encrypt all traffic between Pods.
- [ ] Services provide a stable network endpoint even when Pods are replaced.
- [ ] Services prevent Kubernetes from restarting containers.
- [ ] Services automatically create ConfigMaps for applications.

---

### 7. Understanding Volumes

**True or False?**
An `emptyDir` Volume can preserve files when a container restarts, but its data is deleted when the Pod is removed.

- [ ] True
- [ ] False

---

### 8. Understanding Scaling

Our Deployment specifies `replicas: 3`.
Each Pod contains two containers.
How many containers should Kubernetes run when all replicas are healthy?

- [ ] 2 containers
- [ ] 3 containers
- [ ] 5 containers
- [ ] 6 containers

---

### 9. Understanding Rolling Updates

You build a new Docker image and update the Deployment to reference the new image version.
What does Kubernetes normally do with the default rolling update strategy?

- [ ] Deletes the entire Deployment.
- [ ] Gradually replaces old Pods with new Pods using the updated image.
- [ ] Modifies the Python source code inside existing containers.
- [ ] Automatically updates every Deployment in the cluster.

---

### 10. Connecting to External Services

Our application connects to OpenWeather through HTTPS using an API key stored in a Kubernetes Secret. What is the primary purpose of the API key?

- [ ] To encrypt the Kubernetes Secret.
- [ ] To identify and authenticate our application to OpenWeather.
- [ ] To create a Kubernetes Service.
- [ ] To replace HTTPS.

---

**See how you did below.**

> [!SUCCESS]- Quiz Answers
>
> ### 1. Understanding Deployments and ReplicaSets
>
> - [ ] True
> - [x] False
>
> A **Deployment automatically creates and manages its ReplicaSet**.
>
> You don't need to create a ReplicaSet manually before creating a Deployment.
>
> ---
>
> ### 2. Understanding Secrets
>
> - [ ] True
> - [x] False
>
> Kubernetes uses a resource called **Secret**, not `SecretMap`, to store sensitive information such as passwords, tokens, and API keys.
>
> Secrets are not necessarily encrypted at rest by default.
>
> ---
>
> ### 3. Understanding ConfigMaps
>
> - [x] String literals
> - [x] YAML configuration files
> - [ ] Container runtimes
> - [ ] Service bindings
> - [ ] Bash scripts
>
> ConfigMaps can be created directly from **string literals** using `kubectl create configmap --from-literal`, or defined in **YAML configuration files** and applied using `kubectl apply -f`.
>
> Bash scripts can execute these commands, but they aren't a Kubernetes ConfigMap creation method themselves.
>
> ---
>
> ### 4. Understanding Horizontal Pod Autoscaling
>
> - [ ] Automatically scales the cluster's worker Nodes when more Pods are needed.
> - [x] Automatically increases or decreases the number of Pods based on observed metrics.
> - [ ] Automatically rolls out new Deployments when application code changes.
> - [ ] Automatically increases or decreases the memory allocated to each container.
>
> **HPA adjusts the number of Pod replicas** based on observed metrics, such as CPU or memory utilization.
>
> HPA doesn't automatically change the CPU or memory allocated to individual containers.
>
> ---
>
> ### 5. Understanding ReplicaSets
>
> - [x] Maintains a stable set of Pods in a cluster, spinning up or deleting Pods as needed.
> - [ ] Provides configuration details to Deployments.
> - [ ] Rolls out application changes in an automated and controlled manner.
> - [ ] Replicates a Deployment.
> - [ ] Autoscales an application.
>
> A **ReplicaSet maintains the desired number of Pods**, creating replacement Pods or deleting excess Pods as needed.
>
> The **scheduler** assigns new Pods to Nodes, while the **kubelet** works with the container runtime to start their containers.
>
> ---
>
> ### 6. Understanding Kubernetes Services
>
> - [ ] Services automatically encrypt all traffic between Pods.
> - [x] Services provide a stable network endpoint even when Pods are replaced.
> - [ ] Services prevent Kubernetes from restarting containers.
> - [ ] Services automatically create ConfigMaps for applications.
>
> A **Kubernetes Service provides a stable network endpoint**, allowing applications to communicate without depending on changing Pod IP addresses.
>
> **What about SSL/TLS encryption?**
> Services can forward encrypted HTTPS/TLS traffic, but **they do not automatically encrypt it**.
>
> **Remember:** A Service handles networking and routing, while TLS handles encryption.
>
> ---
>
> ### 7. Understanding Volumes
>
> - [x] True
> - [ ] False
>
> An `emptyDir` Volume preserves files when a container restarts within the same Pod.
> However, its data is deleted when the Pod is removed from its Node.
>
>
> ---
>
> ### 8. Understanding Scaling
>
> - [ ] 2 containers
> - [ ] 3 containers
> - [ ] 5 containers
> - [x] 6 containers
>
> Our Deployment runs **3 Pods**, and each Pod contains **2 containers**.
>
> `3 × 2 = 6 containers`
>
> Kubernetes should run **6 containers in total** when all replicas are healthy.
>
> ---
>
> ### 9. Understanding Rolling Updates
>
> - [ ] Deletes the entire Deployment.
> - [x] Gradually replaces old Pods with new Pods using the updated image.
> - [ ] Modifies the Python source code inside existing containers.
> - [ ] Automatically updates every Deployment in the cluster.
>
> A **rolling update gradually replaces old Pods with new Pods** using the updated container image.
>
> This helps maintain application availability during updates.
>
> The Deployment controls how many Pods can be unavailable and how many extra Pods can temporarily run during the update.
>
> ---
>
> ### 10. Connecting to External Services
>
> - [ ] To encrypt the Kubernetes Secret.
> - [x] To identify and authenticate our application to OpenWeather.
> - [ ] To create a Kubernetes Service.
> - [ ] To replace HTTPS.
>
> The **API key identifies and authenticates our application** when making requests to OpenWeather.
>
> The API key doesn't encrypt anything.
>
> **HTTPS protects data in transit**, while the API key identifies the requesting client.
>
> ---
>

**Passing grade: 80% (at least 8 out of 10 correct)**

Continue on: [[Kubernetes - Module 04]]