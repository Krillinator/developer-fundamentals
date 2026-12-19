---
icon: LiKey
---
# Table of Contents

1. [[#Overview|Overview]]
2. [[#Introduction|Introduction]]
3. [[#Understanding ConfigMaps|Understanding ConfigMaps]]
4. [[#Creating Our First ConfigMap|Creating Our First ConfigMap]]
5. [[#Using ConfigMaps in Deployments|Using ConfigMaps in Deployments]]
6. [[#Managing Configuration Changes|Managing Configuration Changes]]
7. [[#Understanding Secrets|Understanding Secrets]]
8. [[#Creating Our First Secret|Creating Our First Secret]]
9. [[#Using Secrets in Deployments|Using Secrets in Deployments]]
10. [[#Mounting Configuration as Files|Mounting Configuration as Files]]
11. [[#What's Next?|What's Next?]]

---

# Overview

![[undraw_folder-files_5www.svg|401]]

We've learned how Kubernetes manages our applications through Deployments, Scaling, and Rolling Updates.

In this lesson, we'll explore **ConfigMaps and Secrets**, which allow us to manage application configuration separately from our code and container images.

---

# Introduction

Imagine our `app-one` application displays the message `"Hello World!"`. What if we wanted to display a different message in development and production?

We could change the message directly in our Python code, rebuild the Docker image, and deploy it again. However, this becomes inconvenient when we have multiple environments or frequently changing settings.

Instead, we can use **environment variables** to configure our application without modifying its code.

For example, our Flask application could read a message from an environment variable:

``` python
import os
from flask import Flask

app = Flask(__name__)

@app.route("/")
def index():
    message = os.getenv("MESSAGE", "Hello World!")
    return message
```

Here, `os.getenv()` reads the `MESSAGE` environment variable. If it doesn't exist, the application uses `"Hello World!"` as its default value.

Kubernetes provides two resources for managing these values: **ConfigMaps** and **Secrets**.

For preparation of the coming steps, add the above changes to the `app.py` file, then build and publish the changes to an image registry.

---

# Understanding ConfigMaps

![[Infrastructure/Kubernetes/res/svg/resources/labeled/cm.svg]]

A **ConfigMap** stores non-sensitive configuration as key-value pairs. Instead of hardcoding values into our application or Deployment, we can store them separately and provide them to our Pods when they run.

For example, we might want our application to behave differently depending on its environment:

| Key         | Development (testing)   | Production (live)      |
| ----------- | ----------------------- | ---------------------- |
| `MESSAGE`   | Hello from Development! | Welcome to Production! |
| `APP_ENV`   | development             | production             |
| `LOG_LEVEL` | DEBUG                   | WARNING                |

The application code stays the same. Only the configuration changes.

ConfigMaps can also be shared by multiple Deployments within the same namespace, making it easier to maintain consistent settings across applications.

> [!IMPORTANT] ConfigMaps  
> ConfigMaps are intended for **non-sensitive information**, such as application messages, feature settings, and environment names.
> 
> Passwords, API keys, and other credentials should be stored using Secrets instead.

---

# Creating Our First ConfigMap

There are several ways to create a ConfigMap. Since we've been working with declarative Kubernetes configurations, we'll start by creating a YAML file.

Inside our `app-one` directory, create a file named `configmap.yaml`:

``` yaml
apiVersion: v1
kind: ConfigMap

metadata:
  name: app-one-config

data:
  MESSAGE: "Hello from Kubernetes!"
  APP_ENV: "development"
```

The `data` section contains our configuration values. Each entry consists of a key and a string value that our application can access.

Apply the configuration:

``` shell
kubectl apply -f configmap.yaml
```

We can now list the ConfigMaps in our namespace:

``` shell
kubectl get configmaps
```

> [!NOTE] Default ConfigMap  
> You may notice a ConfigMap named `kube-root-ca.crt`. Kubernetes automatically creates this ConfigMap to provide Pods with the cluster's root CA certificate, allowing them to verify the Kubernetes API server's identity when using HTTPS.

To inspect the configuration we just created:

``` shell
kubectl describe configmap app-one-config
```

Notice that Kubernetes stores our configuration independently of the Deployment. Creating a ConfigMap doesn't automatically make its values available inside our containers.

---

# Using ConfigMaps in Deployments

Now that we've created our ConfigMap, we need to tell our Deployment how to use it.

Open `app-one/deployment.yaml` and locate the container configuration. We'll introduce an `env` section that references our ConfigMap.

``` yaml
containers:
  - name: app-one
    image: my-name/app-one:1.1

    env:
      - name: MESSAGE
        valueFrom:
          configMapKeyRef:
            name: app-one-config
            key: MESSAGE
```

The `env` section defines an environment variable named `MESSAGE`. Instead of providing its value directly, `valueFrom` tells Kubernetes to retrieve it from the `MESSAGE` key inside `app-one-config`.

When Kubernetes starts the container, it provides this value as an environment variable that our Python application can read using `os.getenv("MESSAGE")`.

Apply the updated Deployment:

``` shell
kubectl apply -f deployment.yaml
```

Because we changed the Deployment's Pod template, Kubernetes performs a Rolling Update and creates new Pods with the environment variable configured.

We can verify the environment variable inside a running Pod:

``` shell
kubectl exec deployment/app-one -- printenv MESSAGE
```

> [!TIP]- Exploring Container Environment Variables  
> Let's take a closer look at the environment variables available inside our `app-one` container:
> 
> ```
> kubectl exec deployment/app-one -- printenv
> ```
> 
> Notice our `MESSAGE` variable alongside many others. Some come from the Docker image, such as `PYTHON_VERSION`, `GPG_KEY`, and `PYTHON_SHA256`, while others are automatically provided by Kubernetes, such as `APP_TWO_SERVICE_HOST`.
> 
> **Take a moment to explore the output.** Can you identify which variables come from our ConfigMap, the container image, and Kubernetes itself?

---

# Managing Configuration Changes

One advantage of ConfigMaps is that we can update configuration without rebuilding our Docker image.

For example, let's change our message in `configmap.yaml`:

``` yaml
data:
  MESSAGE: "Our configuration has changed!"
  APP_ENV: "development"
```

Apply the updated ConfigMap:

``` shell
kubectl apply -f configmap.yaml
```

However, there's something important to understand: **environment variables are set when the container starts**.

Try this out first:

``` shell
kubectl exec deployment/app-one -- printenv MESSAGE
```

**What happened?**
Updating a ConfigMap doesn't automatically change environment variables inside existing containers. We need to replace or restart those Pods to load the new values.

We can trigger a Rolling Update using:

``` shell
kubectl rollout restart deployment/app-one
```

Once the rollout completes, the new Pods will receive the updated configuration.

> [!NOTE] Manual Restarts vs Production  
> Manually restarting Deployments is perfectly fine for learning, personal projects, and development environments. However, in production, we generally want configuration changes to be handled automatically and consistently with checksums.
> 

---

# Understanding Secrets

Some configuration values shouldn't be stored in ordinary ConfigMaps. Imagine our application needs an API key to communicate with an external service, this is sensitive information!

We wouldn't want to hardcode that key into our Python application either or publish it inside our Docker image as it introduces security risks.

Kubernetes provides **Secrets**, which work similarly to ConfigMaps but are intended for sensitive information such as passwords, API keys, and authentication credentials.

|ConfigMap|Secret|
|---|---|
|Non-sensitive configuration|Sensitive configuration|
|Application settings|Passwords and API keys|
|Stored as readable strings|Values commonly represented using Base64|
|Available through environment variables or volumes|Available through environment variables or volumes|

Although Secrets use Base64 encoding for their `data` values, **Base64 is not encryption**. Anyone who can retrieve the Secret's contents may be able to decode them.

> [!IMPORTANT]- Secrets Aren't Automatically Secure, Why Use Them?  
> Their values are Base64-encoded, which means anyone who can read them can easily decode them. 
> 
> So why use Secrets? 
> The main benefit is **separation of concerns and access control**. Instead of storing passwords directly in our application code or Deployment, we store them in a separate Kubernetes resource. This allows us to control who can access sensitive information independently of our application configuration.
> 
> Think of Secrets as a way to **manage and restrict access to sensitive information**, rather than a way to encrypt it automatically.

---

# Creating Our First Secret

Let's create a Secret containing a fictional API key. Just like ConfigMaps, Secrets can be defined using a YAML file and applied declaratively.

Inside our `app-one` directory, create a file named `secret.yaml`:

``` yaml
apiVersion: v1
kind: Secret

metadata:
  name: app-one-secret

type: Opaque

stringData:
  API_KEY: "example-api-key-123"
```

The `Opaque` type is the default Secret type, allowing us to store arbitrary key-value data. The `stringData` field lets us provide ordinary text without manually encoding it into Base64. Kubernetes converts these values into the Secret's `data` representation.

Apply our configuration:

``` shell
kubectl apply -f secret.yaml
```

We can now list the Secrets in our namespace:

``` shell
kubectl get secrets
```

To inspect the Secret we just created:

``` shell
kubectl describe secret app-one-secret
```

Notice that Kubernetes displays the key names and their sizes, but doesn't print the actual values.

We can also retrieve its YAML:

``` shell
kubectl get secret app-one-secret -o yaml
```

You'll notice that the `API_KEY` value appears Base64-encoded under `data`, rather than as ordinary text.

> [!WARNING] Example Credentials  
> This example uses a fictional API key. Avoid placing real credentials in YAML files that may be committed to version control. For production environments, use an appropriate secret-management workflow.

---

# Using Secrets in Deployments

Just like ConfigMaps, Secrets can be provided to our containers through environment variables.

Open `app-one/deployment.yaml` and add another environment variable:

``` yaml
env:
  - name: API_KEY
    valueFrom:
      secretKeyRef:
        name: app-one-secret
        key: API_KEY
```

The `secretKeyRef` field tells Kubernetes to retrieve the value from our Secret and provide it to the container as `API_KEY`.

Our Flask application can now access it using:

``` python
api_key = os.getenv("API_KEY")
```

This allows the application to use sensitive configuration without embedding the credential directly into its source code or Docker image.

> [!NOTE] ConfigMaps vs Secrets  
> Both resources use a similar structure. The main difference is whether we reference them using `configMapKeyRef` or `secretKeyRef`.
> 
> Applications should never print sensitive values to logs or expose them through HTTP responses.

---

# Verifying The Configuration in the Browser

Now that we've configured our application to use ConfigMaps and Secrets, let's verify that everything works as expected.

First, make sure our updated Deployment has finished its Rolling Update:

``` shell
kubectl rollout status deployment/app-one
```

Next, we'll use **port-forwarding** to temporarily access our application from our computer:

``` shell
kubectl port-forward deployment/app-one 5000:5000
```

Open your browser and visit [**http://localhost:5000**](http://localhost:5000). You should see the message provided by our ConfigMap, confirming that Kubernetes has successfully passed the configuration to our application.

![[kubernetes-secrets-displaying-through-env-results-browser.png]]

We have now verified that our secret exists and that it is not encrypted by default.

> [!IMPORTANT]- What If We Don't Want To Reveal The Secret But Confirm Its Existence?  
> Our application can access the `API_KEY` environment variable, but we shouldn't display sensitive information in the browser. To verify that the variable exists without revealing its value, run:
> 
> ``` shell
> kubectl exec deployment/app-one -- sh -c 'test -n "$API_KEY" && echo "API_KEY is configured"'
> ```
> 
> If everything is configured correctly, you'll see `API_KEY is configured`.

---

# Securing Kubernetes Secrets

We've learned that Kubernetes Secrets separate sensitive information from our application code. However, **Base64 encoding is not encryption**, meaning additional security measures are needed to protect credentials.

Let's explore some common approaches.

* ***RBAC** controls who can access Kubernetes resources and what actions they can perform. For example, developers might be allowed to manage Deployments without having direct permission to read Secrets.

* **Encryption at Rest** protects Secret values while they're stored in **etcd**, preventing someone with access to the stored data from simply decoding them. This protection must be configured.
  
* **Sealed Secrets** allows us to encrypt Kubernetes Secret manifests before committing them to Git. A controller inside the cluster decrypts them and creates ordinary Kubernetes Secrets.
  
* **SOPS** (Secrets OPerationS) encrypts sensitive values inside configuration files such as YAML and JSON. This allows us to store encrypted credentials in Git while keeping the rest of the configuration readable.
  
* **External Secrets Operator (ESO)** retrieves credentials from external services such as HashiCorp Vault or AWS Secrets Manager. Kubernetes can then create and update Secrets without requiring credentials to be stored directly in our YAML files.
  
* **Secrets Store CSI Driver** allows applications to access credentials from external secret managers as mounted files. This is particularly useful for TLS certificates, private keys, and other file-based configuration.

> [!IMPORTANT] Combining Security Measures  
> These approaches solve different problems and can be combined. For example, Sealed Secrets protects credentials in Git, while RBAC restricts access inside Kubernetes and encryption at rest protects stored data.
> 
> No single approach guarantees complete security.

---

# What's Next?

Now that we understand how ConfigMaps and Secrets separate configuration from application code, it's time to put them into practice for `app-two`.

Continue on: [[Infrastructure/Kubernetes/module-03/Kubernetes - Hands-On Config Maps & Secrets Practice 06]]