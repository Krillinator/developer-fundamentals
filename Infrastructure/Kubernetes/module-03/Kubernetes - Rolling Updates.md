---
icon: LiRotateCcw
---
# Table of Contents

1. [[#Overview|Overview]]
2. [[#Introduction|Introduction]]
3. [[#Understanding Rolling Updates|Understanding Rolling Updates]]
4. [[#Preparing The Deployment|Preparing The Deployment]]
5. [[#Watching Our Pods|Watching Our Pods]]
6. [[#Rolling Out an Update|Rolling Out an Update]]
7. [[#Inspecting Rollouts|Inspecting Rollouts]]
8. [[#Rolling Back an Update|Rolling Back an Update]]
9. [[#Managing Rolling Updates|Managing Rolling Updates]]
10. [[#What's Next?|What's Next?]]

---

# Overview

![[undraw_status-page_46km.svg|444]]

We've learned how Deployments maintain Pods and how Horizontal Pod Autoscaling adjusts their number based on CPU usage.

In this lesson, we'll explore **Rolling Updates** and practice updating our application while watching Kubernetes replace its Pods.

---

# Introduction

Imagine we've released a new version of our `app-one` application. We need to update the containers running in our cluster, but we don't want to stop every Pod at once.

![[kubernetes-rolling-out-updates-showcase-1-diagram.png|498]]

Kubernetes Deployments support **Rolling Updates**, allowing us to gradually replace existing Pods with Pods running the new version.

![[kubernetes-rolling-out-updates-showcase-2-diagram.png|502]]

We'll use two terminals to see this happen in real time.

---

# Understanding Rolling Updates

When we change a Deployment's Pod template, such as its container image, Kubernetes creates a **new ReplicaSet** for the updated version.

The Deployment Controller gradually increases the replicas in the new ReplicaSet while decreasing those in the old ReplicaSet. This allows the application to continue running during the update, provided enough healthy Pods are available.

For example, imagine our Deployment has 4 replicas:

![[kubernetes-rolling-out-updates-showcase-3-diagram.png]]
*Figure: showcasing pods gradually being upgraded from v1 to v2 within two separate ReplicaSets*

During a Rolling Update, Kubernetes starts replacing the old Pods with new ones.
Eventually, the new ReplicaSet manages all 4 replicas.

The old ReplicaSet is normally retained with zero replicas, allowing Kubernetes to use its previous Pod template if we need to roll back.

> [!IMPORTANT] Rolling Updates  
> A Rolling Update gradually replaces old Pods with new ones instead of stopping the entire application at once.
> 
> Kubernetes controls how many Pods can be added or become unavailable during the update.

---

# Preparing The Deployment

We'll continue using our existing `app-one` Deployment. Before updating anything, let's inspect its current state:

``` shell
kubectl get deployments
kubectl get pods
```

Make sure `app-one` is running and has 3 replicas. We'll use these Pods to observe how Kubernetes handles an update.

We also need two container image versions for this exercise. We'll use `my-name/app-one:1.0` and `my-name/app-one:2.0` as examples.

> [!NOTE] Container Images  
> Both image versions must exist and be accessible to your Kubernetes cluster. Replace the example names with your actual images.
> 
> For a local kind cluster, you may need to load your images into the cluster before deploying them.

---

# Preparing Our New Application Version

Before performing a Rolling Update, we need a new version of our application. We'll make a small change to `app-one`, build a new Docker image, and make it available to our Kubernetes cluster.

Open your existing `app-one` Flask application and change something visible, such as the message returned by one of its endpoints.

If you don't remember how to change & publish docker files, check out:
[[Kubernetes - Deploying Our Applications#Preparing Our Application]]

In the upcoming sections, we'll watch our Pods while updating the Deployment to use version `2.0`.

> [!NOTE] Image Pull Policy  
> When we update `deployment.yaml`, make sure the container uses `imagePullPolicy: IfNotPresent` so Kubernetes can use our locally loaded image instead of attempting to download it from a registry.

---

# Watching Our Pods

Before changing our Deployment, open **two terminals**. Keep both visible so we can observe the update while it happens.

Run:

``` shell
kubectl get pods -w -o wide
```

The `-w` option is short for `--watch`. Instead of displaying the results once, `kubectl` continues watching for changes and prints updates as they occur.

In your second terminal, inspect the current Deployment:

``` shell
kubectl get deployment app-one -o yaml
```

Find the container image being used. In the next section, we'll change it while Terminal 1 continues watching our Pods.

---

# Rolling Out an Update

Let's update `app-one` from version `1.0` to `1.1`.

Open your existing `app-one/deployment.yaml` and locate the container image:

``` yaml
containers:
  - name: app-one
    image: my-name/app-one:1.0
```

Change the image to version `1.1`:

``` yaml
containers:
  - name: app-one
    image: my-name/app-one:1.1
```

Keep the rest of your Deployment configuration unchanged. Then apply the updated YAML using **Terminal 2**:

``` shell
kubectl apply -f deployment.yaml
```

Now look at **Terminal 1**. You should see new Pods being created while the older Pods are gradually terminated.

The output might contain statuses such as:

``` text
NAME                      READY   STATUS
app-one-old-pod           1/1     Running
app-one-new-pod           0/1     Pending
app-one-new-pod           0/1     ContainerCreating
app-one-new-pod           1/1     Running
app-one-old-pod           1/1     Terminating
```

Updating the container image changes the Deployment's Pod template, causing Kubernetes to create a new ReplicaSet and gradually replace the old Pods according to the Rolling Update strategy.

The exact order and number of Pods may differ depending on your Deployment settings and how quickly the containers become ready.

---

# Inspecting Rollouts

While the update is running, we can ask Kubernetes to report its progress.

In **Terminal 2**, run:

``` shell
kubectl rollout status deployment/app-one
```

This command waits for the Deployment's latest rollout to finish. If everything succeeds, Kubernetes reports: `deployment "app-one" successfully rolled out`

Let's also inspect the Deployment:

``` shell
kubectl describe deployment app-one
```

![[kubernetes-rolling-update-results-terminal.png]]
*Figure shows how Deployment uses the RollingUpdate strategy to replace Pods gradually instead of replacing them all at once.*

---

Look for the `OldReplicaSets` and `NewReplicaSet` fields.

![[kubernetes-rolling-update-replicaset-results-terminal.png]]
*Figure shows how the old ReplicaSet now has 0 pods while the new ReplicaSet managing our updated pods has 3 replicas.*

---

The events show Kubernetes increasing the new ReplicaSet from 0 to 3 Pods and decreasing the old ReplicaSet from 3 to 0, gradually replacing the old application version with the new one.

![[kubernetes-rolling-update-events-terminal 1.png]]
*Figure showing what the Deployment controller did during the Rolling Update*

We can also inspect the ReplicaSets directly:

``` shell
kubectl get replicasets -o wide
```

Notice how the old ReplicaSet remains even after its Pods have been removed.

---

# Rolling Back an Update

**What if our new application version contains a bug?**
Kubernetes allows us to **roll back** a Deployment to a previous revision. This uses an earlier Pod template and triggers another rollout.

First, let's inspect the Deployment's revision history:

``` shell
kubectl rollout history deployment/app-one
```

You should see revision numbers representing previous Deployment configurations.

Now, keep **Terminal 1** watching our Pods and run this in **Terminal 2**:

``` shell
kubectl rollout undo deployment/app-one
```

Watch what happens. Kubernetes creates Pods using the previous configuration and gradually replaces the Pods from the newer version.

Verify the rollback:

``` shell
kubectl rollout status deployment/app-one
```

By default, Kubernetes doesn't record this information, which is why it shows `<none>`.

![[kubernetes-rolling-update-change-cause-none-results-terminal.png|212]]

In the next segment we'll change it.

---

# Managing Deployment Revisions

When performing Rolling Updates and rollbacks, it's good practice to **check which application version is currently deployed** and document why changes are made.

First, let's inspect which container image our Deployment is currently using:

``` shell
kubectl get deployment app-one -o wide
```

look for the image version `my-name/app-one:1.0`


Open `deployment.yaml` and make sure the container image is set to:

``` yaml
image: my-name/app-one:1.1
```

Before applying the update, let's also document why we're making this change.

**Update the Cause**
Kubernetes supports the `kubernetes.io/change-cause` annotation, which describes the reason for a Deployment revision.

Add the annotation inside the **Pod template's metadata** in `deployment.yaml`:

```
spec:
  template:
    metadata:
      labels:
        app: app-one
      annotations:
        kubernetes.io/change-cause: "Updated app-one to version 1.1"
```

Apply the updated configuration:

``` shell
kubectl apply -f deployment.yaml
```

Check the rollout:

``` shell
kubectl rollout status deployment/app-one
```

Finally, inspect our Deployment's history:

```
kubectl rollout history deployment/app-one
```

![[kubernetes-rolling-update-change-cause-updated-results-terminal.png|372]]

Notice that the new revision includes our description, while previous revisions still show `<none>`.

---

# Managing Rolling Updates

By default, Kubernetes uses a Rolling Update strategy for Deployments. We can customize how many additional Pods may be created and how many existing Pods may become unavailable during an update.

These settings are defined under `spec.strategy` within deployment:

``` yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 1
```

|Field|Description|
|---|---|
|`maxSurge`|Maximum number of additional Pods allowed above the desired replica count during an update.|
|`maxUnavailable`|Maximum number of Pods that may be unavailable during an update.|

For a Deployment with **3 replicas**, `maxSurge: 1` allows up to 4 Pods during the rollout. Meanwhile, `maxUnavailable: 1` allows the number of available Pods to temporarily drop to 2.

![[kubernetes-rolling-update-maxSurge-explained-diagram.png]]

> [!NOTE] Default Values  
> If we don't specify these settings, Kubernetes defaults to `25%` for both `maxSurge` and `maxUnavailable`.
> 
> These percentages are rounded differently: `maxSurge` rounds up, while `maxUnavailable` rounds down.

Update the `app-one/deployment.yaml` to use:
- `maxSurge: 1`
- `maxUnavailable: 1`

---

# What's Next?

Now that we understand how Rolling Updates work, it's time to put that knowledge into practice. In the next hands-on module, we'll update our own Deployment and observe Kubernetes gradually replacing its Pods.

Continue on: [[Infrastructure/Kubernetes/module-03/Kubernetes - Hands-On Rolling Updates Practice 05]]