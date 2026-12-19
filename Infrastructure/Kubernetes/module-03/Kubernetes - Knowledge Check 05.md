---
icon: ☑
---
# Knowledge Check

![[quiz-test-img.jpg|361]]

Test your understanding of how the following work together: 
* CPU requests, 
* Node capacity, 
* Metrics Server, 
* Horizontal Pod Autoscaling (HPA).

Focus on what each setting actually does, how Kubernetes measures CPU usage, and how HPA decides whether our application needs more Pods.

---

### 1. Understanding CPU Requests

Our `app-one` Deployment has the following configuration:

```yaml
spec:
  replicas: 3

  template:
    spec:
      containers:
        - name: app-one
          resources:
            requests:
              cpu: 100m
              memory: 64Mi
```

Each Pod contains one application container. 
How much CPU does Kubernetes account for when scheduling all three Pods?

- [ ] 100m CPU
- [ ] 300m CPU
- [ ] 8000m CPU
- [ ] 3000m CPU

---

### 2. CPU Requests vs. Node Capacity

One of our worker Nodes has **8 CPU cores (8000m)**.

Our Deployment runs 3 Pods, each requesting `100m` CPU. Assume all three Pods are scheduled on this Node.

What percentage of the Node's CPU capacity do these Pods request together?

- [ ] 1.25%
- [ ] 3.75%
- [ ] 10%
- [ ] 30%

---

### 3. Understanding HPA Utilization

Our Deployment requests `100m` CPU per Pod, and our HPA is configured with:

```yaml
averageUtilization: 50
```

What is HPA using this setting for?

- [ ] Limiting each Pod to 50m CPU.
- [ ] Reserving 50% of the Node's CPU capacity.
- [ ] Comparing actual CPU usage against a 50% target to decide whether to scale our Pods.
- [ ] Reducing each Pod's CPU request from 100m to 50m.

---

### 4. Responding to Increased CPU Usage

Our Deployment runs **3 Pods**, each requesting `100m` CPU.

Our HPA targets **50% CPU utilization**, but Metrics Server reports that all three Pods are currently using `80m` CPU each.

What may HPA do if this higher usage continues?

- [ ] Reduce each Pod's CPU request to 50m.
- [ ] Increase the number of Pods to help distribute the workload.
- [ ] Increase the CPU capacity of our worker Nodes.
- [ ] Stop the Pods from using more than 50m CPU.

---

### 5. Troubleshooting HPA

Our HPA targets 50% CPU utilization, but running `kubectl get hpa` shows:

```text
NAME          TARGETS
app-one-hpa   cpu: <unknown>/50%
```

We check Kubernetes Events and discover:

```text
FailedGetResourceMetric:
missing request for cpu in container app-one
```

What should we do?

- [ ] Increase the Node's CPU capacity.
- [ ] Change `averageUtilization` from 50 to 100.
- [ ] Add `resources.requests.cpu` to our Deployment's container configuration.
- [ ] Increase the Deployment from 3 to 6 replicas.

---

### 6. Why Do We Request CPU?

Our Deployment contains:

```yaml
resources:
  requests:
    cpu: 100m
```

What are we telling Kubernetes?

- [ ] Our container must constantly use 100m CPU.
- [ ] Account for 100m CPU when finding a suitable Node for our Pod.
- [ ] Our container can never use more than 100m CPU.
- [ ] Create another Pod whenever CPU usage reaches 100m.

---

### 7. Understanding CPU Requests

**True or False?** 
A container requesting `100m` CPU can still use `200m` CPU if resources are available and no CPU limit prevents it.

- [ ] True
- [ ] False

---

### 8. Why Does HPA Need CPU Requests?

Our Deployment requests `100m` CPU per Pod, while our HPA specifies:

```yaml
averageUtilization: 50
```

**Select TWO correct statements.**

- [ ] `100m` defines the maximum CPU our container can use.
- [ ] `100m` helps Kubernetes schedule our Pod and gives HPA a reference for calculating CPU utilization.
- [ ] `50` tells HPA what average CPU utilization it should aim for when deciding how many Pods to run.
- [ ] `50` tells Kubernetes to reserve 50 CPU cores for our Deployment.

---

### 9. Understanding the HPA Target

**True or False?** 
Setting `averageUtilization: 50` means HPA immediately creates another Pod whenever one container reaches 50% CPU utilization.

- [ ] True
- [ ] False

---

### 10. Changing the CPU Request

Our application is currently using **50m CPU per Pod**, measured by Metrics Server.

Our Deployment requests:

```yaml
resources:
  requests:
    cpu: 100m
```

This means HPA calculates that each Pod is using **50% of its requested CPU**.

Now suppose we change the CPU request to `200m`, but our application continues using exactly `50m`.

We're calculating how much CPU the application uses **compared with what it requests**, not how much of the Node's CPU it uses.

**What CPU utilization percentage will HPA calculate now?**

- [ ] 100%
- [ ] 50%
- [ ] 25%
- [ ] 10%

---

### 11. Understanding CPU Requests and HPA

Our worker Node has **8 CPU cores (8000m)**.

Our Deployment runs **3 Pods**, each requesting:

```yaml
resources:
  requests:
    cpu: 100m
```

Our HPA targets:

```yaml
averageUtilization: 50
```

Metrics Server reports that each Pod is actually using `80m` CPU.

What do these values mean, and how might HPA respond?

- [ ] Kubernetes reduces each Pod's CPU request from 100m to 50m.
- [ ] Kubernetes limits each Pod to 50m CPU because HPA targets 50%.
- [ ] HPA sees that average CPU usage is above its target and may increase the number of Pods.
- [ ] HPA increases each Pod's CPU request from 100m to 200m.

---

### 12. What Does HPA Actually Change?

