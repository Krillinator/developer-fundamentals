---
icon: LiGoal
unDraw color: "#38bdf8"
---
# Prerequisites

A basic understanding of computers, networking, and how websites communicate over the internet will be helpful.

Some familiarity with the **command line** will also be useful, especially when working with OpenSSL. [[Terminal - Get Started]]

We'll introduce the necessary cryptographic concepts as we go, so advanced mathematics or previous cryptography experience isn't required.

---

# Overview

![[security-banner-by-starline.jpg]]


Public Key Infrastructure (PKI) is a system that helps computers, websites, and applications **verify who they're communicating with and establish trust**. It works behind the scenes in many technologies we use every day, such as secure websites (HTTPS), VPN connections, company login systems, and even emails.

Just as we use passports or ID cards to prove who we are in the real world, computers use something called _digital certificates_ to help prove their identities. These certificates work together with cryptography, a way of protecting information using mathematical techniques, to help keep communication secure.

Without PKI, it would be much harder to know whether a website, application, or service is actually who it claims to be. This brings us to one of the most important questions in digital security:

**How can we trust someone or something we've never communicated with before?**

---

# Why PKI?

 ![[undraw_certificate_cqps.svg|117]]

Every day, we communicate with websites, applications, and online services without really questioning whether we can trust them.

When you visit your bank's website, for example, your browser needs to know that it's communicating with the actual bank and not someone pretending to be it.

**And yes, that's actually possible.**

Imagine someone creates a fake website that looks exactly like your bank's website. It has the same logo, colors, and login page. At first glance, everything looks legitimate, but when you enter your username and password, you're actually sending that information to an attacker.

Even more concerning, an attacker might try to intercept your connection and impersonate the real bank's server, making you believe you're communicating with the bank when you're not.

This introduces an important question:

> **How can two systems establish trust when they've never communicated with each other before?**

Simply encrypting communication isn't enough. Encryption can protect information from being read by others, but it doesn't automatically prove who we're communicating with.

Imagine receiving an encrypted message from someone claiming to be your bank. The message might be protected, but how do you know it actually came from the bank?

![[pki-mitm-phishing-diagram.png]]

PKI provides a framework for establishing digital trust. 
It helps computers and applications verify identities and communicate securely, even across networks that cannot be trusted.

---

# What Does PKI Actually Do?

PKI is already part of many technologies we use, including **HTTPS, VPNs, secure email, software signing, and Identity and Access Management (IAM)**.

**One of the most familiar examples is visiting a website.**
Imagine opening your browser and navigating to `https://example.com`. Before establishing a secure connection, your browser needs to verify that it's communicating with the correct server.

Normally, this happens automatically, without you noticing anything.

But sometimes, you might encounter a warning like this:

![[kpi-self-signed-certification-warning.jpg]]

_Figure: Firefox warning that it cannot verify the security of a connection._

This warning can appear when your browser cannot verify the website's digital certificate, which is one of the mechanisms used to establish trust.

PKI provides the framework that allows your browser to verify digital certificates and determine whether a server's identity can be trusted.

Websites are just one example. PKI also plays an important role in other technologies where verifying identities and establishing trust are essential.

Beyond HTTPS, PKI is used in several other technologies:
- **VPNs:** Authenticate secure network connections.
- **Secure Email:** Verify senders and encrypt messages.
- **Software Signing:** Verify software authenticity and integrity.
- **IAM:** Authenticate users, devices, and services.

these technologies all rely on the same fundamental principle: **establishing trust through verifiable digital identities.**


---

## Cryptography

At the heart of PKI is **cryptography**, which uses mathematical techniques to protect information and help establish trust between systems.

Think about how much information we exchange over the internet every day. Without a reliable way to protect it, sensitive information could be exposed, messages could be altered, and someone could pretend to be someone they're not.

Cryptography helps us address these problems by doing more than simply keeping information private. It also helps us **verify identities, detect changes to information, and establish confidence in who we're communicating with**.

![[pki-cryptography-explained-diagram.png]]

These capabilities are essential to PKI, particularly when systems need to communicate securely over the internet. Cryptography makes this possible through techniques such as **encryption, hashing, and digital signatures**, which help protect information, verify identities, and detect unauthorized changes.

---

## Digital Certificates and Identity

Cryptography gives us the tools to protect information and verify identities however, consider this: **how do we know which identity belongs to which system?**

Earlier, we saw how browsers use HTTPS to establish secure connections and may display a security warning when they cannot verify a website's identity. To perform these checks, browsers rely on **digital certificates**, which help them verify that they're communicating with the intended website rather than someone pretending to be it.

