---
icon: LiTestTubeDiagonal
---
# Overview

![[lab-image.jpg]]

**Intro**
In the previous lesson, we configured an HPA for `app-two`. 
Now we'll update the application from version `1.0` to `1.1` using a **Rolling Update**.

**Goal**
Your goal is to configure the update strategy, publish a new Docker image, and observe Kubernetes gradually replacing the old Pods with new ones.

You'll know you've succeeded when the Deployment uses **version 1.1**, the rollout completes successfully, and you've observed the Pods being replaced.

---

# 1. Preparing Our Deployment

Before updating anything, inspect the current `app-two` Deployment. Find its 
* container image
* replica count
* update strategy

Use the commands you've learned in previous lessons.

Start by listing your Deployments:

``` shell
kubectl get deployments
```

Then inspect `app-two` using `kubectl describe` or retrieve its YAML.

> [!SUCCESS]- Answer
> 
> ```
> kubectl describe deployment app-two
> kubectl get deployment app-two -o yaml
> ```
> 
> You can also print the container image using:
> 
> ```
> kubectl get deployment app-two -o wide
> ```
> 
> Confirm that your Deployment currently uses version `1.0`.

> [!NOTE]  
> If your HPA is still active, it may control the number of replicas. That's fine! Rolling Updates and HPAs can work together.

---

# 2. Discovering the Rolling Update Strategy

The task is to configure `app-two` to use **RollingUpdate** rather than **Recreate**.

![[Infrastructure/Kubernetes/res/svg/resources/labeled/deploy.svg]]

First, find where the strategy belongs in a Deployment's YAML.

``` shell
kubectl explain deployment.spec.strategy
```

Look for the field that determines which strategy Kubernetes uses.



Inspect the individual field:

``` shell
kubectl explain deployment.spec.strategy.type
```

> [!SUCCESS]- Answer  
> Open `app-two/deployment.yaml` and add the strategy under `spec`, alongside `replicas`, `selector`, and `template`.
> 
> ```
> spec:
>   strategy:
>     type: RollingUpdate
> ```
> 
> Keep your existing Deployment configuration.

---

# 3. Configuring maxSurge and maxUnavailable

A Rolling Update has two important settings:
- **maxSurge:** How many extra Pods Kubernetes may create during an update.
- **maxUnavailable:** How many desired replicas may temporarily be unavailable.

Imagine a Deployment with 3 replicas.
* With `maxSurge: 1`, Kubernetes may temporarily run **4 Pods**.
* With `maxUnavailable: 1`, Kubernetes may temporarily have only **2 available Pods**.

These are two separate limits. Kubernetes doesn't necessarily use both.

Your task is to configure:
- `maxSurge: 1`
- `maxUnavailable: 1`

This allows one extra Pod while requiring Kubernetes to maintain all desired replicas as available during the rollout.

Find the fields using Kubernetes' documentation.

``` shell
kubectl explain deployment.spec.strategy.rollingUpdate
```

Need More Help?

``` shell
kubectl explain deployment.spec.strategy.rollingUpdate.maxSurge
kubectl explain deployment.spec.strategy.rollingUpdate.maxUnavailable
```

Answer

Inside `app-two/deployment.yaml`:

``` yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
```

The `rollingUpdate` section belongs inside `strategy`.

Apply your updated Deployment.

> [!SUCCESS]- Answer  
> From the `app-two` directory:
> 
> ```
> kubectl apply -f deployment.yaml
> ```
> 
> Verify the strategy:
> 
> ```
> kubectl describe deployment app-two
> ```
> 
> Look for `StrategyType`, `RollingUpdateStrategy`, and their values.

> [!NOTE]  
> Changing only the update strategy doesn't create a new application version or replace the Pods. We'll trigger the rollout by changing the container image. Remember, we still need to publish the docker image to an appropriate registry.

---

# 4. Preparing Application Version 1.1

Creating a new version of `app-two` is still required.

Begin by opening its application source code and make a small, visible change to the response returned within `app.py`.

For example, update its message so you can recognize version `1.1` when accessing the application.

Your task is to:
1. Modify the application.
2. Build a new Docker image tagged `1.1`.
3. Push the image to Docker Hub.

Use the same Docker Hub repository as version `1.0`.

Remember the Docker commands from our earlier lessons:

```
docker build
docker login
docker push
```

Need More Help?

From the directory containing `app-two`'s Dockerfile, build the image using your Docker Hub username:

```
docker build -t <username>/app-two:1.1 .
```

Sign in and publish it:

```
docker login
docker push <username>/app-two:1.1
```

Replace `<username>` with your Docker Hub username.

