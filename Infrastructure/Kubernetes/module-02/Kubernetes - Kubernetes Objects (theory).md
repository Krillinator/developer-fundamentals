---
icon: LiBook
---
## Table of Contents

- [[#Spec and Status|Spec and Status]]
- [[#Working With Objects|Working With Objects]]
- [[#Namespaces|Namespaces]]
- [[#Labels|Labels]]
- [[#Putting It Together|Putting It Together]]
- [[#What's Next?|What's Next?]]

---

# Overview

![[undraw_file-manager_yics.svg|357]]


We've learned that **Kubernetes Components** are responsible for managing our cluster. This means that components are the software that runs and manages the Kubernetes cluster.

**But what exactly are they managing?**
Imagine asking Kubernetes to run an application. We couldn't simply say:

> **"Run my application."**

Kubernetes wouldn't know what to do with that information alone. 
It needs to know which application to run, how many copies we want, and how everything should be configured. **Now that's a collaborative team**.

So let's think of Kubernetes as a team where everyone has a different responsibility. Some coordinate the work, others decide where applications should run, and others make sure they keep running and restart broken containers.

But even with everyone ready to do their job, they still need instructions describing **what we actually want them to create and manage**.

**Kubernetes Objects** describe the desired state of our cluster, giving Kubernetes the information it needs to work toward that **state**.

Put simply, **Objects describe what we want, while Components work to make it happen.**

![[kubernetes-objects-purpose-diagram.png|308]]

A **Kubernetes Object** is a representation of something we want Kubernetes to know about and manage in our cluster.

And interestingly, we've already met one:

![[Infrastructure/Kubernetes/res/svg/resources/labeled/pod.svg]]

A **Pod** describes a workload we want Kubernetes to run.

But running applications isn't the only thing we need to describe. 
Different objects represent different parts of what we want our cluster to look like:

 ![[Infrastructure/Kubernetes/res/svg/resources/labeled/deploy.svg]]  **Deployment** (module-02, later)

 ![[Infrastructure/Kubernetes/res/svg/resources/labeled/ns.svg]]  **Namespace** (focus on this for now)

 ![[Infrastructure/Kubernetes/res/svg/resources/labeled/cm.svg ]]  **ConfigMap** (module-03)

 ![[Infrastructure/Kubernetes/res/svg/resources/labeled/vol.svg]]   **Volume** (module-03)

So when we create an object, we're telling Kubernetes:
>*"This is something I want to exist or be represented in my cluster."*

Kubernetes stores that information and works to maintain the state we've described. 

**And doesn't that sound familiar?**
We've already learned about **desired state** and how controllers continuously work to make the actual state match it. Kubernetes Objects are how we start **describing that desired state**.

---

## Understanding spec and status

Many Kubernetes Objects contain two important fields that describe what we want and what is currently happening in our cluster.

- `spec` describes the **desired state**, or what we want Kubernetes to achieve.
- `status` describes the **observed state**, or what Kubernetes currently sees.

For example, a Deployment might specify that we want **3 replicas** of our application. Its status then tells us how many replicas are actually available.

Kubernetes controllers work to resolve differences between the desired and actual state, helping the cluster maintain the configuration we've requested.

This is an important concept we'll encounter throughout Kubernetes.

![[kubernetes-objects-spec-status-diagram.png|291]]

Looking at the image above: **the object contains both the desired state and information about the current state.**

If those don't match, Kubernetes can recognize that there's work to do.
And remember the **Controller Manager**?

![[c-m.svg|150]]

Its controllers continuously work to bring the **current state** closer to the **desired state**.

So these ideas aren't separate from Kubernetes Objects. 
They're a fundamental part of how Kubernetes uses them.

---

## Working With Objects

So how do we actually create, inspect, update or delete these objects?
How do we actually manipulate Kubernetes Objects and instruct Kubernetes on what to do?

**Well..!**
Remember the **API Server**? 

![[api.svg|150]]

We described it as the front door to Kubernetes and its functions. 
This is where that component starts becoming very useful.

When we work with Kubernetes Objects, we're communicating with the **Kubernetes API**. Most commonly, we'll do this using the command-line tool **`kubectl`**, which we'll cover later.

![[kubernetes-objects-kubectl-api-access-diagram.png|508]]


For example, later we might ask Kubernetes which Pods currently exist:

```bash
kubectl get pods
```

`kubectl` sends the appropriate request to the Kubernetes API on our behalf.
It's giving us a convenient way to **talk to the API Server**.

Sounds a lot like what we will need.

---

## Namespaces

As we continue working with Kubernetes, our cluster may eventually contain many different applications and resources. Some might belong to different projects, teams, or environments, all sharing the same cluster.

But how do we keep everything organized without mixing these resources together?

This is where **Namespaces** come in.

![[kubernetes-objects-without-namespace-diagram.png]]

**Namespaces** give us a way to logically separate resources within the same physical cluster.
For example, we could have different namespaces for different teams:

![[kubernetes-objects-with-namespace-diagram.png]]

These are still part of the **same Kubernetes cluster**. The namespace simply provides a logical boundary that helps us organize and separate its resources.

**Kubernetes also creates several namespaces automatically.** 
One important example is **`kube-system`**, which is used for Kubernetes system resources, while user applications can exist in namespaces such as **`default`** or ones we create ourselves.

![[kubernetes-objects-default-namespace-diagram.png|514]]

**Namespaces also affect how objects are named.** 
Two Pods cannot have the same name within the same namespace, 
![[kubernetes-objects-pods-cant-share-name-namespace-diagram.png|482]]

but the same Pod name can exist in two different namespaces.

![[kubernetes-objects-pods-namespace-with-identically-named-apps-diagram.png|455]]

So namespaces don't create completely separate Kubernetes clusters. They give us **logical separation inside one cluster**.

---

## Labels

Namespaces help separate resources, but sometimes we want to **group related objects together** without separating them.

A label is simply a **key-value pair** attached to a Kubernetes Object.

For example:

```text
app = webshop
environment = production
```

We could have several Pods with completely different names but give all of them the same `app=webshop` label.

![[kubernetes-objects-labels-key-pair-value-diagram.png|429]]

Unlike an object's name, a label **doesn't need to be unique**. 
In fact, that's the point: multiple objects can share the same label so we can treat them as a group.

However, this raises another question: **how do we actually select that group?**

A **Label Selector** lets Kubernetes find objects based on their labels.

If several Pods have:

```text
app = webshop
```

we can use that label to identify the entire group.

**We could then retrieve all Pods with that label through the Kubernetes API using:**  
`kubectl get pods -l app=webshop`

![[kubernetes-objects-labels-get-pods-kubectl-terminal-command-diagram.png]]

This becomes extremely useful because Kubernetes often needs to work with **groups of objects rather than one specific object**.

And there's another nice connection here: remember the **controllers** we learned about earlier? Controllers can use selectors to identify which objects they are responsible for managing.

So labels tell us **how objects are grouped**, while selectors give us a way to **find that group**.

---

# Putting It Together

**Objects** describe what we want to exist in the cluster, **Namespaces** help organize them, and **Labels and Selectors** help us identify and group. 

The components we explored earlier work together to maintain the desired state. In other words, we're now learning how to tell Kubernetes what we want it to do.

---

# What's Next?

We've explored how Kubernetes works and how it organizes and manages resources. Now it's time to put that knowledge together and understand how Kubernetes actually runs applications.

We'll start with **Pods** and work our way up to **ReplicaSets** and **Deployments**.

Continue on: [[Infrastructure/Kubernetes/module-02/Kubernetes - Kubernetes Workloads (theory)]]