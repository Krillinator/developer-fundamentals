---
icon: LiBook
---
# Overview

![[undraw_selected-options_2x1i.svg|455]]



So far, we've mostly worked with Kubernetes using configuration files.

For example:

```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

We described what we wanted in YAML and asked Kubernetes to make the cluster match that configuration.

This is known as a **declarative approach**.

But Kubernetes also allows us to work differently.

---
## Imperative Commands

With an **imperative command**, we tell Kubernetes directly what we want it to do.

Instead of first writing:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: app-two

spec:
  ...
```

we can create a Deployment directly from the terminal:

```bash
kubectl create deployment app-imperative \
  --image=ayrayen/app-two:1.0
```

Here, we're explicitly telling Kubernetes:

> Create a Deployment called `app-imperative` using this image.

There is no `deployment.yaml` describing this Deployment.

The command itself contains the instruction.

> [!NOTE]
> Imperative commands are useful for quick operations, experimentation, and learning.
>
> The downside is that the command itself becomes important. If another developer wants to reproduce what we did, they need to know which commands and options we used.

---

# Declarative Configuration

The approach we've used until now is **declarative**.

Instead of telling Kubernetes which operation to perform, we describe the **desired state** in a configuration file:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: app-two

spec:
  replicas: 3
  ...
```

Then we apply it:

```bash
kubectl apply -f deployment.yaml
```

We define the desired state of the Deployment, and Kubernetes automatically works to match it by creating the object if it doesn't exist or updating it if the configuration changes.

```text
Imperative
"I want you to CREATE this."

Declarative
"I want the state to LOOK LIKE this."
```

> [!TIP]
> Declarative configuration also gives us something valuable: the configuration can be stored, reviewed, shared, and version controlled.

---

# Hands-On: Deploy Without YAML

You've already deployed `app-two` declaratively.

Now let's deploy the same application again, but this time **without creating a Deployment or Service manifest**.

We'll give this version a different name so it can exist alongside our current application.

## 1. Creating a Deployment

Previously, we created Deployments using YAML files. This time, we'll create one directly from the terminal.

Start by exploring:

``` shell
kubectl create --help
```

Find a way to create a Deployment named `app-imperative` using the image `ayrayen/app-two:1.0`.

Example:

``` shell
kubectl create deployment app-imperative \
  --image=my-name/app-two:1.0
```

Notice that we created a Deployment without writing any YAML.

Now that our Deployment exists, let's investigate what Kubernetes created. Use the commands we've already learned to list our Deployments, inspect their Pods, and examine the Deployment's details.

You can do this:

``` shell
kubectl get deployments
kubectl get pods
kubectl describe deployment app-imperative
```

How many Pods were created? 
We didn't specify a replica count, so Kubernetes used its default of **1 replica**.

## Scaling

Previously, we specified the number of replicas in our YAML configuration:

``` yaml
spec:
  replicas: 3
```

But how can we change the number of replicas without modifying a YAML file?

Explore:

``` shell
kubectl scale --help
```

Find a way to scale `app-imperative` to **3 replicas**, then verify the result.

You can do this:

``` shell
kubectl scale deployment app-imperative --replicas=3
kubectl get pods
```

Notice how Kubernetes adjusted the number of Pods without requiring us to modify a configuration file.

**Moving on**
Previously, we created Services using `service.yaml`. This time, we'll create one directly from the terminal.

Explore:

``` shell
kubectl expose --help
```

Find a way to expose `app-imperative` using port `5000` and target port `5000`.

You can achieve this with:

``` shell
kubectl expose deployment app-imperative \
  --port=5000 \
  --target-port=5000
```

Verify that the Service was created:

```
kubectl get services
```

We've now created and configured both a Deployment and a Service without writing any YAML files.

---
## Comparing the Two Approaches

We've now used two different approaches to create Kubernetes resources:

* ***Declarative:** We describe the desired state in configuration files and use `kubectl apply` to make Kubernetes match that state.
  
* **Imperative:** We directly instruct Kubernetes to perform operations using commands such as `kubectl create`, `kubectl scale`, and `kubectl expose`.

Both approaches create the same types of Kubernetes objects. The difference is how we communicate what we want Kubernetes to do.

**Think about it**
Which approach would be easier if we needed to recreate the same application in another cluster?

The declarative approach would be easier because we can reuse the same YAML configuration files in another cluster using `kubectl apply -f`, without having to remember and repeat every command manually.

Imperative commands are useful for quick operations and experimentation, while declarative configuration makes our resources easier to reproduce, version-control, and maintain.

---

# Module-02 Finished

In this module, we've built the foundation needed to work with Kubernetes. We've explored how a cluster works, how Kubernetes manages resources, and how applications are deployed and exposed.

Understanding these concepts is important because working with Kubernetes is more than just running commands. Knowing what happens behind the scenes makes it easier to manage applications, troubleshoot problems, and understand why Kubernetes behaves the way it does.

With these fundamentals in place, we can now focus on **managing, troubleshooting and scaling applications**.

Continue on: [[Docker - Module 03]]