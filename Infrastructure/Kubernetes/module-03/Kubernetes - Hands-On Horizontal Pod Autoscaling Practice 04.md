---
icon: LiTestTubeDiagonal
---
# Overview

![[lab-image.jpg]]

Previously, we created an HPA for `app-one`. Now you'll create one for `app-two`, using Kubernetes' built-in documentation to discover the YAML fields yourself.

---

# 1. Preparing Our Application

Before creating an HPA, locate the `app-two` Deployment and inspect its **replica count, container image, and CPU requests**.

![[kubernetes-cluster-project-directory-files-hierarchy-diagram.png|388]]
*excluded hpa.yaml in this image*

> [!TIP]- Stuck?  
> Use `kubectl get` to find resources and `kubectl describe` to inspect them.

> [!SUCCESS]- Answer
> 
> ```
> kubectl get deployments
> kubectl describe deployment app-two
> ```
> 
> To inspect its YAML:
> 
> ```
> kubectl get deployment app-two -o yaml
> ```

CPU-based autoscaling requires CPU requests. If they're missing, we'll add them next.

---

# 2. Configuring CPU Requests

Open `app-two/deployment.yaml` and configure the container to request `100m` **CPU and** `64Mi` **memory**.

Remember that requests belong to individual containers within the Pod template.

``` shell
 kubectl explain deployment.spec.template.spec.containers.resources
```

> [!SUCCESS]- Answer  
> Add the `resources` section to your existing container:
> 
> ```
> resources:
>   requests:
>     cpu: 100m
>     memory: 64Mi
> ```

Apply your updated Deployment.

> [!SUCCESS]- Answer  
> From the `app-two` directory:
> 
> ```
> kubectl apply -f deployment.yaml
> ```

---

# 3. Creating Our HPA Configuration

Inside `app-two`, create a file named `hpa.yaml`. Your first task is to identify the **API version, resource kind, and metadata** needed for an HPA.

![[kubernetes-hpa-directory-hierarchy-diagram.png|299]]

Use Kubernetes' built-in documentation:

```
kubectl explain hpa
```

Look for `GROUP`, `KIND`, and `VERSION` & `metadata`.

> [!SUCCESS]- Answer
> 
> ```
> apiVersion: autoscaling/v2
> kind: HorizontalPodAutoscaler
> 
> metadata:
>   name: app-two-hpa
> ```

---

# 4. Choosing Which Deployment to Scale

Our HPA needs to know which Deployment to manage. Find the field that identifies the resource being scaled.

Start with:

```
kubectl explain hpa.spec
```

Look for the required field that references another Kubernetes resource.

> [!TIP]- Need More Help?  
> Investigate individual fields using:
> 
> ```
> kubectl explain hpa.spec.<field>
> ```

> [!SUCCESS]- Answer
> 
> ```
> spec:
>   scaleTargetRef:
>     apiVersion: apps/v1
>     kind: Deployment
>     name: app-two
> ```

---

# 5. Setting Our Replica Limits

Configure the HPA to maintain **at least 3 and at most 6 replicas** of `app-two`.

Use `kubectl explain hpa.spec` to find the fields responsible for these limits, then add them alongside `scaleTargetRef`.

> [!TIP]- Need More Help?
> 
> ```
> kubectl explain hpa.spec.minReplicas
> kubectl explain hpa.spec.maxReplicas
> ```

> [!SUCCESS]- Answer
> 
> ```
> spec:
>   minReplicas: 3
>   maxReplicas: 6
> ```

---

# 6. Configuring CPU Utilization

Our HPA now has replica limits, but it still needs a metric to determine when to scale.

Configure **50% average CPU utilization** as its target. This requires several nested YAML fields, so use Kubernetes' documentation to discover their structure.

``` shell
kubectl explain hpa.spec.metrics
```

Look for `-required-` and `resource`. 

> [!TIP]- Follow the Fields
> 
> ```
> kubectl explain hpa.spec.metrics.resource
> kubectl explain hpa.spec.metrics.resource.target.averageUtilization
> ```

> [!SUCCESS]- Answer
> 
> ```
> metrics:
>   - type: Resource
>     resource:
>       name: cpu
>       target:
>         type: Utilization
>         averageUtilization: 50
> ```
> 
> The HPA aims for 50% average CPU utilization relative to the Pods' CPU requests.

---

# 7. Putting Everything Together

Review your `hpa.yaml`. 
It should target `app-two`, maintain **3–6 replicas**, and aim for **50% CPU utilization**.

Check your indentation and compare your configuration with the completed example.

> [!SUCCESS]- Complete Configuration
> 
> ```
> apiVersion: autoscaling/v2
> kind: HorizontalPodAutoscaler
> 
> metadata:
>   name: app-two-hpa
> 
> spec:
>   scaleTargetRef:
>     apiVersion: apps/v1
>     kind: Deployment
>     name: app-two
> 
>   minReplicas: 3
>   maxReplicas: 6
> 
>   metrics:
>     - type: Resource
>       resource:
>         name: cpu
>         target:
>           type: Utilization
>           averageUtilization: 50
> ```

---

# 8. Applying Our Autoscaler

Apply your `hpa.yaml` to the cluster, then verify that `app-two-hpa` exists.

You should now have two HPAs if you kept `app-one-hpa` from the previous lesson.

> [!SUCCESS]- Answer  
> From the `app-two` directory:
> 
> ```
> kubectl apply -f hpa.yaml
> kubectl get hpa
> ```

---

# 9. Verifying Our Autoscaler

Inspect `app-two-hpa` and confirm its **target Deployment, replica limits, CPU target, and current utilization**.

If CPU utilization shows `<unknown>`, remember the problems we encountered with Metrics Server and missing CPU requests.

> [!SUCCESS]- Answer
> 
> ```
> kubectl describe hpa app-two-hpa
> ```
> 
> Verify that it targets `app-two`, allows 3–6 replicas, and aims for 50% CPU utilization.

> [!IMPORTANT] Understanding the HPA Output  
> The output shows that our HPA is working correctly. Let's break down what Kubernetes is telling us.
> 
> - **CPU:** `1% (1m) / 50%`  
>     Our Pods are using an average of `1m` CPU, which is 1% of the `100m` CPU requested per Pod. We want to maintain an average of 50%.
> - **Deployment pods:** `3 current / 3 desired`  
>     We currently have 3 Pods, and the HPA has decided that 3 is enough.
> - **ScalingActive:** `True`  
>     The HPA can successfully read CPU measurements and calculate the required number of Pods.
> 
> **Why are there still 3 Pods if CPU usage is only 1%?**
> 
> Because we configured `minReplicas: 3`. 
> Even when CPU usage is very low, Kubernetes must keep at least 3 Pods running.

---

# What's Next?

Next, we'll explore **Rolling Updates**, which allow Kubernetes to gradually replace Pods when deploying new application versions.

Continue on: [[Infrastructure/Kubernetes/module-03/Kubernetes - Rolling Updates]]