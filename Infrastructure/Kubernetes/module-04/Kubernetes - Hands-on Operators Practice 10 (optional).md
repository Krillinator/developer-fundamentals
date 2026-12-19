---
icon: LiTestTubeDiagonal
---
# Overview

![[lab-image.jpg]]

In this hands-on module, we'll explore **Operators** and how they extend Kubernetes by automating **administrative tasks** such as application configuration, backups, upgrades, and recovery.

Our goal is to understand how Operators work, investigate existing Operators within OpenShift, and explore how they could help manage resources related to our Flask application.

>*People who run workloads on Kubernetes often like to use automation to take care of repeatable tasks. The operator pattern captures how you can write code to automate a task beyond what Kubernetes itself provides.*
>*Read more: https://kubernetes.io/docs/concepts/extend-kubernetes/operator/

---

# Introduction

In our previous modules, we've manually configured Deployments, Services, Routes, ConfigMaps, Secrets, and Horizontal Pod Autoscalers. 

However, while Kubernetes automates many tasks, more complex applications may require additional management. For example, a database might require regular backups, replication, and version upgrades and rather than performing these tasks manually, an **Operator** can be used instead.

---

# 1. Understanding Operators

Let's take an example:
A PostgreSQL Operator might automatically configure database replicas, perform backups, manage upgrades, and recover from failures.

Unlike a template, which simply describes resources to create, an Operator continuously monitors and manages resources throughout their lifecycle.

| Without an Operator | With an Operator |
|---|---|
| Manually configure replication | Automated replication |
| Manually schedule backups | Automated backups |
| Manually perform upgrades | Managed upgrades |
| Manually recover databases | Automated recovery |
The available functionality depends on the Operator we're using.

**Theory: HPA vs Operators?**
So what's really the difference between an Operator and a Deployment with an HPA that already manages and scales our Pods? 

While Kubernetes already automates tasks such as scaling, replacing failed Pods, and managing replicas, it doesn't understand the specific requirements of the applications running inside them. 

![[openshift-operators-vs-standard-diagram.png]]

An Operator extends this functionality by introducing application-specific logic. 
For example, a PostgreSQL Operator understands how to synchronize databases, perform backups, and manage database recovery - tasks that a standard Deployment or HPA wouldn't know how to perform.

---

# 2. Custom Resources & Controllers

An Operator typically consists of two important components: 
* **Custom Resources** 
* **Custom Controller**

![[openshift-operator-pattern-custom-resource-custom-controller-diagram.png]]

| Component                  | Responsibility                                               |
| -------------------------- | ------------------------------------------------------------ |
| Custom Resource Definition | Defines a new resource type within Kubernetes                |
| Custom Resource            | Describes our desired state                                  |
| Custom Controller          | Contains the logic needed to achieve and maintain that state |
Imagine that Kubernetes has been extended with a new resource type called `PostgreSQL`.

An example configuration could look something like this:

```yaml
apiVersion: example.com/v1
kind: PostgreSQL
metadata:
  name: app-one-database
spec:
  replicas: 3
  version: "16"
  backups:
    enabled: true
```
*This is an illustrative example, not an actual deployable configuration.*

Rather than manually creating all the resources required to run PostgreSQL, we describe what we want. The Operator interprets our configuration and performs the necessary tasks.

This is another example of **declarative configuration**, something we've already encountered throughout our Kubernetes modules.

---

# 3. Exploring Operators in OpenShift

There's a permission restriction within the **OpenShift Developer Sandbox**, that states "Restricted Access" due to OpenShift's Sandbox cluster policy.  It states `cannot list resource catalogsources`, let's explore.

`CatalogSource` is an object used by Operator Lifecycle Manager (OLM) to provide catalogs of available Operators.

![[openshift-operators-and-sandbox-restrictions.png|371]]

Red Hat restricts access to certain administrative resources because the Sandbox is a shared Kubernetes cluster.

**So.. now what?**
The OpenShift Developer Sandbox is a shared environment where certain administrative tasks are restricted. Let's investigate whether we can install Operators ourselves.

First, let's check if our project contains an **OperatorGroup**:

```bash
oc get operatorgroups
```

Expected result: `No resources found in krillinator-dev namespace`.
An OperatorGroup defines the scope of which the Operator should manage. If one does not exist the Operator installation will fail with a `NoOperatorGroup` error.

