---
icon: ☑
---
# Knowledge Check

Test your understanding of: 
* OpenShift
* BuildConfigs
* ImageStreams
* Custom Resources
* Operators
* Istio

Choose the correct answer for each question. Some questions may have more than one correct answer.

---

### 1. Understanding OpenShift Projects

**True or False?**
An OpenShift Project is built on a Kubernetes Namespace, allowing us to organize resources such as Pods, Deployments, and Services within the same logical environment.

- [ ] True
- [ ] False

---

### 2. Understanding OpenShift Routes

We have deployed `app-one` and created a Kubernetes Service called `app-one-service`.

Which OpenShift resource can expose this Service externally through an HTTP or HTTPS hostname?

- [ ] ConfigMap
- [ ] Route
- [ ] BuildConfig
- [ ] ImageStream

---

### 3. Understanding BuildConfigs

Consider the following configuration:

```yaml
apiVersion: build.openshift.io/v1
kind: BuildConfig
metadata:
  name: app-one-build
spec:
  source:
    type: Git
    git:
      uri: https://github.com/example/app-one.git
  strategy:
    type: Source
    sourceStrategy:
      from:
        kind: ImageStreamTag
        name: python:latest
        namespace: openshift
```

Which build strategy is being used?

- [ ] Docker Strategy
- [ ] Source-to-Image (S2I) Strategy
- [ ] Custom Strategy
- [ ] Rolling Update Strategy

---

### 4. Understanding Build Triggers

We want OpenShift to automatically start a new Build whenever we push code to our GitHub repository.

Which BuildConfig trigger should we configure?

- [ ] ImageChange
- [ ] ConfigChange
- [ ] GitHub Webhook
- [ ] HorizontalPodAutoscaler

---

### 5. Understanding ImageStreams

We build a new version of `app-one` and push it using the same tag, `app-one:latest`.

**Which two statements are correct? Select all that apply.**

- [ ] The `latest` tag can point to a different image after the push.
- [ ] The new image has a digest identifying its exact contents.
- [ ] ImageStreams store the actual container image layers.
- [ ] Every image pushed with the `latest` tag must have the same digest.
- [ ] ImageStreams automatically restart every Pod in the cluster.

---

### 6. Understanding Custom Resources

Consider the following YAML:

```yaml
apiVersion: example.com/v1
kind: Database
metadata:
  name: app-database
spec:
  replicas: 3
```

What must exist in the cluster before Kubernetes can accept this resource?

- [ ] A BuildConfig named `Database`.
- [ ] A CustomResourceDefinition (CRD) defining the `Database` resource type.
- [ ] An ImageStream named `app-database`.
- [ ] A Kubernetes Service named `Database`.

---

### 7. Understanding Operators

We install a PostgreSQL Operator and create a Custom Resource describing a database.

**Which two statements are correct? Select all that apply.**

- [ ] The Operator can create and manage Kubernetes resources such as StatefulSets, Services, and storage.
- [ ] The Operator eliminates the need for Kubernetes Pods.
- [ ] The Operator's controller can reconcile the database's actual state with its desired state.
- [ ] Every Operator automatically creates exactly the same Kubernetes resources.
- [ ] Operators can only run in OpenShift, not standard Kubernetes.

---

### 8. Understanding OperatorHub

We want to install an Operator that automates PostgreSQL database management in OpenShift.

Where would we typically discover and install an available Operator through the OpenShift web console?

- [ ] ImageStreams
- [ ] OperatorHub
- [ ] BuildConfigs
- [ ] Kubernetes Scheduler

---

### 9. Understanding Istio Traffic Management

We have two versions of our Ordering Service and want to gradually introduce version 2.

Our desired traffic distribution is:

| Version | Traffic |
|---|---|
| `ordering-v1` | 95% |
| `ordering-v2` | 5% |

Which Istio capability allows us to configure this distribution?

- [ ] Traffic shifting using weighted routing.
- [ ] Horizontal Pod Autoscaling.
- [ ] Creating a new ConfigMap for each user.
- [ ] Automatically increasing the number of worker Nodes.

---

### 10. Understanding Istio Security

Our application contains three microservices:
User Interface -> Ordering Service -> Inventory Service

We want to encrypt communication between services and prevent the User Interface from directly accessing the Inventory Service.

**Which two Istio capabilities should we use? Select all that apply.**

- [ ] Mutual TLS (mTLS)
- [ ] Authorization policies
- [ ] BuildConfig triggers
- [ ] ImageStreams
- [ ] ReplicaSets

---

**See how you did below.**

