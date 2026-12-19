---
icon: LiStethoscope
---
# Table of Contents

1. [[#Overview|Overview]]
2. [[#Preparing The Applications|Preparing The Applications]]
3. [[#Introducing a Problem|Introducing a Problem]]
4. [[#Investigating The Cluster|Investigating The Cluster]]
5. [[#Inspecting The Pods|Inspecting The Pods]]
6. [[#Investigating The Services|Investigating The Services]]
7. [[#Finding the Problem|Finding the Problem]]
8. [[#Fixing The Configuration|Fixing The Configuration]]
9. [[#Verifying The Fix|Verifying The Fix]]
   - [[#Understanding the Service Port (optional)|Understanding the Service Port (optional)]]
10. [[#Overview: Kubernetes Events|Overview: Kubernetes Events]]
    - [[#Introducing a Container Problem|Introducing a Container Problem]]
    - [[#Investigating Our Pods|Investigating Our Pods]]
    - [[#Investigating Kubernetes Events|Investigating Kubernetes Events]]
    - [[#Understanding the Events|Understanding the Events]]
    - [[#Viewing Events Directly|Viewing Events Directly]]
    - [[#Fixing the Problem|Fixing the Problem]]
    - [[#Watching Kubernetes in Real Time (optional)|Watching Kubernetes in Real Time (optional)]]
    - [[#Watching Changes to Our Services|Watching Changes to Our Services]]
11. [[#What's Next?|What's Next?]]


---

# Overview

![[undraw_fixing-bugs_1ytu.svg|413]]

Investigating problems is an essential skill. Here we'll deliberately introduce a configuration issue into our applications, `app-one` and `app-two`, and learn how to **investigate, troubleshoot, and fix it** using Kubernetes.

---

# Preparing The Applications

Here are the two applications currently:

```text
kubernetes-practice-02/
    app-one/
    app-two/
```

![[kubernetes-cluster-project-directory-files-hierarchy-diagram.png|312]]

Each application has its own **Deployment** and **Service** YAML configuration, which we've used to deploy and expose our applications inside Kubernetes.

Before introducing a problem, let's make sure everything is working as expected. 

Start by checking our Deployments:

```bash
kubectl get deployments
```

Then check our Pods and Services:

```bash
kubectl get pods
kubectl get services
```

If everything is configured correctly, our Deployments should have their requested replicas available, and our Pods should be running. Our Services should also exist, although that alone doesn't guarantee they're correctly connected to their Pods.

---

# Introducing a Problem

![[undraw_buggy-code_qtah.svg|268]]

Now let's deliberately introduce a problem. We'll do this by modifying the **Service YAML** for `app-one`, changing its selector so that it no longer matches the labels on our Pods.

Remember that a Service uses selectors to identify which Pods should receive traffic. 

For example, the Deployment might create Pods with the following label:

```yaml
labels:
  app: app-one
```

The Service should normally use a matching selector, but for this exercise, we'll deliberately change it to a non-matching selector:

```yaml
selector:
  app: app-one-broken
```

Let's apply our modified Service configuration:

```bash
kubectl apply -f app-one/service.yaml
```

We've now introduced a problem into our Kubernetes configuration. 
However, instead of immediately correcting the selector, we're going to investigate the cluster as if we didn't already know what caused it.

---

# Investigating The Cluster

When something stops working in Kubernetes, it's not always obvious where the problem is coming from. It could involve our Deployment, Pods, containers, Services, or even the Nodes running our workloads. So how do we know what's causing a problem..? 
Unfortunately, most of the time, we don't know exactly what's going on.

A useful starting point is to inspect the current state of the resources:

```bash
kubectl get deployments
kubectl get pods
kubectl get services
```

In our case, looking at the results, you might notice something interesting. Our Deployment can still report that all requested replicas are available, and our Pods can still appear to be running normally.

**So why isn't our Service working correctly?**
This is an important distinction to understand. **A healthy Deployment doesn't necessarily mean the entire application is working correctly.** Kubernetes resources have different responsibilities, and a problem with one resource doesn't always affect the reported health of another.

Let's continue to investigate our Pods first to see whether the problem is related to the application containers themselves before moving on to something else.

---

# Inspecting The Pods

![[Infrastructure/Kubernetes/res/svg/resources/labeled/pod.svg|112]]

We'll begin by checking where our Pods are running and whether Kubernetes considers them healthy.

```bash
kubectl get pods -o wide
```

The `-o wide` option provides additional information, including which Node each Pod is assigned to. This is useful when investigating workloads distributed across multiple Nodes. Especially when a GUI is not available, like for example with OpenShifts web console.

Now choose one of our `app-one` Pods and inspect it more closely:

```bash
kubectl describe pod <pod-name>
```

Remember that `kubectl describe` gives us more detailed information about a resource. In this case, we're interested in the Pod's status, container readiness, labels, and any recent events that Kubernetes has recorded.

If our Pod is running and ready, that's a good indication that its container is functioning. However, it doesn't explain why our Service cannot reach it.

Although the problem wasn't with the Pod itself, using `describe` was an important step in ruling out potential container or application issues. We can now move on to investigating how the Service connects to the Pod.

---

# Investigating The Services

![[Infrastructure/Kubernetes/res/svg/resources/labeled/svc.svg|150]]

Remember that a Kubernetes Service provides a stable way to access a group of Pods. It identifies those Pods using **label selectors**, which means the labels on our Pods must match the selector configured in the Service.

Let's inspect the `app-one` Service:

```bash
kubectl describe service app-one
```

Among the information returned, look for the `Selector` field. In our modified configuration, we should find something similar to:

```text
Selector: app=app-one-broken
```

Now let's compare that selector with the labels on our actual Pods:

```bash
kubectl get pods --show-labels
```

Look for our `app-one` Pods. Their labels should include:

```text
app=app-one
```

We've now discovered something important. Our Pods are labeled `app-one`, but our Service is looking for `app-one-broken`.

**The labels and selector don't match**, which means our Service isn't selecting the Pods we expected it to.

We've found a likely cause, but before fixing anything, let's investigate what this means for the Service itself.

---

# Finding the Problem

When a Service selects Pods, Kubernetes uses **EndpointSlices** to track the network endpoints associated with that Service. These endpoints help Kubernetes direct traffic toward the appropriate Pods.

We can investigate the EndpointSlices belonging to our Service using:

```bash
kubectl get endpointslices -l kubernetes.io/service-name=app-one
```

To inspect an EndpointSlice in more detail, we can use:

```bash
kubectl describe endpointslice <endpointslice-name>
```

Looking at our results, we should see something similar to:

```text
NAME            ADDRESSTYPE   PORTS     ENDPOINTS   AGE
app-one-vbdpj   IPv4          <unset>   <unset>     7d18h
```

Notice that both `PORTS` and `ENDPOINTS` show `<unset>`. This tells us that our EndpointSlice exists, but it currently has no Pod endpoints associated with it.

When comparing the results from `kubectl get endpointslices`:

![[kubernetes-endpointslices-get-results-unset-troubleshooting-terminal.png]]

this makes it visually clear that our Service has no available Pod endpoints to forward traffic to.

**But.. why?** 
Because our Service selector doesn't match the labels on any of our Pods, Kubernetes cannot identify which Pods should receive traffic.

This explains why our application cannot be reached through its Service, even though the Pods themselves are running correctly.

Now that we've identified the problem, let's return to our Service YAML configuration and fix the selector.


---

# Fixing The Configuration

Open the Service YAML file for `app-one` and find the incorrect selector:

```yaml
selector:
  app: app-one-broken
```

Change it back to match the labels used by our Pods:

```yaml
selector:
  app: app-one
```

Once we've saved the file, apply the updated configuration to our cluster:

```bash
kubectl apply -f app-one/service.yaml
```

Kubernetes will update the Service to reflect our corrected configuration. 
We've corrected the configuration, but there's one more important step: **verifying that our fix actually worked.**

---

# Verifying The Fix

When troubleshooting, we shouldn't assume that a problem is resolved simply because we've changed a configuration file. We want to confirm that Kubernetes has applied our changes and that our application behaves as expected.

Let's begin by inspecting our Service again:

```bash
kubectl describe service app-one
```

The `Selector` field should now show `app=app-one`, matching the labels on our Pods.

Next, check the EndpointSlices associated with the Service:

```bash
kubectl get endpointslices -l kubernetes.io/service-name=app-one
```

If our Pods are ready and the selector is correct, Kubernetes should now have endpoints available for our Service.

Finally, let's test whether we can reach our application. We can use `kubectl port-forward` to forward a local port to our Service:

```bash
kubectl port-forward service/app-one 8080:5000
```

*This assumes our Service exposes port `5000`.*

Keep that terminal running, open another terminal, and send a request:

```bash
curl http://localhost:8080
```

If everything is working correctly, we should receive:

```text
Hello from App One!
```

**And there we have it!** 
We've successfully investigated a Kubernetes configuration problem, identified its cause, corrected the YAML file, and verified that our application is reachable again.

---

## Understanding the Service Port (optional)

Now that we've fixed our Service, let's take another look at its configuration using:

```bash
kubectl describe service app-one
```

Looking at our results, we should see something similar to:

```text
Name:        app-one
Namespace:   default
Selector:    app=app-one
Type:        ClusterIP
IP:          10.96.87.50
Port:        <unset>  5000/TCP     <-----
TargetPort:  5000/TCP
Endpoints:   10.244.1.2:5000,10.244.2.2:5000,10.244.2.3:5000
```

Notice something interesting at `Port`: **`<unset> 5000/TCP`**.

Does this mean our port isn't configured correctly? 
Not at all! The `<unset>` simply means we haven't assigned a **name** to our Service port. Our Service still listens on port `5000` and forwards traffic to port `5000` on the matching Pods.

Let's look at our current `service.yaml`:

```yaml
ports:
  - port: 5000
    targetPort: 5000
```

Kubernetes allows us to give this port entry an optional name using the `name` field:

```yaml
ports:
  - name: http
    port: 5000
    targetPort: 5000
```

Here, `http` is simply an identifier for our Service port. It doesn't change the port number or make our application behave differently. It's particularly useful when a Service exposes multiple ports, where each port must have its own name.

If we apply this change and inspect our Service again, we should now see:

```text
Port:        http  5000/TCP
```

> [!TIP]- Exploring Kubernetes with kubectl
> We don't have to memorize every available YAML field. Kubernetes provides built-in documentation that we can explore using `kubectl explain`.
>
> For example:
>
> ```bash
> kubectl explain service.spec.ports.name
> ```
>
> This explains what the `name` field does and when it's required.
>
> We can also use `kubectl explain service.spec.ports` to explore the other available fields, or `kubectl explain -h` to learn more about the command itself.

For our simple application, naming the port is entirely optional because we're only exposing one port. However, it's a useful example of how we can investigate unfamiliar Kubernetes configuration fields instead of simply ignoring them.

---

# Overview: Kubernetes Events

We've learned how to investigate problems with Services, selectors, and EndpointSlices. But what happens when Kubernetes can't even start one of our application containers?

This time, we'll deliberately introduce a problem into our `app-two` Deployment and learn how to investigate it using **Kubernetes Events**.

---

## Introducing a Container Problem

Let's open the Deployment YAML file for `app-two` and find the container image.

It should look something similar to:

```yaml
containers:
  - name: app-two
    image: <your-image>
```

For this exercise, we'll deliberately replace the image with one that doesn't exist:

```yaml
containers:
  - name: app-two
    image: nginx:this-tag-does-not-exist
```

Save the file and apply the updated Deployment:

```bash
kubectl apply -f app-two/deployment.yaml
```

*Adjust the file path to match your project structure.*

We've now asked Kubernetes to run a container using an image that doesn't exist. Instead of correcting it immediately, let's investigate what happens.

---

## Investigating Our Pods

Start by checking our Pods:

```bash
kubectl get pods
```

Depending on when we run the command, we might see something similar to:

```text
NAME                       READY   STATUS             RESTARTS   AGE
app-two-xxxxxxxxxx-abcde   0/1     ErrImagePull       0          30s
```

After Kubernetes retries pulling the image, the status may change to `ImagePullBackOff`.

**What does this mean?**
Kubernetes is attempting to download the container image, but something is preventing it from succeeding. In our case, we've deliberately provided an image tag that doesn't exist.

However, the Pod status alone doesn't tell us everything. Let's investigate what Kubernetes has recorded about the failure.

---

## Investigating Kubernetes Events

Kubernetes records **Events** when important things happen to resources, such as scheduling a Pod, pulling an image, or encountering a failure.

We can inspect the Events associated with our Pod using:

```bash
kubectl describe pod <pod-name>
```

Scroll toward the bottom of the output and look for the `Events` section. We should see something similar to:

```text
Events:
  Type     Reason       Message
  ----     ------       -------
  Normal   Scheduled    Successfully assigned default/app-two-... to worker
  Normal   Pulling      Pulling image "nginx:this-tag-does-not-exist"
  Warning  Failed       Failed to pull image "nginx:this-tag-does-not-exist"
  Warning  Failed       Error: ErrImagePull
  Normal   BackOff      Back-off pulling image "nginx:this-tag-does-not-exist"
  Warning  Failed       Error: ImagePullBackOff
```

The exact messages and order may differ, but notice how Kubernetes gives us information about what happened.

We can follow the sequence from the Pod being scheduled to the container image failing to download.

This is useful because **Events help us understand why something failed**, rather than simply showing that a problem exists.

---

## Understanding the Events

Let's look at some of the information Kubernetes provides.

| Field | Description |
|---|---|
| `Type` | Whether the Event is informational (`Normal`) or a warning (`Warning`). |
| `Reason` | A short description of what happened, such as `Scheduled`, `Pulling`, or `Failed`. |
| `Message` | Additional details explaining the Event. |

In our example, the `Failed` Events tell us that Kubernetes couldn't pull the container image.

The `BackOff` Event tells us that Kubernetes is delaying further attempts after repeated failures.

> [!NOTE] What is ImagePullBackOff?
> `ImagePullBackOff` means Kubernetes cannot successfully pull the container image and is waiting before trying again.
>
> Common causes include incorrect image names, missing tags, private registries requiring authentication, or registry connectivity problems.

---

## Viewing Events Directly

We don't always need to inspect an individual Pod to investigate Events. Kubernetes also lets us list Events directly:

```bash
kubectl get events
```

This displays Events from our current Namespace, including information about Pods, Deployments, and other resources.

We can also sort them by their last observed timestamp:

```bash
kubectl get events --sort-by=.lastTimestamp
```

This makes it easier to follow recent activity in our cluster.

If we want to investigate a specific Pod, we can filter the Events:

```bash
kubectl get events --field-selector involvedObject.kind=Pod,involvedObject.name=<pod-name>
```

> [!TIP]- Exploring kubectl
> We can use `-h` to explore the available options for a command:
>
> ```bash
> kubectl get events -h
> ```
>
> This is useful when we want to discover additional ways to filter or format our results.

---

## Fixing the Problem

Now that we've identified the cause, let's return to our `app-two` Deployment YAML file.

Find the incorrect image:

```yaml
image: nginx:this-tag-does-not-exist
```

Replace it with the original, working container image for `app-two`.

Save the file and apply the corrected Deployment:

```bash
kubectl apply -f app-two/deployment.yaml
```

Kubernetes will update the Deployment and work toward the desired state using the corrected image.

Then inspect our Pods again:

```bash
kubectl get pods
```

Once the corrected image has been pulled and the container has started successfully, our new Pod should eventually show `Running` with its container ready.

We can also inspect the new Pod's Events to see the successful scheduling, image pull, container creation, and startup.

---

## Watching Kubernetes in Real Time (optional)

So far, we've used `kubectl get` to inspect our resources and Events at a particular moment. But Kubernetes is constantly working in the background, so wouldn't it be interesting to see those changes as they happen?

Open a **new terminal tab** and run:

```bash
kubectl get pods -A -w
```

Keep this terminal running. Now return to your original terminal and delete one of the Pods belonging to `app-one`:

```bash
kubectl delete pod <pod-name>
```

Look at the terminal where our watch command is running. We should see the original Pod being deleted and a replacement Pod appearing as Kubernetes works to restore the desired number of replicas.

Depending on how quickly Kubernetes responds, we might also see the new Pod move through different states before becoming `Running`.

**We're now watching Kubernetes reconcile the actual state with the desired state in real time!**

We can do something similar with Kubernetes Events. In another terminal, try:

```bash
kubectl events -A --watch
```

This command continuously displays new Event activity across all Namespaces. If we repeat our Pod deletion experiment, we may see Events related to scheduling, container creation, and startup.

> [!TIP] Stopping a Watch
> Commands using `--watch` or `-w` continue running until we stop them. 
> Press `Ctrl + C` to stop watching and return to the terminal.

This is especially useful when troubleshooting because we can **observe how Kubernetes responds to changes**, rather than repeatedly checking the cluster and potentially missing something that happened between commands.

---

### Watching Changes to Our Services

Let's take our experiment a little further. Instead of watching Kubernetes Events, we can watch changes to the Service resources themselves.

Open a terminal and run:

```bash
kubectl get services -A -w
```

In a new terminal, delete the service:

```bash
kubectl delete service app-one
```

Then add our service back:

```bash
kubectl apply -f app-one/service.yaml
```

We should now see `app-one` appear in our watched Services terminal.
Although we can see our Service appearing, Kubernetes doesn't explicitly tell us **what kind of change occurred**.

Fortunately, `kubectl` provides another useful option called `--output-watch-events`.

Stop our current watch using `Ctrl + C`, then run:

```bash
kubectl get services -A -w --output-watch-events
```

This time, we'll notice an additional column called `EVENT`, which helps us understand what happened to each resource.

Let's try deleting our Service again:

```bash
kubectl delete service app-one
```

In our watched terminal, we should see something similar to:

```text
EVENT     NAMESPACE   NAME      TYPE        CLUSTER-IP
DELETED   default     app-one   ClusterIP   10.96.222.31
```

Now recreate the Service:

```bash
kubectl apply -f app-one/service.yaml
```

And we should see:

```text
EVENT     NAMESPACE   NAME      TYPE        CLUSTER-IP
ADDED     default     app-one   ClusterIP   10.96.x.x
```

Notice how we can now distinguish between different types of changes!

| Event | Description |
|---|---|
| `ADDED` | A resource has appeared in the watch, either because it already existed when watching began or because it was newly created. |
| `MODIFIED` | An existing resource has been updated. |
| `DELETED` | A resource has been removed. |

We can even experiment with `MODIFIED` by changing our Service configuration and applying it again. For example, adding a label to the Service's metadata should produce a modification.

---
# Understanding Container Logs

What if our Service is correctly configured, its EndpointSlices contain the expected Pods, and our application still isn't responding as expected?

For example, our `app-one` Service might successfully forward an HTTP request to a Pod, but the Flask application (python app) inside its container could encounter an error while processing it.

In this situation, inspecting the Service alone might not reveal the problem. We need to investigate **what the application itself is reporting**.

Using `kubectl logs`, we can retrieve messages produced by our application containers:

```bash
kubectl logs deployment/app-one
```

Although we're specifying a Deployment, Kubernetes retrieves the logs from one of its Pods, since **logs originate from containers, not Deployments or Services**. 

---

# What's Next?

We'll explore **Horizontal Pod Autoscaling (HPA)** and learn how Kubernetes automatically adjusts the number of Pods based on resource usage, such as CPU and memory, within configured minimum and maximum replica limits.

Continue on: [[Infrastructure/Kubernetes/module-03/Kubernetes - Horizontal Pod Autoscaling]]