![[openshift-operators-and-operatogroups-difference-responsibilities-diagram.png]]

Since no OperatorGroup exists, let's check if we have permission to create one:

```bash
oc auth can-i create operatorgroups
```

The command returns `no`, meaning we lack the necessary permissions to configure an OperatorGroup.

Since an OperatorGroup is required when installing Operators through Operator Lifecycle Manager (OLM), we cannot proceed with an installation in our current project.

---

# 4. Installing an Operator..?

Although our Developer Sandbox restricts us from installing Operators, let's explore what the process would look like in an environment where we have the necessary permissions.

We'll use a PostgreSQL Operator as an example, which could help us manage a database for the Flask application (`app-one`).

> [!NOTE]
> The following is a simulated exercise. The Operator name, catalog, and configuration are fictional and are intended to demonstrate the installation process.

Before installing the Operator through OLM, first define which namespaces it should manage.

Create a new file, `operatorgroup.yaml`:

```yaml
apiVersion: operators.coreos.com/v1
kind: OperatorGroup
metadata:
  name: database-operators
spec:
  targetNamespaces:
    - PROJECT-NAME-dev
```

This configuration defines our project (PROJECT-NAME-dev`) as the Operator's area of responsibility.

Apply the configuration:

```shell
oc apply -f operatorgroup.yaml
```

To request the installation of an Operator, we create a resource called a **Subscription**.

A Subscription tells Operator Lifecycle Manager (OLM) which Operator we want to install, where to retrieve it from, and how updates should be handled.

Let's create a file called `subscription.yaml`.

```yaml
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: postgresql-operator
spec:
  name: postgresql-operator
  channel: stable
  source: example-operators
  sourceNamespace: openshift-marketplace
  installPlanApproval: Automatic
```

We would then apply the configuration:

```shell
oc apply -f subscription.yaml
```

OLM would handle the installation of the Operator, including its controller and any required Custom Resource Definitions (CRDs).

openshift-operator-installation-process.png

We could then inspect the installation using:

```shell
oc get csv
```

A **ClusterServiceVersion (CSV)** contains information about an Operator version, including its installation status.

---

# 5. Configuring an Operator

Now that the fictional PostgreSQL Operator has been installed, we can start using it by creating a Custom Resource. 

Let's imagine that our Operator introduces a resource type called `PostgreSQL`.

Rather than manually creating Deployments, Services, and persistent storage, we simply describe our desired database configuration.

Let's create a file called `postgresql.yaml`.

```yaml
apiVersion: example.com/v1
kind: PostgreSQL
metadata:
  name: app-one-database
spec:
  replicas: 3
  version: "16"
  storage: 5Gi
  backups:
    enabled: true
```

We are requesting a PostgreSQL database with:

- Three database instances.
- PostgreSQL version 16.
- 5 GiB of storage.
- Automated backups.

We would then apply the configuration:

```shell
oc apply -f postgresql.yaml
```

The Operator's controller would detect our Custom Resource and begin creating the necessary Kubernetes resources.

openshift-postgresql-operator-reconciliation.png

## Step 2. Understanding Reconciliation

The Operator doesn't simply create our database and stop working. It continuously monitors the resources it manages and works towards maintaining our desired state.

If a database instance fails, the Operator can take action to restore it. If we change the configuration of our Custom Resource, the Operator can adjust the underlying resources accordingly.

This process is known as **reconciliation**.

## Step 3. Connecting Our Application

Our Flask application could now communicate with PostgreSQL through an internal Service created by the Operator.

openshift-flask-postgresql-operator-architecture.png

```text
OpenShift Project
│
├── Flask Application
│   ├── Deployment
│   ├── Service
│   └── Route
│
├── PostgreSQL Custom Resource
│
└── Operator-managed Resources
    ├── PostgreSQL Pods
    ├── Services
    ├── Persistent Storage
    └── Secrets
```

Our Flask application remains responsible for its own application logic, while the Operator handles the administrative tasks associated with our database.

This is the advantage of using Operators. Instead of manually managing complex infrastructure, we describe what we want and allow a specialized controller to manage it for us.

---

# What's Next?

Continue on: [[Kubernetes - Hands-on Istio Practice 11 (optional)]]