A digital certificate acts much like a digital ID card for a website, device, or other system. Just as people use identification documents to help prove who they are, computers can use digital certificates to help verify their identities when communicating with each other.

**But what does a digital ID card actually look like for a computer?**

A digital certificate contains information about the identity it represents, a **public key**, who issued it, and how long it remains valid. Most certificates used in PKI follow a standard called **X.509**, which defines how this information is organized so different systems can understand it.

> [!info] Further Reading: X.509  
> **X.509** defines the structure of digital certificates used in PKI.
> 
> Interested in the technical details? See [RFC 5280: Internet X.509 Public Key Infrastructure](https://www.rfc-editor.org/rfc/rfc5280).


---

## Certificate Authorities and the Chain of Trust

We've seen how websites use digital certificates to help prove their identities. However, **what makes a certificate trustworthy?**

Imagine someone walks up to you, proudly presents an identification card, and claims to be the King of Sweden. The card has their name, a photograph, and even a fancy golden stamp.

![[pki-king-of-sweden-fake-id.png]]

Looks official, right? Well, there's just one problem: **they made the card themselves.**
Shocking, i know. Anyone can print an identification card and claim to be someone important, but that doesn't make it legitimate. What matters is **who issued it** and whether we trust that authority.

Digital certificates follow a similar principle. Just because a website presents a certificate doesn't automatically mean we should trust it.

PKI works in a similar way through **Certificate Authorities (CAs)**, which are responsible for issuing and digitally signing certificates.

Rather than trusting every certificate individually, browsers can verify whether a certificate was issued through a chain of trusted authorities.

![[pki-chain-of-trust.png]]

This creates what we call a **chain of trust**.

Think: a series of connections between trusted authorities. Each authority can help verify the certificates issued by the next, until we reach one that our browser already trusts.

This allows browsers to verify a website's certificate without having to trust every website individually.

With this, **your browser trusts the website's certificate because it can trace it back to an authority it already trusts**, much like trusting an ID card because it was issued by a recognized government authority.

Fortunately, we don't have to configure this ourselves. Browsers and operating systems already maintain collections of trusted Certificate Authorities, allowing them to verify certificates automatically.

> [!info] Configuring Your Own Trusted Authorities  
> While browsers and operating systems already trust many public Certificate Authorities, organizations can also configure their own.
> 
> This is common in **company networks, development environments, and internal applications**, where administrators may need to issue certificates and configure devices to trust their own Certificate Authority.

---

## Certificates Don't Last Forever

Even trusted certificates don't remain valid forever. They have an **expiration date** and need to be renewed or replaced to remain usable.

Sometimes, a certificate must be **revoked** before it expires, such as when its associated private key has been stolen or compromised.

![[pki-certificates-don't-last-forever.png]]

PKI provides ways to manage certificates throughout their lifetime, from creation and issuance to renewal, expiration, and revocation.

We'll explore this process, known as the **certificate lifecycle**, in more detail later.

---

## Hands-On Learning

Learning PKI becomes much easier when you can see how things work in practice. Throughout the course, we'll combine theory with **hands-on exercises** to help you explore and experiment with the concepts you've learned.

We'll use tools such as **OpenSSL** to gain practical experience and build a better understanding of how PKI works in real-world situations.

The goal is simple: **to learn by doing, not just by reading.**

---

# Learning Objectives

After completing these modules, you should be able to:
- Explain PKI and its role in digital security.
- Understand encryption, cryptographic keys, hashing, and digital signatures.
- Describe digital certificates, Certificate Authorities, and chains of trust.
- Understand certificate validation, expiration, renewal, and revocation.
- Explain how PKI is used in HTTPS, VPNs, IAM, and software signing.
- Use OpenSSL to create, inspect, and validate certificates.
- Identify and troubleshoot common certificate errors.

The goal is to develop a solid understanding of **how digital trust is established, verified, and maintained**, and how PKI makes secure communication possible across modern systems.

---

**Module 01 - Cryptography Fundamentals**
*How do we protect information and verify its authenticity?*
1. [[PKI - Module 01]]
2. [[PKI - Encryption & Decryption (theory)]]
3. [[PKI - Symmetric & Asymmetric Encryption (theory)]]
4. [[PKI - Cryptography in Practice (theory)]]
5. [[PKI - Digital Signatures and Certificates (theory)]]
6. [[PKI - Hands-On Cryptography with OpenSSL 01]]
7. [[PKI - Digital Signatures and Certificates (theory)]]
8. [[PKI - Hands-On Digital Certificate with OpenSSL 02]]
9. [[PKI - Securing Secrets (theory)]]

---

### Credits 
Security Banner by: Starline
Banners from: https://undraw.co/