---
icon: LiChartNoAxesCombined
---
# Table of Contents

1. [[#Overview|Overview]]
2. [[#Introduction|Introduction]]
3. [[#Understanding Horizontal Pod Autoscaling|Understanding Horizontal Pod Autoscaling]]
4. [[#Preparing Our Application|Preparing Our Application]]
5. [[#Creating a Horizontal Pod Autoscaler|Creating a Horizontal Pod Autoscaler]]
6. [[#Inspecting Our Autoscaler|Inspecting Our Autoscaler]]
    - [[#What Is Metrics Server?|What Is Metrics Server?]]
    - [[#Where Does Metrics Server Run?|Where Does Metrics Server Run?]]
    - [[#Installing Metrics Server|Installing Metrics Server]]
    - [[#Verifying the Installation|Verifying the Installation]]
	    - [[#Understanding the Problem|Understanding the Problem]]
	    - [[#Fixing the Problem|Fixing the Problem]]
	    - [[#Verifying The Fix|Verifying the Fix]]
    - [[#Configuring CPU Requests|Configuring CPU Requests]]
    - [[#Understanding Resource Requests|Understanding Resource Requests]]
    - [[#Applying Our Changes|Applying Our Changes]]
7. [[#Watching The Pods Scale|Watching The Pods Scale]]
8. [[#How HPA Handles Multiple Containers (theory)|How HPA Handles Multiple Containers]]
9. [[#Managing Our Autoscaler|Managing Our Autoscaler]]
10. [[#What's Next?|What's Next?]]

---

# Overview

![[undraw_startup-growth_2sgm.svg|355]]

We've learned how Deployments and ReplicaSets maintain a desired number of Pods, but what if demand increases? How is that handled by Kubernetes?

In this lesson, we'll check out **Horizontal Pod Autoscaling (HPA)**, configure an autoscaler, and see how Kubernetes automatically adjusts the number of Pods based on resource usage.

---

### Introduction

Imagine our `app-one` web application has grown in popularity. More users are visiting, and our Pods are experiencing higher CPU usage during busy periods.

Instead of manually increasing or decreasing the number of Pods, we can use a **Horizontal Pod Autoscaler (HPA)** to automatically adjust them based on demand.

![[kubernetes-hpa-yaml-file.png|270]]

Just like Deployments and Services, we can configure an HPA **declaratively using YAML**. Our `hpa.yaml` file defines:

- **Which Deployment** we want to scale.
- **Minimum and maximum replicas** Kubernetes can scale between.
- **Target CPU utilization** that Kubernetes should aim to maintain.

For example, we could tell Kubernetes to maintain between **2 and 5 Pods**, aiming for an average CPU utilization of **50%**.

For CPU-based autoscaling to work, Kubernetes needs a way to monitor how much CPU our Pods are using. **Metrics Server** is an additional component that we can install in our Kubernetes cluster to collect CPU and memory usage information from our Nodes and Pods. The Horizontal Pod Autoscaler uses these metrics to decide when to increase or decrease the number of replicas.

---

# Understanding Horizontal Pod Autoscaling

A ReplicaSet helps maintain a specific number of Pods, but that number doesn't necessarily need to remain fixed.

For example, our application might only need two Pods during periods of low activity, but require additional Pods when demand increases.

![[kubernetes-horizontal-pod-autoscaling-step-by-step-1-diagram.png]]

With the help of **Metrics Server**, an additional component we can install in Kubernetes, we can collect CPU usage information from the kubelets running on our Nodes. The **Horizontal Pod Autoscaler** then uses these metrics to calculate how many replicas are needed to reach our desired CPU utilization target.

A **Horizontal Pod Autoscaler (HPA)** is a Kubernetes resource that defines the rules for automatically scaling a workload, such as a Deployment. These rules include the minimum and maximum number of replicas and the target CPU utilization.

The **HPA Controller** is responsible for following these rules. It monitors resource metrics, calculates the desired number of replicas, and updates the Deployment through the API Server when scaling is needed.

![[kubernetes-horizontal-pod-autoscaling-step-by-step-2-diagram.png]]

1. When the HPA Controller updates the Deployment's desired replicas from **3 to 5**, it triggers a chain reaction. 
2. The **Deployment Controller** notices the change and updates the associated ReplicaSet's desired replica count to 5. 
3. The **ReplicaSet Controller** then compares this desired number with the 3 existing Pods and determines that **2 additional Pods** need to be created. 

All these changes happen through the **API Server**, rather than through direct communication between the controllers.


Lastly, the **ReplicaSet Controller** creates 2 new Pod objects through the API Server. Meanwhile, the **Scheduler** watches for unscheduled Pods and notices the 2 newly created Pods. It then assigns them to suitable Nodes through the API Server. Once they've been assigned to a Node (in our case, Node 1), the **kubelet** on that Node uses the **container runtime** to start their containers.

![[kubernetes-horizontal-pod-autoscaling-step-by-step-3-diagram.png]]

In short, **Horizontal Pod Autoscaling (HPA)** allows Kubernetes to automatically add or remove Pods based on resource usage, such as CPU utilization. We define the scaling rules in our HPA configuration, and the **HPA Controller** uses these rules to adjust the Deployment's desired replicas. From there, Kubernetes takes care of creating or removing Pods as needed, helping our application handle changing demand without manual intervention.

> [!NOTE] Horizontal vs Vertical Scaling
> **Horizontal scaling** means increasing or decreasing the number of Pods.
>
> **Vertical scaling** means changing the resources available to individual Pods, such as CPU or memory.

---

# Preparing Our Application

We'll continue using our existing `app-one` application from the previous exercises.

![[kubernetes-practice-02-dockerfile-directory-3-hierarchy.png|247]]

Before configuring autoscaling, let's check our Deployment and Pods:

```bash
kubectl get deployments
kubectl get pods
```

We also need a way for Kubernetes to collect resource metrics. As previously mentioned, a common solution is **Metrics Server**, which provides CPU and memory metrics that the Horizontal Pod Autoscaler can use. It's important to note that Metrics Server is an **optional add-on** and may not be installed by default in our Kubernetes cluster.

We can check whether resource metrics are available using:

```bash
kubectl top pods
```

If this command returns CPU and memory usage, our metrics pipeline is working.

If `kubectl top pods` reports that the Metrics API is unavailable, don't worry! 
We'll cover how to install and configure Metrics Server in the upcoming sections below.

> [!IMPORTANT] Metrics Server
> Local Kubernetes clusters created with `kind` don't necessarily have Metrics Server installed.
>
> If `kubectl top pods` reports that the Metrics API is unavailable, we'll need to install and configure Metrics Server before CPU-based autoscaling can work.

---

# Creating a Horizontal Pod Autoscaler

Instead of manually adding or removing Pods whenever traffic changes, wouldn't it be useful if Kubernetes could automatically adjust the number of replicas for us?

We'll use a **declarative approach** by creating an `hpa.yaml` file that defines which Deployment to scale, the minimum and maximum number of replicas, and the target CPU utilization Kubernetes should aim to maintain.

Inside our `app-one` directory, create a new file called `hpa.yaml`.

![[kubernetes-hpa-horizontal-pod-autoscaler-architecture-new-file.png|337]]

Add the following configuration:

``` yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler

metadata:
  name: app-one-hpa

spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: app-one

  minReplicas: 2
  maxReplicas: 5

  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 50
```

> [!TIP]- Kubernetes Resources help
> Remember that we can always use `kubectl explain` to explore Kubernetes resources and their available configuration fields.
> 
> For example:
> 
> ```
> kubectl explain hpa
> ```
> 
> We can even investigate specific fields, such as:
> 
> ```
> kubectl explain hpa.spec.metrics
> ```
> 
> This is particularly useful when writing YAML configurations, since we don't have to memorize every available field!

Let's break down the important parts within `hpa.yaml`:

|Field|Description|
|---|---|
|`scaleTargetRef`|Identifies the Deployment that our autoscaler should manage.|
|`minReplicas`|The minimum number of Pods we want running.|
|`maxReplicas`|The maximum number of Pods Kubernetes can scale to.|
|`metrics`|Defines which resource metrics Kubernetes should monitor.|
|`averageUtilization`|Our target CPU utilization, expressed as a percentage of the requested CPU resources.|
Now that we understand the configuration, let's visualize how our Horizontal Pod Autoscaler works together with the Deployment and ReplicaSet.

Remember that **HPA doesn't create or remove Pods directly**. Instead, it monitors CPU utilization and adjusts the desired number of replicas in our Deployment.

The diagram below illustrates how these resources work together when our application needs to scale.

![[kubernetes-hpa-relation-to-deployment-replicaset-diagram.png]]
*Diagram is simplified to showcase workflow*

The **Horizontal Pod Autoscaler (HPA)** monitors resource utilization and adjusts the Deployment's desired replica count, while the **Deployment and ReplicaSet** work together to ensure the requested number of Pods exists.

Now that we've defined our autoscaler, let's apply it to our cluster:

``` shell
kubectl apply -f app-one/hpa.yaml
```

Kubernetes will create our Horizontal Pod Autoscaler and begin evaluating the available CPU metrics to determine how many replicas our application needs.

**We've now created our first autoscaler declaratively!**

> [!TIP]- Help Viewing Our Kubernetes Resources
> We can use `kubectl get all` to view common resources in our current namespace, including Pods, Deployments, ReplicaSets, and Services.
>
> ```bash
> kubectl get all
> ```
>
> However, despite its name, this command doesn't display *every* resource type. To view our Horizontal Pod Autoscalers, we use:
>
> ```bash
> kubectl get hpa
> ```
>
> This lets us check our HPA's CPU target, current utilization, and replica count.

---

# Inspecting Our Autoscaler

Now that we've created our autoscaler, let's inspect it:

```bash
kubectl get hpa
```

We should see information about our autoscaler, including its CPU target and replica limits.

![[kubernetes-get-hpa-unknown-cpu-results-terminal.png]]

Our HPA exists, and Kubernetes knows which Deployment it should manage. However, instead of showing the current CPU utilization, it displays `<unknown>`.

**Why is that?**
Although Kubernetes includes the HPA controller, it doesn't necessarily include the component responsible for providing CPU and memory measurements.

For this, we need something called **Metrics Server**.

---
### What Is Metrics Server?

Metrics Server is an additional Kubernetes component that collects CPU and memory usage information from the **kubelet** running on each Node.

Remember how the kubelet manages containers and reports information about the Pods running on its Node?

Metrics Server retrieves resource usage measurements from those kubelets and makes them available through the Kubernetes **Metrics API** (`metrics.k8s.io`).

Our HPA controller can then use these measurements to determine whether our application needs more or fewer replicas.

> [!NOTE]- Why Isn't Metrics Server Included by Default?
> Metrics Server is maintained as a separate Kubernetes component, allowing clusters to install and configure it according to their needs.
>
> Some Kubernetes distributions include it automatically, while others, such as our local **kind** cluster, do not.
>
> We can still create an HPA without Metrics Server, but CPU-based autoscaling won't function until Kubernetes can retrieve the required metrics.

---
### Where Does Metrics Server Run?

Metrics Server runs inside our Kubernetes cluster as a Deployment in the familiar `kube-system` namespace, alongside other components that support the cluster, and exposes CPU and memory metrics through a Service and the Kubernetes Metrics API.

We can inspect these resources using:

```bash
kubectl get all -n kube-system
```

---
### Installing Metrics Server

Since we're using kind, we need to install Metrics Server ourselves.
We can use the official installation manifest provided by: [Kubernetes Metrics Server project](https://github.com/kubernetes-sigs/metrics-server#installation)

> [!IMPORTANT] Compatibility
> Check your Kubernetes version with `kubectl version` and compare it with the [Metrics Server compatibility matrix](https://github.com/kubernetes-sigs/metrics-server#compatibility-matrix) before installing.
> 
> ![[metrics-compatibility-matrix-kubectl-comparison.png]]
> Check your version with `kubectl version`

As of writing this, 14:th of October 2026, we'll be going with `version 0.9.x` which will be applied automatically when using the following command:

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

Notice that we're using `kubectl apply -f` again!

Previously, we used it to create our own Deployments, Services, and HPA. This time, we're applying a YAML manifest provided by the Metrics Server project.

Kubernetes creates the resources defined in that manifest, including the Metrics Server Deployment in `kube-system`.

> [!WARNING]- Metrics Server Is Not a Monitoring Solution
> Metrics Server is designed specifically to provide CPU and memory metrics for Kubernetes autoscaling, such as HPA.
>
> It should **not** be used for long-term monitoring or forwarding metrics to monitoring tools. For those purposes, metrics should be collected directly from the kubelet's `/metrics/resource` endpoint or through a dedicated monitoring solution.

---

## Verifying the Installation

First, let's check whether our Metrics Server Deployment is ready:

```bash
kubectl get deployment metrics-server -n kube-system
```

We might notice that it reports `0/1` Ready, meaning the Pod hasn't passed its readiness checks. Let's investigate its logs:

```bash
kubectl logs deployment/metrics-server -n kube-system
```

Among the messages, we might find:

```text
Failed to scrape node
tls: failed to verify certificate:
x509: cannot validate certificate for 172.18.0.3
because it doesn't contain any IP SANs
```

---

### Understanding the Problem

![[undraw_question-answered_ezyn.svg|350]]

Metrics Server collects CPU and memory usage by communicating with the **kubelet** on each Node through HTTPS. However, HTTPS requires verifying the server's TLS certificate.

In our local kind cluster, Metrics Server connects to each Node to collect CPU and memory usage.

However, the Nodes use security certificates that don't match the IP addresses Metrics Server connects to. Because of this, Metrics Server considers the connections unsafe and refuses to collect the metrics.

Because Metrics Server connects using that IP address, certificate verification fails, preventing it from collecting metrics.

We might also see:

```text
Failed probe
probe="metric-storage-ready"
err="no metrics to serve"
```

This explains why the Deployment isn't ready. Metrics Server hasn't collected any metrics to serve.

---

### Fixing the Problem

For our local kind cluster, we can tell Metrics Server to skip kubelet certificate verification by adding `--kubelet-insecure-tls` to its container arguments.

Open the Deployment:

```bash
kubectl edit deployment metrics-server -n kube-system
```

Find the container's `args` , enter `EDIT MODE` by pressing `i` then add:

```yaml
- --kubelet-insecure-tls
```

![[kubernetes-edit-deployment-metrics-server-results-terminal.png]]

Once done, you can leave by pressing `ESC` and then by typing `:wq`.

Keep the existing arguments unchanged, then save and close the editor. Kubernetes will automatically roll out a new Pod with our updated configuration.

> [!WARNING] Local development only
> This argument disables kubelet TLS certificate verification. In production, we should use properly configured and trusted certificates instead.

---

### Verifying The Fix

Let's check whether Metrics Server is ready:

```bash
kubectl get deployment metrics-server -n kube-system
```

Once it reports `1/1` Ready, we can verify that metrics are available:

```bash
kubectl top nodes
kubectl top pods
```

If these commands display CPU and memory usage, Metrics Server is working!

![[kubernetes-kubectl-top-nodes-metrics-results-terminal.png]]

Finally, let's check our HPA again:

```bash
kubectl get hpa
```

![[kubernetes-kubectl-get-hpa-unknown-still-results-terminal.png]]

**..hang on, `<unknown>/50%` still?**
It appears that the TARGETS column for our metrics still display the value `unknown`. 

Let's try debugging with:

``` shell
kubectl logs deployment/metrics-server -n kube-system
```

``` text
I1014 17:17:27.909261       1 serving.go:405] Generated self-signed cert (/tmp/apiserver.crt, /tmp/apiserver.key)

I1014 17:17:28.034310       1 handler.go:304] Adding GroupVersion metrics.k8s.io v1beta1 to ResourceManager

I1014 17:17:28.141593       1 requestheader_controller.go:180] Starting RequestHeaderAuthRequestController

I1014 17:17:28.141627       1 shared_informer.go:402] "Waiting for caches to sync"

I1014 17:17:28.141627       1 configmap_cafile_content.go:205] "Starting controller" name="client-ca::kube-system::extension-apiserver-authentication::client-ca-file"

I1014 17:17:28.141649       1 shared_informer.go:402] "Waiting for caches to sync"

I1014 17:17:28.141663       1 configmap_cafile_content.go:205] "Starting controller" name="client-ca::kube-system::extension-apiserver-authentication::requestheader-client-ca-file"

I1014 17:17:28.141679       1 shared_informer.go:402] "Waiting for caches to sync"

I1014 17:17:28.141931       1 dynamic_serving_content.go:135] "Starting controller" name="serving-cert::/tmp/apiserver.crt::/tmp/apiserver.key"

I1014 17:17:28.142271       1 secure_serving.go:214] Serving securely on [::]:10250

I1014 17:17:28.142313       1 tlsconfig.go:243] "Starting DynamicServingCertificateController"

I1014 17:17:28.242241       1 shared_informer.go:409] "Caches are synced"

I1014 17:17:28.242263       1 shared_informer.go:409] "Caches are synced"

I1014 17:17:28.242303       1 shared_informer.go:409] "Caches are synced"
```

so far so good, nothing out of the ordinary.. 

``` shell
kubectl get events -A
```

let's look for the following status: `Warning`.
Notice anything? 

``` text

default       9m32s       Warning   FailedGetResourceMetric   horizontalpodautoscaler/app-one-hpa    failed to get cpu utilization: missing request for cpu in container app-one of Pod app-one-74d65c9f59-k26sk

default       4m32s       Warning   FailedGetResourceMetric   horizontalpodautoscaler/app-one-hpa    failed to get cpu utilization: missing request for cpu in container app-one of Pod app-one-74d65c9f59-gftqk
```

HPA still cannot calculate CPU utilization because our `app-one` containers don't have CPU requests configured.

---

### Configuring CPU Requests

Since our HPA targets **50% CPU utilization**, we first need to define how much CPU each container requests. Kubernetes uses these requests as a reference when calculating CPU utilization.

Update the `app-one/deployment.yaml` to include CPU and memory requests.

```yaml
apiVersion: apps/v1 # Kubernetes API for Deployments
kind: Deployment

metadata:
  name: app-one # Name of the Deployment

spec:
  replicas: 3

  selector:
    matchLabels:
      app: app-one

  template:
    metadata:
      labels:
        app: app-one

    spec:
      containers:
        - name: app-one
          image: my-name/app-one:1.0
          ports:
            - containerPort: 5000
          resources: # NEW
            requests:
              cpu: 100m
              memory: 64Mi
```

> [!IMPORTANT]- Why Are CPU Requests Needed?  
> The HPA needs a CPU request to calculate utilization as a percentage of that value. Without it, CPU-based autoscaling won't work.
> 
> Kubernetes doesn't set CPU requests by default because applications have different resource needs, so we must configure them ourselves.

We've added two resource requests:

- **`cpu: 100m`** means our container requests 100 millicores, or **10% of one CPU core**. We chose this as a simple starting point for our small Flask application. With our HPA target of 50%, Kubernetes will aim for an average CPU usage of `50m` per Pod.

- **`memory: 64Mi`** means our container requests 64 mebibytes of memory. Earlier, `kubectl top pods` showed that our application used approximately `22Mi`, so we've chosen `64Mi` as a reasonable starting point with some extra room. 

> [!NOTE]- MiB vs MB  
> **MiB (mebibytes)** and **MB (megabytes)** both measure memory, but use different calculations.
> 
> - **1 MB** = 1,000,000 bytes.
> - **1 MiB** = 1,048,576 bytes.
> 
> In Kubernetes, `64Mi` means **64 MiB of memory**, approximately **67 MB**.

These are starting values for our experiment, not universal recommendations. In real applications, we should measure resource usage under realistic workloads before deciding what to request.

> [!NOTE] Requests aren't limits
> A resource request tells Kubernetes how much CPU or memory to account for when scheduling a Pod. It doesn't prevent the container from using more. We can configure limits separately if needed.

---

### Understanding Resource Requests (theory)

By adding `resources.requests`, we're telling Kubernetes how much CPU and memory each container needs when scheduling its Pod.

Since our Deployment has `replicas: 3`, each Pod will have its own resource requests:

| Pod | CPU requested |
|---|---|
| app-one Pod 1 | 100m |
| app-one Pod 2 | 100m |
| app-one Pod 3 | 100m |
| **Total** | **300m** |

> [!IMPORTANT] Requests are not limits!
> Requesting `100m` CPU doesn't mean a Pod can only use `100m`. It can use more CPU if resources are available and no CPU limit prevents it. Kubernetes uses requests to help decide which Node should run each Pod.

Our HPA targets **50% of the requested CPU**, meaning it aims for an average CPU usage of `50m` per Pod.

![[kubernetes-hpa-cpu-utilization-showcase-1-diagram.png]]

This means that the HPA's target average CPU utilization is **50% of the CPU requested in our Deployment**. Since we've configured a CPU request of `100m`, our target is `50m`.

If the average CPU usage exceeds this target, for example, reaching `100m`, the **HPA Controller** calculates how many additional replicas are needed and may scale up to bring the average CPU utilization closer to our target of 50%.

![[kubernetes-hpa-cpu-utilization-showcase-2-diagram.png]]

In this case, the **HPA Controller** calculates how many additional replicas are needed to bring the average CPU utilization closer to our target of 50%, increasing the number of replicas from **3 to 6**.

![[kubernetes-hpa-cpu-utilization-showcase-3-diagram.png]]

> [!TIP] Checking Node CPU Capacity  
> We can check the total and allocatable CPU capacity of our Nodes using:
> 
> ``` shell
> kubectl get nodes -o custom-columns=NAME:.metadata.name,CPU:.status.capacity.cpu,ALLOCATABLE:.status.allocatable.cpu
> ```
> 
> **CPU** shows the Node's total CPU capacity, while **ALLOCATABLE** shows how much CPU is available for Pods to be scheduled against after reserving resources for system components.

---

### Applying Our Changes

Now let's apply our updated Deployment:

```bash
kubectl apply -f deployment.yaml
```

Since we've changed the Pod template, Kubernetes will roll out updated Pods with our resource requests.

Once they're running, let's check our HPA again:

```bash
kubectl get hpa
```

Instead of `cpu: <unknown>/50%`, we should eventually see an actual CPU utilization percentage.

Our HPA now has both the CPU measurements from Metrics Server and the requested CPU values needed to calculate utilization!

---

# Watching The Pods Scale

Remember how we previously used `--watch` to observe changes in our Kubernetes cluster?
Let's use the same approach here.

Open a new terminal and run:

```bash
kubectl get pods -w
```

In another terminal, watch our Horizontal Pod Autoscaler:

```bash
kubectl get hpa app-one -w
```

This allows us to observe both the autoscaler's reported state and changes to our Pods.

As resource usage changes, the autoscaler may adjust the Deployment's desired replica count. The Deployment then manages the corresponding Pods through its ReplicaSet.

> [!NOTE] Autoscaling Takes Time
> HPA doesn't create a new Pod immediately after every CPU spike. It periodically evaluates metrics and applies scaling behavior designed to avoid unnecessary fluctuations.
>
> Our simple application may not generate enough CPU usage to trigger scaling on its own. We'll need a suitable workload if we want to demonstrate scaling under increased demand.

---

# Managing Our Autoscaler

We can also manage our Horizontal Pod Autoscaler like other Kubernetes resources.

To inspect its YAML configuration:

```bash
kubectl get hpa app-one-hpa -o yaml
```

This is useful because it shows us how Kubernetes represents the autoscaler as a resource.

We can also observe the HPA's current status, including information about its scaling conditions and when those conditions last changed.

![[kubernetes-get-hpa-yaml-results-terminal.png]]

This is particularly useful when troubleshooting the HPA or understanding why Kubernetes isn't scaling the application as expected.

---

# How HPA Handles Multiple Containers (theory)

Each Pod contains two containers (frontend and backend), each requesting `100m` CPU. The HPA Controller calculates CPU utilization for each Pod by combining its containers' CPU usage, then calculates the average across all Pods belonging to the Deployment.

![[kubernetes-horizontal-pod-autoscaling-containers-1-diagram.png]]

In this example, Pod 1 uses 25% and Pod 2 uses 35%, resulting in an average of **30%**. Since this is below our target of 50%, no scaling is needed.


As traffic increases, Pod 1 reaches 70% CPU utilization while Pod 2 remains at 30%. However, the HPA considers the **average across both Pods**, which is exactly 50%.

![[kubernetes-horizontal-pod-autoscaling-containers-2-diagram.png]]

This means that high CPU usage in one particular container or Pod doesn't necessarily trigger scaling. Since the overall average matches our target, the HPA Controller keeps the Deployment at **2 replicas**.


As CPU usage increases further, Pod 1 reaches 70% and Pod 2 reaches 50%, resulting in an average of **60%**. This exceeds our 50% target and falls outside the default 10% tolerance.

![[kubernetes-horizontal-pod-autoscaling-containers-3-diagram.png]]

The HPA Controller calculates the desired number of replicas using `ceil(2 × 60 / 50) = 3`. Since HPA scales **horizontally**, it increases the number of Pods rather than increasing their CPU resources.

The HPA Controller therefore requests an increase from **2 to 3 replicas** through the Kubernetes API Server, reaching our configured `maxReplicas: 3`. This is the maximum allowed, not a number the HPA always tries to reach.

---

# What's Next?

Now that we've explored how Kubernetes scales our applications based on resource usage, we'll move on to **Rolling Updates**.

But first, test your knowledge: [[Infrastructure/Kubernetes/module-03/Kubernetes - Knowledge Check 05]]