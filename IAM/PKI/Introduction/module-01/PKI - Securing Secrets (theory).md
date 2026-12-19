---
icon: LiBook
---
# Table of Contents

- [[#Overview|Overview]]
- [[#Understanding Sensitive Information|Understanding Sensitive Information]]
- [[#Common Security Methods|Common Security Methods]]
- [[#Protecting Sensitive Information Locally|Protecting Sensitive Information Locally]]
	- [[#Restricting File Permissions]]
	- [[#Encrypting Local Files]]
- [[#Understanding Encryption at Rest|Understanding Encryption at Rest]]
- [[#Understanding Encryption in Transit|Understanding Encryption in Transit]]
- [[#Combining Security Methods|Combining Security Methods]]
- [[#Putting Everything Together|Putting Everything Together]]
- [[#What's Next?|What's Next?]]

---

# Overview

![[undraw_vault_tyfh.svg|471]]

Throughout software development, we work with **sensitive information**, including passwords, API keys, authentication tokens, and private cryptographic keys.

In this section, we'll explore common methods of protecting sensitive information, from securing files on our computer to encrypting data stored on servers and transmitted over networks.

We'll also learn why **different security methods are needed to protect information at different stages**.

---

# Understanding Sensitive Information

Imagine we're developing an application that communicates with an external service using an API key. The application then needs this key to authenticate itself, but we don't want unauthorized people to access it.

For example, we might store the key inside a local configuration file:

``` text
API_KEY=my-secret-api-key
```

Although this is convenient, the value is stored as **plaintext**, meaning anyone who can read the file can see the key. So if we accidentally upload the file to a public GitHub repository, we could expose our credentials to anyone. 

Similarly, if someone obtains a copy of an unencrypted database or backup, they may be able to retrieve sensitive information stored inside it.

Regardless of what has caused it, these situations demonstrate why protecting sensitive information requires more than simply keeping it separate from our application code.

---

# Common Security Methods

**So...** how do we actually protect sensitive information?

There are several methods, and each addresses a different security risk.

|Method|Purpose|Example|
|---|---|---|
|`**.gitignore**`|Prevents untracked sensitive files from being committed accidentally|Excluding `.env` and `secret.yaml`|
|**File Permissions**|Restricts which local users can access a file|`chmod 600 secret.yaml`|
|**File Encryption**|Encrypts file contents so they cannot be read without the decryption key|SOPS + age|
|**Secret Managers**|Securely store and manage credentials|HashiCorp Vault, AWS Secrets Manager|
|**Access Control (RBAC)**|Restricts which users or services can access resources|Limiting access to Kubernetes Secrets|
|**Encryption at Rest**|Protects information while it's stored|Encrypting database records or stored files|
|**Encryption in Transit**|Protects information while it travels over a network|TLS / HTTPS|

These approaches are not necessarily alternatives. They can be combined to protect information at different stages.

> [!IMPORTANT] Multiple Layers of Security  
> A file excluded by `.gitignore` is not encrypted. Similarly, encryption at rest on a server doesn't protect a plaintext file stored on the computer.
> 
> It's therefore important to consider **where sensitive information is stored, who can access it, and how it moves between systems**.

---

# Protecting Sensitive Information Locally

Let's begin with our own computer.

![[kubernetes-encryption-at-rest-problem-explained.png]]

During development, we often store configuration in files such as `.env`, `.yaml`, or `.json` which might contain sensitive information needed by our applications.

One of the most common security mistakes occurs during project collaboration, particularly when using version control systems. Sensitive files may accidentally be committed and published online, exposing confidential information to anyone who can access them. 

![[kubernetes-encryption-at-rest-problem-2-explained.png]]

One of the simplest precautions is creating a `.gitignore` file.

For example:

```
# Local environment variables
.env
.env.*

# Plaintext secrets
secret.yaml
```

However, `.gitignore` doesn't encrypt the files or remove information already committed to Git.

![[kubernetes-encryption-at-rest-problem-3-explained.png]]
*Git uses these rules to exclude matching untracked files from version control.*

If a real credential has been exposed, we should **revoke or rotate it**, even if we subsequently delete the file.

---
## Restricting File Permissions

Operating systems provide file permissions that control who can read, modify, or execute files.

On Linux and macOS, we can restrict access to a sensitive file using:

``` shell
chmod 600 secret.yaml
```

This allows the file owner to read and modify it while removing access for the group and others.
However, the contents remain plaintext. Someone with sufficient system privileges may still be able to read them.

---

## Encrypting Local Files

For stronger protection, we can encrypt sensitive files.

For example, **SOPS** can encrypt sensitive values inside YAML and JSON files, while **age** provides a way to encrypt data using cryptographic keys.

This allows us to store encrypted configuration files in Git without exposing their plaintext credentials, provided the decryption keys remain protected.

> [!NOTE] What About Password Managers?  
> Password managers and dedicated secret managers can also protect credentials.
> 
> Instead of storing every credential in a plaintext file, we can keep it in a protected system and retrieve it when needed.
> 
> The appropriate approach depends on whether we're working locally, collaborating with a team, or deploying applications to production.

---

# Understanding Encryption at Rest

**Encryption at rest** protects information while it's stored on a device or storage system, such as a database, hard drive, or backup. Without encryption, someone who gains access to the stored data may be able to read its contents. Encryption at rest prevents this by encrypting the information before or as it's written to storage.

When an authorized system needs the information, it can decrypt it using the appropriate key. Encryption at rest is commonly used for databases, storage volumes, backups, and application secrets. For example, Kubernetes can be configured to encrypt sensitive information before storing it in its **etcd database**.

> [!IMPORTANT] What Doesn't Encryption at Rest Protect?  
> If an application retrieves and decrypts a credential, that application can access the original value.
> 
> Similarly, someone with sufficient permissions may be able to retrieve decrypted information through an authorized service.
> 
> Encryption at rest primarily protects stored data against exposure, particularly when storage or backups are accessed without the necessary decryption keys.

---

# Understanding Encryption in Transit

Imagine entering a password into a website. The password must travel from our browser to the web server. Without a secure connection, someone able to intercept the communication might be able to read it.

This is why websites use **HTTPS**, which protects HTTP communication using TLS.

Once the secure connection is established, the browser and server can exchange encrypted application data. This may sound familiar as we partly covered it within:
	[[PKI - Digital Certificate & CSR]]

> [!NOTE] Encryption at Rest vs Encryption in Transit  
> **Encryption at rest** protects information while it's stored.
> 
> **Encryption in transit** protects information while it's being transmitted.
> 
> These methods address different risks and are commonly used together.

---

# Combining Security Methods

Let's return to our application and its API key.

We want to develop the application locally, upload its source code to GitHub, and eventually deploy it to a server.

At each stage, we need to consider a different security risk.

|Stage|Potential Risk|Protection|
|---|---|---|
|Local development|Someone accesses our credential files|File permissions, encryption|
|Version control|Credentials are accidentally committed|`.gitignore`, encrypted configuration|
|Credential storage|Unauthorized users retrieve credentials|Access control, secret managers|
|Server storage|Stored data or backups are exposed|Encryption at rest|
|Network communication|Sensitive data is intercepted|TLS / HTTPS|

For example, we might store our API key in a secret manager, restrict which applications can retrieve it, encrypt stored data, and use TLS when communicating with the service.

Even with these protections, the application must still handle the decrypted credential securely.

> [!IMPORTANT] Security Is a Shared Responsibility  
> No single security method guarantees complete protection.
> 
> A secure system typically combines encryption, access control, credential management, and careful application development.
> 
> We should also avoid exposing sensitive information through application logs, error messages, or publicly accessible endpoints.

---

# Putting Everything Together

We've explored several methods of securing sensitive information, including file permissions, encryption, secret managers, and access control.

The most important distinction is that **each security method protects against different risks**.

`.gitignore` helps prevent accidental commits, file permissions restrict local access, encryption at rest protects stored information, and encryption in transit protects communication between systems.

By combining these methods, we can reduce the risk of exposing sensitive information throughout an application's lifecycle.

---

# What's Next?

Now that we understand the different ways sensitive information can be protected, we can apply these concepts when working with local configuration files, databases, Kubernetes Secrets, and secure network communication.

We'll return to these security methods throughout the course whenever we work with credentials, private keys, or other sensitive information.

Continue on: [[TBD]]