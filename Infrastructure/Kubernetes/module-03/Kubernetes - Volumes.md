---
icon: LiFolder
---
# Table of Contents

1. [[#Overview|Overview]]
2. [[#Introduction|Introduction]]
3. [[#Understanding Volumes|Understanding Volumes]]
4. [[#Types of Kubernetes Volumes|Types of Kubernetes Volumes]]
5. [[#Creating Our First Volume|Creating Our First Volume]]
6. [[#Writing and Reading Files|Writing and Reading Files]]
7. [[#What's Next?|What's Next?]]

---

# Overview

![[undraw_file-manager_ivlr.svg|380]]

In this lesson, we'll explore **Kubernetes Volumes**, which allow containers to store and access files through directories.

We'll look at different types of Volumes, understand when they're useful, and create our first temporary directory using `emptyDir`.

---

# Introduction

![[Infrastructure/Kubernetes/res/svg/resources/labeled/vol.svg]]

Until now, we've mainly worked with environment variables to provide information to our containers. But what if our application needs to store files?

For example, imagine our `app-one` application needs somewhere to store temporary reports, uploaded files, or cached information.

Containers have their own filesystem, but files stored in their writable layer are generally lost when the container is replaced.

Kubernetes provides **Volumes** to help manage storage independently of a container's writable filesystem.

---

# Understanding Volumes

A **Volume** is a storage location that Kubernetes makes available to containers inside a Pod. It allows applications to read, write, and store files in a specific directory.

For example, we can create a Volume and make it accessible through `/app/data` inside our container. Our application can then save and retrieve files from that directory.

To accomplish this, Kubernetes uses two configurations:
- `volumes` defines the storage available to the Pod.
- `volumeMounts` specifies where that storage appears inside a container.

However, **different Volume types have different lifetimes**. Some store files temporarily and lose them when the Pod is removed, while others can preserve files even after the Pod is deleted.

---

# Types of Kubernetes Volumes

Kubernetes supports several types of Volumes depending on what we want to store and how long the information should remain available.

Here are some common examples:

|Volume Type|Description|
|---|---|
|`emptyDir`|Creates temporary storage for a Pod|
|`hostPath`|Mounts a file or directory from the Node's filesystem|
|`configMap`|Makes ConfigMap values available as files|
|`secret`|Makes Secret values available as files|
|`persistentVolumeClaim`|Connects a Pod to persistent storage through a claim|

Let's look at a few examples.

|Scenario|Purpose|Volume|
|---|---|---|
|PDF reports|Temporary files|`emptyDir`|
|Image processing|Temporary uploads|`emptyDir`|
|Caching|Reuse data|`emptyDir`|
|Profile pictures|Keep uploaded files|`persistentVolumeClaim`|
|App settings|Configuration files|`configMap`|
|API keys|Sensitive files|`secret`|

> [!NOTE] ConfigMaps and Secrets as Volumes  
> We've already worked with ConfigMaps and Secrets in our previous lesson.
> 
> Both can also be mounted as files rather than provided through environment variables. These Volumes are intended for configuration, not general-purpose file storage.

For our first exercise, we'll use `emptyDir` because it requires no additional storage resources or configuration.

---

# Creating Our First Volume

Let's create our first Volume using `emptyDir`. This gives our `app-one` container a temporary directory where it can store files.

When Kubernetes starts the Pod, it creates an empty Volume and makes it available inside the container at `/app/data`. **We don't need to create this directory manually.** Kubernetes makes it available when mounting the Volume.

Open `app-one/deployment.yaml` and add the following configuration inside the Pod template:

``` yaml
spec:
  template:
    spec:
      containers:
        - name: app-one
          image: my-name/app-one:1.3

          volumeMounts:
            - name: app-data
              mountPath: /app/data

      volumes:
        - name: app-data
          emptyDir: {}
```

Keep your existing Deployment settings and use your actual image name.
Our container can now read and write files inside `/app/data`.

Let's break down what's happening:

| Field                  | Description                                    |
| ---------------------- | ---------------------------------------------- |
| `volumes`              | Tells Kubernetes to create storage for the Pod |
| `name: app-data`       | Gives the Volume a name                        |
| `emptyDir: {}`         | Creates an empty, temporary Volume             |
| `volumeMounts`         | Connects the Volume to our container           |
| `mountPath: /app/data` | Makes the Volume accessible at `/app/data`     |

**Why do we use** `app-data` **twice?**

The first `app-data` defines the Volume's name. The second references that same Volume so Kubernetes knows which storage to mount into our container.

**Who creates** `/app/data`**?**

Kubernetes prepares the mount location inside the container. If `/app/data` doesn't already exist, Kubernetes makes it available automatically. Files written there are stored in our `emptyDir` Volume.

> [!NOTE] Replicas and Volumes  
> For this exercise, use a single replica of `app-one`. Each Pod gets its own separate `emptyDir` Volume, so files aren't shared between replicas.
> 
> The files survive container restarts within the same Pod but disappear when that Pod is removed.

---

# Writing and Reading Files

Let's explore the new directory.

First, check that it exists:

``` shell
kubectl exec deployment/app-one -- ls -la /app/data
```

The directory should initially be empty, apart from the standard directory entries.

Now let's create a file inside it:

``` shell
kubectl exec deployment/app-one -- sh -c 'echo "Hello from Kubernetes!" > /app/data/message.txt'
```

This command executes inside our container and writes a message into `message.txt`.

We can list the directory again:

``` shell
kubectl exec deployment/app-one -- ls /app/data
```

Expected output:

```
message.txt
```

Let's read the file:

``` shell
kubectl exec deployment/app-one -- cat /app/data/message.txt
```

Expected output:

``` text
Hello from Kubernetes!
```

We've successfully created a Volume, written a file into it, and retrieved its contents.

---

## What Happens When the Pod Is Deleted?

Let's see what happens when Kubernetes replaces our Pod.

Run:

``` shell
kubectl rollout restart deployment/app-one
```

Wait for the new Pod to become ready:

``` shell
kubectl rollout status deployment/app-one
```

Now check the directory again:

``` shell
kubectl exec deployment/app-one -- ls -la /app/data
```

Our `message.txt` file is gone!

This happens because the Deployment created a replacement Pod with a new `emptyDir` Volume.

> [!IMPORTANT] Volume Lifetime  
> An `emptyDir` Volume survives container restarts within the same Pod, but its data is deleted when the Pod is removed.
> 
> This makes it suitable for temporary information, but not databases, important uploads, or other files we need to preserve.

---

# Optional: Using Volumes for Secrets

So far, we've used an `emptyDir` Volume to store temporary files. However, Kubernetes also supports **Secret Volumes**, which allow applications to access sensitive information through files instead of environment variables.

For example, we could mount our existing Kubernetes Secret into a directory called `/app/secrets`:

``` yaml
volumeMounts:
  - name: app-secrets
    mountPath: /app/secrets
    readOnly: true

volumes:
  - name: app-secrets
    secret:
      secretName: app-one-secret
```

Kubernetes would automatically create files inside `/app/secrets`, using the keys from our Secret as filenames. 

Try accessing it after applying it:

``` shell
kubectl apply -f deployment.yaml
kubectl exec deployment/app-one -- ls /app/secrets
```

Our Flask application could then read the API key directly from that file instead of using `os.getenv()`.

``` python
from pathlib import Path

api_key = Path("/app/secrets/API_KEY").read_text()
```

Although the `secret.yaml` file exists within the secrets folder, it is still possible to read with

``` shell
kubectl exec deployment/app-one -- cat /app/secrets/API_KEY
```

Showcasing again how this has yet to be encrypted.

> [!IMPORTANT] Secret Volumes  
> We don't mount the original `secret.yaml` file from our computer. Instead, Kubernetes uses the Secret resource we've already created in the cluster.
> 
> Secret Volumes are mounted read-only and are intended for providing sensitive information to applications, not for storing temporary files like `emptyDir`.

---

# What's Next?

Let's practice the secret management with a hands-on approach.

Continue on: [[Infrastructure/Kubernetes/module-03/Kubernetes - Hands-On Managing Secrets Practice 07]]