**True or False?** 
When HPA detects that our Pods are using more CPU than its target, it can increase the number of Pods without changing the CPU request configured for each container.

- [ ] True
- [ ] False

---

**See how you did below.**

> [!SUCCESS]- Quiz Answers
>
> ### 1. Understanding CPU Requests
>
> - [ ] 100m CPU
> - [x] 300m CPU
> - [ ] 8000m CPU
> - [ ] 3000m CPU
>
> Each Pod requests `100m` CPU, and we have 3 Pods.
>
> `3 × 100m = 300m`
>
> Kubernetes accounts for **300m CPU in total** when scheduling these Pods.
>
> ---
>
> ### 2. CPU Requests vs. Node Capacity
>
> - [ ] 1.25%
> - [x] 3.75%
> - [ ] 10%
> - [ ] 30%
>
> Our Pods request `300m` CPU together, and our Node has `8000m`.
>
> `300 ÷ 8000 × 100 = 3.75%`
>
> That's **3.75% of the Node's CPU capacity** accounted for by these requests.
>
> ---
>
> ### 3. Understanding HPA Utilization
>
> - [ ] Limiting each Pod to 50m CPU.
> - [ ] Reserving 50% of the Node's CPU capacity.
> - [x] Comparing actual CPU usage against a 50% target to decide whether to scale our Pods.
> - [ ] Reducing each Pod's CPU request from 100m to 50m.
>
> HPA compares **actual CPU usage** with **requested CPU**.
>
> The `50` is a target percentage that helps HPA decide how many Pods we need. It doesn't reduce CPU requests or impose a CPU limit.
>
> ---
>
> ### 4. Responding to Increased CPU Usage
>
> - [ ] Reduce each Pod's CPU request to 50m.
> - [x] Increase the number of Pods to help distribute the workload.
> - [ ] Increase the CPU capacity of our worker Nodes.
> - [ ] Stop the Pods from using more than 50m CPU.
>
> Each Pod uses `80m` out of its requested `100m`, giving us **80% utilization**.
>
> That's above our 50% target, so HPA may create more Pods to share the workload.
>
> ---
>
> ### 5. Troubleshooting HPA
>
> - [ ] Increase the Node's CPU capacity.
> - [ ] Change `averageUtilization` from 50 to 100.
> - [x] Add `resources.requests.cpu` to our Deployment's container configuration.
> - [ ] Increase the Deployment from 3 to 6 replicas.
>
> HPA needs a CPU request to calculate percentage-based utilization.
>
> Adding `resources.requests.cpu` gives HPA the reference value it needs.
>
> ---
>
> ### 6. Why Do We Request CPU?
>
> - [ ] Our container must constantly use 100m CPU.
> - [x] Account for 100m CPU when finding a suitable Node for our Pod.
> - [ ] Our container can never use more than 100m CPU.
> - [ ] Create another Pod whenever CPU usage reaches 100m.
>
> A CPU request tells Kubernetes how much CPU to **account for when scheduling** a Pod.
>
> It isn't a fixed allocation or a maximum limit.
>
> ---
>
> ### 7. Understanding CPU Requests
>
> - [x] True
> - [ ] False
>
> **CPU requests aren't CPU limits.**
>
> A container requesting `100m` can use `200m` if resources are available and no CPU limit prevents it.
>
> ---
>
> ### 8. Why Does HPA Need CPU Requests?
>
> - [ ] `100m` defines the maximum CPU our container can use.
> - [x] `100m` helps Kubernetes schedule our Pod and gives HPA a reference for calculating CPU utilization.
> - [x] `50` tells HPA what average CPU utilization it should aim for when deciding how many Pods to run.
> - [ ] `50` tells Kubernetes to reserve 50 CPU cores for our Deployment.
>
> **The Deployment's CPU request** helps with scheduling and calculating utilization.
>
> **The HPA's 50% target** helps decide whether to increase or decrease the number of Pods.
>
> ---
>
> ### 9. Understanding the HPA Target
>
> - [ ] True
> - [x] False
>
> HPA looks at **average CPU utilization across the Pods**, not just one container.
>
> It also avoids reacting immediately to every small change in CPU usage.
>
> ---
>
> ### 10. Changing the CPU Request
>
> - [ ] 100%
> - [ ] 50%
> - [x] 25%
> - [ ] 10%
>
> Our application still uses `50m` CPU, but we've increased its request to `200m`.
>
> `50m ÷ 200m × 100 = 25%`
>
> **Actual CPU usage hasn't changed.** HPA simply compares it against a larger requested amount, resulting in a smaller percentage.
>
> ---
>
> ### 11. Understanding CPU Requests and HPA
>
> - [ ] Kubernetes reduces each Pod's CPU request from 100m to 50m.
> - [ ] Kubernetes limits each Pod to 50m CPU because HPA targets 50%.
> - [x] HPA sees that average CPU usage is above its target and may increase the number of Pods.
> - [ ] HPA increases each Pod's CPU request from 100m to 200m.
>
> Our Pods request `100m` CPU each but are actually using `80m`, giving us **80% utilization**.
>
> Since our HPA targets 50%, it may increase the number of Pods to distribute the workload.
>
> **HPA changes the replica count, not the CPU request.**
>
> ---
>
> ### 12. What Does HPA Actually Change?
>
> - [x] True
> - [ ] False
>
> HPA adjusts **how many Pods our Deployment runs**.
>
> Each new Pod still uses the CPU request defined in our Deployment. HPA doesn't automatically change `100m` into `50m`.
>
> ---
>
> **Passing grade: 80% (at least 10 out of 12 correct)**

**Passing grade: 9/12**

Continue on: [[Infrastructure/Kubernetes/module-03/Kubernetes - Hands-On Horizontal Pod Autoscaling Practice 04]]