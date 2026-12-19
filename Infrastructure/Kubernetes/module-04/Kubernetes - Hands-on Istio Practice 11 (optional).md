---
icon: LiTestTubeDiagonal
---
# Overview

![[lab-image.jpg]]

In this hands-on module, we'll explore **Istio** and how it manages, secures, and monitors network communication between applications through a **Service Mesh**.

Read more: https://istio.io/latest/docs/overview/what-is-istio/

---

# Introduction

Kubernetes provides Services to make applications accessible over a network. However, as more applications are introduced, managing communication between them becomes increasingly complex.

Rather than implementing encryption, traffic policies, and network monitoring within each application, these responsibilities can be handled by a **Service Mesh**.

---

# 1. Understanding Service Mesh

A **Service Mesh** is an infrastructure layer that manages communication between applications. Istio is a free and open-source implementation of this concept.

| Without a Service Mesh | With a Service Mesh |
|---|---|
| Application-managed encryption | Managed encryption (mTLS) |
| Basic traffic distribution | Advanced traffic routing |
| Application-managed retries | Configurable retries |
| Individual network monitoring | Centralized network monitoring |

A Kubernetes Service provides a stable network address for accessing Pods, while a Service Mesh provides additional control over how network traffic is handled.

---

# 2. Control Plane & Data Plane

Istio's architecture is divided into two main parts: the **Control Plane** and the **Data Plane**.

| Component | Responsibility |
|---|---|
| Control Plane | Manages and configures network proxies |
| Data Plane | Handles network traffic |
| Envoy Proxy | Routes, monitors, and secures requests |

In a sidecar-based configuration, an Envoy proxy runs alongside the application container within the same Pod. Network traffic passes through the proxy, allowing Istio to manage communication without modifying the application code.

The Control Plane (`istiod`) is responsible for distributing configuration to these proxies.

---

# 3. Exploring Istio in OpenShift

Let's investigate whether Istio is available within the OpenShift Developer Sandbox.

```shell
oc api-resources --api-group=networking.istio.io
```

Several Custom Resources associated with Istio are available:

| Custom Resource | Responsibility |
|---|---|
| VirtualService | Configures traffic routing |
| DestinationRule | Defines traffic policies |
| Gateway | Manages traffic entering or leaving the mesh |
| ServiceEntry | Introduces additional services to the mesh |
| Sidecar | Configures sidecar proxies |

However, the existence of these resource types doesn't necessarily mean that Istio is running.

```shell
oc get istios -A
```

Expected result: `No resources found`.

Let's check whether it's possible to create an Istio instance instead:

```shell
oc auth can-i create istios.sailoperator.io
```

The command returns `no`, meaning the necessary permissions are restricted within the Developer Sandbox.

---

# 4. Installing Istio..?

Although the Sandbox restricts the installation, let's explore what the process would normally look like.

> [!NOTE]
> The following is a simulated exercise that requires additional administrative permissions.

Navigate to **Ecosystem --> Software Catalog** and search for: 
	"Red Hat OpenShift Service Mesh 3".

Once installed, the Operator becomes responsible for provisioning and managing Istio.

Create a namespace for the Control Plane:

```shell
oc create namespace istio-system
```

Create a new file, `istio.yaml`:

```yaml
apiVersion: sailoperator.io/v1
kind: Istio
metadata:
  name: default
spec:
  namespace: istio-system
```

Apply the configuration:

```shell
oc apply -f istio.yaml
```

The Operator would detect the Custom Resource and provision the Istio Control Plane.

```shell
oc get pods -n istio-system
```

---

# 5. Connecting the Application

With Istio running, the Flask application (`app-one`) can be introduced to the Service Mesh through **sidecar injection**.

For an installation using the default injection label, enable automatic injection within the project:

```shell
oc label namespace PROJECT-NAME-dev istio-injection=enabled
```

Restart the Deployment to recreate the Pods:

```shell
oc rollout restart deployment/app-one
```

Inspect the Pods:

```shell
oc get pods
```

Expected result:

```text
NAME                     READY   STATUS
app-one-xxxxxxxx-xxxxx   2/2     Running
app-one-xxxxxxxx-xxxxx   2/2     Running
app-one-xxxxxxxx-xxxxx   2/2     Running
```

Notice that each Pod now contains two containers: the Flask application and the Envoy proxy (`istio-proxy`).

The proxy is responsible for handling network traffic according to the configuration provided by Istio.

---

# 6. Configuring Network Traffic

Let's introduce a five-second timeout for HTTP requests using a `VirtualService`.

Create a new file, `virtualservice.yaml`:

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: app-one
spec:
  hosts:
    - app-one
  http:
    - timeout: 5s
      route:
        - destination:
            host: app-one
            port:
              number: 5000
```

Apply the configuration:

```shell
oc apply -f virtualservice.yaml
```

Matching HTTP requests routed through the Service Mesh would now have a five-second timeout. If a request takes too long, the proxy can terminate it without requiring additional logic within the Flask application.

This is one of the advantages of a Service Mesh. Networking policies can be configured independently of the application itself.

---

# What's Next?

As we wrap up module 04 of Kubernetes, test your knowledge with a quiz.

Continue on: [[Kubernetes - Knowledge Check 07]]