---
icon: LiBook
---

## Table of Contents

- [[#Symmetric Encryption|Symmetric Encryption]]
	 - [[#Why Use Symmetric Encryption?|Why Use Symmetric Encryption?]]
	 - [[#The Problem With Sharing Keys|The Problem With Sharing Keys]]
- [[#Asymmetric Cryptography|Asymmetric Cryptography]]
- [[#Symmetric vs. Asymmetric Encryption|Symmetric vs. Asymmetric Encryption]]
- [[#Why Do We Need Both?|Why Do We Need Both?]]
- [[#How Does This Relate to PKI?|How Does This Relate to PKI?]]
- [[#Summary|Summary]]
- [[#What's Next?|What's Next?]]

---

# Overview

![[undraw_two-factor-authentication_ofho.svg|528]]


**How can two people communicate securely when they've never met or exchanged a secret?**

We've seen how encryption can protect everything from private messages to sensitive files. 
But what if they've never once communicated before?

Think about it. If you want to send someone an encrypted message, they need some way to decrypt it. But if you have to share a secret with them first, how do you do that without someone else intercepting it?

To understand how this works, we need to explore **symmetric and asymmetric encryption**.

---

## Symmetric Encryption

**Symmetric encryption** uses the same secret key to encrypt and decrypt information.

Think of a locked box. If you want to send something privately to a friend, you could lock the box and give your friend a copy of the key. Only someone with the correct key can unlock it.

The same principle applies to symmetric encryption.

![[pki-symmetric-encryption-diagram.png]]

1. Benny encrypts a file using a secret key.
2. Frida receives the encrypted file.
3. Frida uses the **same secret key** to decrypt it.

The important part is that **both Benny and Frida must have access to the same secret key**.

---

### Why Use Symmetric Encryption?

Symmetric encryption is generally **fast and efficient**, making it especially useful for protecting large amounts of information.

It's commonly used for:

- Encrypting files and databases.
- Protecting wireless communication.
- Encrypting data exchanged during secure connections.

One widely used symmetric encryption algorithm is **AES (Advanced Encryption Standard)**.

For example, when you connect your phone to a WPA2-Personal Wi-Fi network, your phone and router establish encryption keys to protect their wireless communication. Similarly, an organization can configure its devices with shared secret keys before deployment, allowing them to communicate securely.

> [!NOTE] What Is an Encryption Algorithm?
> An **encryption algorithm** is a set of mathematical instructions used to encrypt and decrypt information.
>
> AES is one example. You don't need to understand its mathematics to understand how symmetric encryption works.

> [!WARNING] Be Careful With Your Keys!
> Symmetric encryption relies on **keeping the shared key secret**.
>
> - **Never expose your key.**
> - **Avoid hardcoding keys.**
> - **Protect against key loss.**
>
> **Remember:** Even strong encryption becomes ineffective if the secret key is compromised.


---

### The Problem With Sharing Keys

Symmetric encryption works well when both people already share a secret key. Asymmetric cryptography offers another approach: **you can encrypt information for someone using their public key, without needing to share a secret key beforehand.**

But symmetric encryption is generally much faster, making it better suited for protecting large amounts of information.

**What if we combined the strengths of both approaches?**

Let's see how this works when you visit a website using HTTPS.

---

## Asymmetric Cryptography

Unlike symmetric encryption, **asymmetric cryptography** uses two mathematically related keys, known as a **key pair**.

These keys have different roles:
- **Public key:** Can be shared with anyone.
- **Private key:** Must be kept secret by its owner.

For encryption, information encrypted using someone's public key can be decrypted using their corresponding private key.

![[pki-asymmetric-encryption-diagram.png]]

Let's use Frida and Benny as examples, again.
1. Frida creates a public and private key pair.
2. Frida shares her **public key** with Alice.
3. Benny encrypts a message using Frida's public key.
4. Frida decrypts the message using her **private key**.

**Isn't that interesting?**
Benny never needed Frida's private key.

Even if someone intercepts the encrypted message and knows Benny's public key, they shouldn't be able to decrypt it without Frida's private key.

> [!important] Keep Your Private Key Private  
> A public key is designed to be shared, but a private key must be protected.
> 
> If someone obtains your private key, they may be able to decrypt information intended for you or impersonate you, depending on how the key is used.

One advantage of asymmetric encryption is that **multiple people and devices can use the same public key**.

For example, Benny and Alice can both use Frida's public key to encrypt files and send them to her. Neither needs access to her private key.

![[pki-asymmetric-encryption-multiple-devices-diagram.png]]

Only Frida, who holds the corresponding private key, can decrypt those files.

**This allows many devices to send encrypted information to the same recipient without sharing a secret key.**

---


## Symmetric vs. Asymmetric Encryption

Before choosing an encryption method, we first need to understand what we're trying to protect and why.

For example:
- Are we protecting files stored on a computer?
- Are we sending sensitive information to someone else?
- Do multiple devices need to communicate securely?
- Do the devices already share a secret key?
- How can we make sure we're communicating with the right person?

These questions help us understand which security problems we need to solve.

| What are we trying to solve? | What should we consider? |
|---|---|
| Protect files stored on a computer | Symmetric encryption can efficiently protect stored data. |
| Send encrypted information to another person | We need a secure way for the recipient to obtain the necessary decryption key. |
| Communicate without an existing shared secret | Asymmetric cryptography can help establish or protect a shared secret. |
| Protect large amounts of information during communication | Symmetric encryption is efficient, while asymmetric cryptography can help with key establishment. |
| Verify who we're communicating with | Encryption alone isn't enough. We also need authentication. |

Notice that **some problems require more than one approach**.

---

## Why Do We Need Both?

Imagine visiting a website using HTTPS. Your browser and the website need to communicate securely, but they don't already share a secret key.

![[pki-wlan-wpa-encryption-limitation-diagram.png]]

**Asymmetric cryptography** provides ways to establish encryption keys without requiring a previously shared secret. However, asymmetric operations are generally slower than symmetric encryption.

**Symmetric encryption** is much faster, making it ideal for protecting the large amounts of information exchanged between your browser and the website.

By combining both approaches, we can establish encryption keys and then use them to protect information efficiently.

---

## How Does This Relate to PKI?

Earlier, we learned that digital certificates contain **public keys**, which can be shared openly while their corresponding private keys remain secret. But how can X be sure that a public key really belongs to Y? An attacker could create their own key pair and pretend to be someone else. 

This is where **PKI, digital certificates, and Certificate Authorities** help establish trust by verifying who a public key belongs to. 

---

## Summary

|Concept|Remember|
|---|---|
|**Symmetric encryption**|Uses one shared secret key|
|**Asymmetric cryptography**|Uses a public and private key pair|
|**Public key**|Can be shared openly|
|**Private key**|Must remain secret|
|**Key distribution**|The challenge of securely sharing secret keys|
|**Hybrid approach**|Combines public-key techniques with efficient symmetric encryption|

Symmetric encryption is fast and efficient, while asymmetric cryptography allows us to work with public and private keys.

Together, they provide important foundations for modern secure communication.

---

## What's Next?

We've explored how symmetric and asymmetric cryptography protect information, and why they're often used together.

Next, we'll explore how cryptography is used in real-world applications through **hashing, digital signatures, JWTs, TLS, and key agreement**.

We'll focus on **what each one does, why it's useful, and where it's used**, without needing to understand the underlying mathematics.

Continue on: [[PKI - Cryptography in Practice (theory)]]