> [!SUCCESS]- Quiz Answers
>
> ### 1. Understanding OpenShift Projects
>
> - [x] True
> - [ ] False
>
> An **OpenShift Project** is built on a Kubernetes Namespace and provides a way to organize and manage related resources.
>
> Projects also integrate with OpenShift's access control and management features.
>
> ---
>
> ### 2. Understanding OpenShift Routes
>
> - [ ] ConfigMap
> - [x] Route
> - [ ] BuildConfig
> - [ ] ImageStream
>
> An OpenShift **Route** exposes a Kubernetes Service externally through a hostname.
>
> Routes commonly support HTTP and HTTPS traffic, making applications accessible outside the cluster.
>
> ---
>
> ### 3. Understanding BuildConfigs
>
> - [ ] Docker Strategy
> - [x] Source-to-Image (S2I) Strategy
> - [ ] Custom Strategy
> - [ ] Rolling Update Strategy
>
> The configuration specifies:
>
> ```yaml
> strategy:
>   type: Source
> ```
>
> This indicates the **Source-to-Image (S2I)** strategy.
>
> S2I uses a builder image, such as Python, to build an application directly from source code without requiring a Dockerfile.
>
> ---
>
> ### 4. Understanding Build Triggers
>
> - [ ] ImageChange
> - [ ] ConfigChange
> - [x] GitHub Webhook
> - [ ] HorizontalPodAutoscaler
>
> A **GitHub Webhook** can notify OpenShift when code is pushed to a repository, triggering a new Build.
>
> The webhook must be configured in both GitHub and the BuildConfig.
>
> An **ImageChange** trigger instead responds to changes in a referenced container image.
>
> ---
>
> ### 5. Understanding ImageStreams
>
> - [x] The `latest` tag can point to a different image after the push.
> - [x] The new image has a digest identifying its exact contents.
> - [ ] ImageStreams store the actual container image layers.
> - [ ] Every image pushed with the `latest` tag must have the same digest.
> - [ ] ImageStreams automatically restart every Pod in the cluster.
>
> **Image tags** are movable references, meaning `latest` can point to a newer image over time.
>
> An **image digest** identifies exact image contents, while an **ImageStream** tracks image references rather than storing the images themselves.
>
> Image updates can trigger automation, but the appropriate triggers must be configured.
>
> ---
>
> ### 6. Understanding Custom Resources
>
> - [ ] A BuildConfig named `Database`.
> - [x] A CustomResourceDefinition (CRD) defining the `Database` resource type.
> - [ ] An ImageStream named `app-database`.
> - [ ] A Kubernetes Service named `Database`.
>
> A **CRD** registers a new resource type with the Kubernetes API.
>
> Once installed, Kubernetes can recognize resources such as `Database`, provided they follow the CRD's schema.
>
> However, a **Custom Controller** is still needed to perform the application-specific management tasks.
>
> ---
>
> ### 7. Understanding Operators
>
> - [x] The Operator can create and manage Kubernetes resources such as StatefulSets, Services, and storage.
> - [ ] The Operator eliminates the need for Kubernetes Pods.
> - [x] The Operator's controller can reconcile the database's actual state with its desired state.
> - [ ] Every Operator automatically creates exactly the same Kubernetes resources.
> - [ ] Operators can only run in OpenShift, not standard Kubernetes.
>
> An **Operator** automates application-specific tasks using Custom Resources and Controllers.
>
> For example, a PostgreSQL Operator may create StatefulSets, Services, Secrets, and storage resources based on a Custom Resource.
>
> Operators don't replace Kubernetes resources. They automate their management, and their exact capabilities depend on their implementation.
>
> ---
>
> ### 8. Understanding OperatorHub
>
> - [ ] ImageStreams
> - [x] OperatorHub
> - [ ] BuildConfigs
> - [ ] Kubernetes Scheduler
>
> **OperatorHub** is a catalog in OpenShift that allows developers to discover and install Operators.
>
> For example, we could install a PostgreSQL Operator that automates database deployment, configuration, and maintenance.
>
> ---
>
> ### 9. Understanding Istio Traffic Management
>
> - [x] Traffic shifting using weighted routing.
> - [ ] Horizontal Pod Autoscaling.
> - [ ] Creating a new ConfigMap for each user.
> - [ ] Automatically increasing the number of worker Nodes.
>
> Istio supports **weighted traffic routing**, allowing us to distribute requests between different service versions.
>
> For example, we could initially direct **5% of traffic** to a new version and gradually increase it to 100%.
>
> This approach is commonly used for **canary deployments**.
>
> ---
>
> ### 10. Understanding Istio Security
>
> - [x] Mutual TLS (mTLS)
> - [x] Authorization policies
> - [ ] BuildConfig triggers
> - [ ] ImageStreams
> - [ ] ReplicaSets
>
> **Mutual TLS (mTLS)** encrypts communication and verifies service identities.
>
> **Authorization policies** determine which services are allowed to communicate.
>
> Together, these capabilities help secure communication between microservices.
>
> ---
>
> **Passing grade: 80% (at least 8 out of 10 correct)**

Continue on: [[TBD]]