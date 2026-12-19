---
icon: LiBook
---
# Table of Contents

1. [[#Overview|Overview]]
2. [[#Introduction|Introduction]]
3. [[#Common Security Methods (optional)|Common Security Methods (optional)]]
4. [[#Understanding Local Secrets|Understanding Local Secrets]]
5. [[#Protecting Sensitive Files with Git|Protecting Sensitive Files with Git]]
6. [[#Understanding File Permissions (optional)|Understanding File Permissions (optional)]]
7. [[#Where Should We Store API Keys?|Where Should We Store API Keys?]]
8. [[#How Kubernetes Stores Secrets|How Kubernetes Stores Secrets]]
9. [[#Understanding Encryption at Rest|Understanding Encryption at Rest]]
10. [[#Additional Security Measures|Additional Security Measures]]
11. [[#Exploring Encryption Later]]
12. [[#What's Next?|What's Next?]]

---

# Overview

![[undraw_vault_tyfh.svg|456]]

So, we've learned how Kubernetes uses **ConfigMaps and Secrets** to manage configuration separately from our application code. However, creating a Kubernetes Secret doesn't automatically guarantee that our sensitive information is secure, which we tested and found out during the debugging session.

In this lesson, we'll explore different ways of protecting sensitive information, how credentials are stored locally, and how Kubernetes protects Secrets using **encryption at rest**.

---

# Introduction

Imagine we've finished developing `app-one` and `app-two`. Both applications are running successfully in our Kubernetes cluster, and we're ready to upload our project to GitHub.

Our project currently looks something like this:

![[kubernetes-securing-secrets-directory-overview.png|234]]

There's a problem.

Our `secret.yaml` files contain API keys written as ordinary text:

![[kubernetes-securing-secrets-directory-problem-explained.png|700]]

We've already learned that Kubernetes Secrets use Base64 encoding, which isn't encryption.

But what about the original files stored on our computer? 
And what happens if we accidentally upload a real API key to GitHub? 
*Sounds quite catastrophic already!*

Before going forward with publishing our project, we need to understand how to protect sensitive information. This can be done in a multitude of ways and we covered this briefly in the last lesson. Let's revisit it.

---

# Common Security Methods (optional)

**So..**
There are several ways to protect sensitive information. Each method addresses a different security risk.

But to understand the different approaches better, I highly recommend checking out:
	[[PKI - Securing Secrets (theory)]]

---

# Understanding Local Secrets

Let's return to our `app-two` application.

Open `app-two/secret.yaml`:

``` yaml
apiVersion: v1
kind: Secret

metadata:
  name: app-two-secret

type: Opaque

stringData:
  API_KEY: "example-app-two-key-456"
```

Although this is a Kubernetes Secret manifest, it's still an ordinary YAML file stored on our computer.

The `stringData` field contains the API key in plaintext, meaning anyone who can read the file can see the value.

This is important because Kubernetes doesn't protect our local files. Its security mechanisms only apply after the information reaches the cluster.

> [!NOTE] Where Do API Keys Come From?  
> API keys are commonly issued by external services when we create an account, application, or integration.
> 
> For example, a payment service might generate an API key that our application uses to authenticate requests.
> 
> Kubernetes doesn't normally generate these API keys. Instead, it provides a way to make existing credentials available to our applications.

---

# Protecting Sensitive Files with Git

Git is a version control system that tracks changes to our project files.

When we upload a Git repository to GitHub, tracked files can become accessible to other people depending on the repository's permissions.

We generally want to commit our application code and Kubernetes configurations, but **not plaintext files containing real credentials**.

Inside the root of `kubernetes-practice-02/`, create a file named `.gitignore`.

Add the following:

``` text
# Local environment variables
.env
.env.*

# Plaintext Kubernetes Secrets
secret.yaml
```


We can now check which files Git would include (assuming we have a git repository initialized)

``` shell
git status
```

If Git is already initialized, our `secret.yaml` files should no longer appear as untracked files.


We can also check whether Git is ignoring a specific file:

``` shell
git check-ignore -v app-two/secret.yaml
```

This command shows which ignore rule matches the file.

> [!IMPORTANT]- What If the File Is Already Tracked?  
> `.gitignore` only affects untracked files. If we've already committed `secret.yaml`, adding it to `.gitignore` won't remove it from Git.
> 
> We can stop tracking the file while keeping our local copy:
> 
> ``` shell
> git rm --cached app-two/secret.yaml
> ```
> 
> However, this doesn't erase previous commits. If a real API key was exposed, it should be revoked or rotated.

> [!TIP]- Checking What Git Tracks  
> Try exploring the following commands:
> 
> ``` shell
> git status
> git ls-files
> git check-ignore -v app-one/secret.yaml
> ```
> 
> What's the difference between a file that exists on our computer and one that Git is tracking?

Although `.gitignore` helps prevent accidental commits, it doesn't protect the actual file.
Someone with sufficient access to our computer could still read `secret.yaml`.

---

# Understanding File Permissions (optional)

**File permissions** control who can access files and directories and what actions they're allowed to perform. They help prevent unauthorized users from reading, modifying, or executing files.

The three basic permissions are:

|Permission|Description|
|---|---|
|**Read**|Allows viewing a file's contents|
|**Write**|Allows modifying a file's contents|
|**Execute**|Allows running a file as a program or script|

Windows, Linux, and macOS all support file permissions, although they manage them differently.

For a more in-depth explanation of how permissions work on each operating system, see:

- [[Linux - Permissions]] - Learn about owners, groups, `rwx`, and commands such as `chmod` and `chown`. Also applies to basic macOS permissions.
- [[Windows - Permissions]] - Learn about Access Control Lists (ACLs), users, groups, and managing permissions through Windows.

---

# Where Should We Store API Keys?

So far, we've stored our API key directly inside `secret.yaml`. While this is convenient for learning, real projects often use different approaches to managing sensitive information.

For local development, a common option is to use a `.env` file, which stores environment variables such as:

``` text
API_KEY=my-local-api-key
```

The application can load these values without placing credentials directly in its source code. However, `.env` files still contain plaintext information and should therefore be excluded from Git and protected with appropriate file permissions.

For teams and production environments, credentials are often stored in dedicated **secret managers**. These services allow authorized applications and deployment systems to retrieve credentials without storing the actual values in Git. Another approach is to encrypt configuration files before committing them, using tools such as **SOPS** to protect sensitive values inside YAML files.

|Approach|Where is the actual credential stored?|
|---|---|
|Local `.env`|In a plaintext file on the computer|
|Local `secret.yaml`|In a plaintext Kubernetes manifest|
|SOPS-encrypted YAML|In an encrypted file, decryptable with an authorized key|
|Secret manager|In a dedicated credential storage service|

For our current exercises, we'll continue using fictional API keys while making sure our plaintext Secret files are excluded from Git.

---

# How Kubernetes Stores Secrets

We've protected our local files from accidental Git commits. But what happens when we apply a Secret to Kubernetes?

Take this command for example:

``` shell
kubectl apply -f app-two/secret.yaml
```

The request is sent to the **Kubernetes API server**, which processes the Secret and stores its data in Kubernetes' database, called **etcd**.

We can retrieve the Secret using:

``` shell
kubectl get secret app-two-secret -o yaml
```

The API returns the Secret's `data` values using Base64 encoding.

For example:

``` yaml
data:
  API_KEY: ZXhhbXBsZS1hcHAtdHdvLWtleS00NTY=
```

> [!NOTE] Kubernetes and etcd  
> **etcd** is a distributed key-value database used by Kubernetes to store cluster information, including Deployments, ConfigMaps, and Secrets.
> 
> The API server is responsible for reading and writing these resources.
> 
> Applications normally interact with Kubernetes through its API rather than accessing etcd directly.

---

# Understanding Encryption at Rest

To protect Secrets stored in Kubernetes' etcd database, we can use **encryption at rest**.

When enabled, the Kubernetes API server encrypts Secret data before storing it in etcd. When an authorized client requests the Secret, the API server decrypts it and returns the original data.

This happens automatically once encryption at rest is configured. We don't need to modify our `secret.yaml` or application code.

**What Does It Protect?**

|Situation|Protected?|
|---|---|
|Someone steals an encrypted etcd backup without the key|Yes|
|Someone reads our local `secret.yaml`|No|
|We accidentally publish an API key on GitHub|No|
|An authorized user retrieves the Secret|No|

Encryption at rest only protects **stored data**. It doesn't prevent credentials from being exposed through other methods.

Our Flask application still receives the original API key normally:

``` python
api_key = os.getenv("API_KEY")
```

> [!IMPORTANT] Encryption Must Be Enabled  
> Kubernetes doesn't necessarily encrypt Secrets in etcd by default. Encryption at rest must be configured on the API server.
> 
> We can also enable it in our **kind cluster**, but this requires additional configuration and encryption key management, which we'll leave for a future exercise.

---

# Additional Security Measures

In larger Kubernetes environments, teams often combine several approaches.

**Role-Based Access Control (RBAC)** restricts which users and service accounts can access Kubernetes resources. For example, a developer may be allowed to inspect Deployments without having permission to retrieve Secret values.

**SOPS** encrypts sensitive values inside configuration files. This makes it possible to store encrypted Kubernetes manifests in Git without exposing the original credentials.

**External Secrets Operator (ESO)** connects Kubernetes to external secret managers. It can retrieve credentials and synchronize them into Kubernetes Secrets.

**TLS** protects sensitive information while it travels over a network, rather than while it's stored on disk.

These approaches protect different parts of the system and are often combined.

> [!TIP]- Think About the Entire Journey  
> Consider the API key used by `app-two`.
> 
> 1. Where was the API key originally created?
>     
> 2. Where is it stored on our computer?
>     
> 3. Could it accidentally be uploaded to GitHub?
>     
> 4. What happens when Kubernetes receives it?
>     
> 5. Who should be allowed to retrieve it?
>     
> 
> Each question represents a different security concern.

---

# Exploring Encryption Later

Later in this module, we'll introduce an **optional hands-on lesson** where we'll explore how to manually encrypt and decrypt sensitive information using cryptographic tools. We'll investigate what **encryption at rest** actually means, how encryption keys are used to protect stored data, and what happens when someone attempts to access encrypted information without the correct key. This will help us understand the principles behind protecting sensitive data before exploring more advanced encryption mechanisms used by systems such as Kubernetes.

---

# What's Next?

Next, we'll explore **Kubernetes Volumes**, focusing on how containers can access and share files through directories.

We'll start with a simple example using `emptyDir`, a temporary directory that containers within the same Pod can share.

Continue on: [[Infrastructure/Kubernetes/module-03/Kubernetes - Volumes]]