> [!IMPORTANT]  
> Make sure the `1.1` image is available on Docker Hub before updating the Deployment. Your kind cluster needs to be able to pull it.

---

# 5. Preparing to Watch Our Pods

Before starting the update, we'll prepare a terminal to observe how Kubernetes replaces our Pods. By using the `-w` (**watch**) flag, we can continuously monitor changes as they happen.

Open **Terminal 1** and run:

``` shell
kubectl get pods -l app=app-two -w -o wide
```

This command watches the Pods belonging to `app-two` and displays their status changes. Keep this terminal running, then open **Terminal 2** to perform the update.

---

# 6. Rolling Out Version 1.1

Now it's time to update our Deployment to version `1.1`. Open `app-two/deployment.yaml`, locate the container's `image` field, and change its tag from `1.0` to `1.1`, keeping the rest of the configuration unchanged.

**Stuck?**

Your image should follow this structure:

```
image: <username>/app-two:1.1
```

Once you've updated the image, switch to **Terminal 2** and apply your changes.

> [!SUCCESS]- Answer  
> From the `app-two` directory, apply your updated Deployment:
> 
> ```
> kubectl apply -f deployment.yaml
> ```
> 
> Switch to **Terminal 1** to observe Kubernetes gradually replacing the old Pods with the new version.

---

# 7. Checking Our Rollout Progress

While the update is running, Kubernetes can report its progress.

In **Terminal 2**, find the command used to check the rollout status of a Deployment.

Start by exploring:

``` shell
kubectl rollout --help
```

Look for a command that waits for a Deployment's rollout to complete.

> [!SUCCESS]- Answer  
> Check the rollout status:
> 
> ```
> kubectl rollout status deployment/app-two
> ```
> 
> A successful rollout displays `deployment "app-two" successfully rolled out`.
> 
> To inspect how Kubernetes scaled the old and new ReplicaSets, check the **Events** section:
> 
> ```
> kubectl describe deployment app-two
> ```
> 

> [!TIP]  
> To observe ReplicaSets during a future rollout, you can also run:
> 
> ```
> kubectl get replicasets -w
> ```
> 
> A Rolling Update creates a new ReplicaSet for the updated Pod template and gradually transfers replicas from the old ReplicaSet to the new one.

---

# 8. Verifying Our Update

Finally, verify that `app-two` is running version `1.1` and that all desired replicas are available.

``` shell
kubectl get deployments -o wide
```

Check that `app-two` uses the image tag `1.1` and that its **READY** count matches the desired number of replicas.

---

# 9. Inspecting Our Deployment Revisions

Use the `kubectl rollout` command to discover how to display previous revisions.

That would be quite 'historic':

``` shell
kubectl rollout --help
```

> [!SUCCESS]- Answer  
> View the Deployment's revision history:
> 
> ```
> kubectl rollout history deployment/app-two
> ```
> 
> To inspect a specific revision:
> 
> ```
> kubectl rollout history deployment/app-two --revision=2
> ```
> 

> [!NOTE]  
> Revision numbers may differ depending on how many times you've updated your Deployment. Kubernetes doesn't necessarily start a new revision when you change settings outside the Pod template.

---

# 10. Documenting Our Deployment Changes

When inspecting previous Deployment revisions, you may notice that the `CHANGE-CAUSE` column displays `<none>`. This happens because Kubernetes doesn't automatically record why we made a change.

We can improve this by adding a **change-cause annotation** to our Deployment, making it easier to understand previous updates when debugging.

Open `app-two/deployment.yaml` and add the following annotation under `metadata`, before applying your next update.

``` shell
kubectl explain deployment.metadata.annotations
```

The annotation belongs in the Deployment's top-level `metadata`, not inside the Pod template.

> [!SUCCESS]- Answer
> 
> ```
> metadata:
>   name: app-two
>   annotations:
>     kubernetes.io/change-cause: "Updated app-two to version 1.1"
> ```
> 
> Apply your configuration:
> 
> ```
> kubectl apply -f deployment.yaml
> ```
> 
> Inspect the revision history:
> 
> ```
> kubectl rollout history deployment/app-two
> ```

> [!IMPORTANT]  
> The change-cause annotation should be added **before creating a new revision**. Adding it after the rollout won't retroactively update the revision's recorded description. Changing only this annotation also won't trigger a new rollout.

---

# What's Next?

Next, we'll explore **ConfigMaps and Secrets**, learning how Kubernetes manages application configuration and sensitive information without hardcoding values into our code.

Continue on: [[Infrastructure/Kubernetes/module-03/Kubernetes - Config Maps & Secrets]]