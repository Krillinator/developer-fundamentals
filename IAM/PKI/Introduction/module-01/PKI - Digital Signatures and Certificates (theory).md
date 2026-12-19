---
icon: LiBook
---
## Table of Contents

- [[#Overview|Overview]]
- [[#Digital Signatures|Digital Signatures]]
    - [[#How Do Digital Signatures Work?|How Do Digital Signatures Work?]]
    - [[#How Does Hashing Fit In?|How Does Hashing Fit In?]]
- [[#Where Are Digital Signatures Used?|Where Are Digital Signatures Used?]]
- [[#Digital Certificates|Digital Certificates]]
    - [[#What's Inside a Digital Certificate?|What's Inside a Digital Certificate?]]
    - [[#How Do Digital Certificates Work?|How Do Digital Certificates Work?]]
- [[#Certificate Authorities|Certificate Authorities]]
- [[#How Do We Know Which Certificate Authorities to Trust?|How Do We Know Which Certificate Authorities to Trust?]]
- [[#Practice: Inspect a Real Digital Certificate|Practice: Inspect a Real Digital Certificate]]
- [[#Understanding the Chain of Trust|Understanding the Chain of Trust]]
- [[#The Chain of Trust Explained|The Chain of Trust Explained]]
- [[#Summary|Summary]]
- [[#What's Next?|What's Next?]]

---
## Overview

![[undraw_signed-document_y8vk.svg|199]]

Now that we understand how cryptography protects information through encryption, hashing, and secure communication protocols such as TLS, we can explore another question:

**How can we verify that information genuinely came from someone we trust?**

For example, how does your computer know that a software update really came from its developer? Or how does your browser know that a website's public key belongs to the correct website?

To answer these questions, we'll explore **digital signatures and digital certificates**, two important foundations of Public Key Infrastructure (PKI).

---

## Digital Signatures

Imagine Benny sends an important document to Frida.

Frida receives the document, but how can she be sure that Benny actually sent it? And how can she know that nobody modified it along the way?

![[pki-digital-certificate-problem-explained-diagram.png]]

**Can't we just encrypt the data before sending it?**
Encryption could prevent others from reading the document, but it doesn't necessarily prove who created it.

Let's talk about **digital signatures**.
A digital signature is a cryptographic technique that helps verify two important properties:

- **Authenticity:** Whether information was signed using the expected private key.
- **Integrity:** Whether the signed information has been modified.    

Unlike encryption, digital signatures aren't primarily designed to hide information. Their purpose is to help us **verify information and its origin**.

---

### How Do Digital Signatures Work?

Earlier, we learned that asymmetric cryptography uses two mathematically related keys: a public key and a private key.

![[pki-asymmetric-encryption-diagram.png|366]]

Notice how encryption deliberately makes the content unreadable to anyone without the correct key.

A digital signature, on the other hand, is used to verify whether the content has been tampered with.

Digital signatures use these keys differently from public-key encryption.

![[pki-digital-certificate-signature-diagram.png]]

Notice that Frida doesn't need Benny's private key. She only needs his public key.

> [!IMPORTANT] Keep Your Private Key Private  
> Anyone with access to your signing private key could potentially create signatures that appear to come from you.
> 
> Protecting private keys is therefore essential for maintaining trust in digital signatures.

---

### How Does Hashing Fit In?

Earlier, we learned that hashing produces a fixed-length fingerprint of information. Digital signatures commonly use this process by first hashing a document, then using the resulting hash and the sender's private key to create a signature. For example, Benny signs his document using his private key, and Frida can then verify the signature using Benny's public key and the document she received.

![[pki-digital-certificate-signature-explained-diagram.png]]

If someone changes the document, even slightly, the signature verification should fail.

This demonstrates why **hashing and digital signatures often work together**.

> [!NOTE] Digital Signatures Are Not Encryption  
> A digitally signed document isn't necessarily encrypted.
> 
> Others may still be able to read its contents, but they cannot modify the signed information without invalidating its signature.

---

## Where Are Digital Signatures Used?

Digital signatures are used in many systems we interact with every day.

|Example|Why digital signatures are useful|
|---|---|
|Software updates|Help verify that updates came from an expected publisher and haven't been modified|
|Digital documents|Help verify who signed a document and whether its contents changed|
|JWT authentication|Signed tokens help servers detect tampering and verify their issuer|
|Digital certificates|Certificate Authorities sign certificates to protect their contents and support trust|
|HTTPS and TLS|Digital signatures help authenticate servers during secure connection setup|
While encryption protects information from unauthorized access, digital signatures help verify that the information is authentic and hasn't been modified.

---

## Digital Certificates

We've learned how digital signatures allow us to verify information using a public key, but how can Frida be sure that the public key actually belongs to Benny?

An attacker could create their own key pair and pretend that their public key belongs to Benny. Even if the signature is successfully verified, it doesn't necessarily mean Benny signed the document.

![[pki-impersonating-digital-certificate-signature-explained-diagram.png]]

That is exactly why **digital certificates** are so important. It is an electronic document that associates a **public key with an identity**, such as a person, website, or organization, helping us verify who the public key belongs to rather than simply trusting it.

![[pki-certificate-structure-diagram.png|476]]

---

### What's Inside a Digital Certificate?

Digital certificates commonly contain several important pieces of information.

|Field|Description|
|---|---|
|**Subject**|The identity associated with the certificate|
|**Public key**|The public key belonging to that identity|
|**Issuer**|The authority that issued the certificate|
|**Validity period**|When the certificate is valid|
|**Digital signature**|The issuer's signature protecting the certificate's contents|

One widely used certificate format is **X.509**.

> [!INFO] What Is X.509?  
> **X.509** is a standard format for digital certificates.
> 
> It defines how certificate information is structured, including public keys, identities, validity periods, and digital signatures.
> 
> X.509 certificates are widely used in HTTPS, TLS, and PKI.

---

### How Do Digital Certificates Work?

A digital certificate is essentially a **file containing information about an identity and its public key**. Instead of simply sharing a public key, we can share a certificate that includes the key, who it belongs to, and who issued the certificate.

A trusted organization called a **Certificate Authority (CA)** can verify an identity and digitally sign a certificate using its own private key.

For example, Benny could obtain a certificate containing his identity and public key from a CA. When Frida receives it, she can verify the CA's signature using the CA's public key, provided she already trusts that CA.

This allows Frida to check that the certificate hasn't been modified and that a trusted authority has associated Benny's identity with the public key.

**Summarized**
This means digital certificates help browsers detect and warn us about man-in-the-middle attacks

![[pki-forged-certificate-diagram.png]]

An attacker intercepts Benny's connection to `website.com` and attempts to impersonate the website using a fake certificate. Benny's browser detects that the certificate cannot be trusted and warns them before establishing a secure connection.

--- 
## Certificate Authorities

A **Certificate Authority (CA)** is an organization or system that issues and digitally signs certificates.

For example, imagine a website wants a certificate for `example.com`.

1. The website operator requests a certificate from a Certificate Authority.
2. The CA verifies that the applicant controls the domain.
3. The CA issues a certificate containing the website's public key and identity information.
4. The CA digitally signs the certificate using its private key.

When a browser receives this certificate, it can verify the CA's signature and evaluate whether the certificate should be trusted.

> [!IMPORTANT] What Does a CA Actually Verify?  
> Different certificates involve different levels of identity validation. A typical HTTPS certificate verifies **control over a domain name**, not necessarily that the website operator is honest or trustworthy.
>
   This helps your browser verify that it's connecting to the intended website rather than an impostor. However, **a valid certificate doesn't guarantee that a website is safe**.

> [!INFO]- Real-World Certificate Authorities
> Several organizations act as **Certificate Authorities (CAs)**, issuing and digitally signing certificates used to establish trust online.
>
> - **Let's Encrypt:** Free HTTPS certificates.
> - **DigiCert:** Commercial certificates.
> - **Sectigo:** Website certificates.
> - **GlobalSign:** Digital certificates.
> - **Google Trust Services:** HTTPS certificates.
>
> For example, when a website obtains a certificate from **Let's Encrypt**, the CA verifies control of the domain before issuing and digitally signing its certificate.

---

## How Do We Know Which Certificate Authorities to Trust?

A certificate isn't automatically trustworthy just because a Certificate Authority (CA) signed it. Browsers and operating systems maintain **trust stores** containing trusted Root CA certificates, which help establish a **chain of trust**.

For example, a trusted Root CA signs an Intermediate CA's certificate, which in turn signs a website's certificate. Your browser verifies this chain and checks that the website's certificate matches the domain and is still valid.

![[pki-certificate-ca-chain-of-trust-diagram.png]]
*This is a simplified example. Some certificate chains contain additional Certificate Authorities, as we'll see when examining Wikipedia's certificate.*

---

## Practice: Inspect a Real Digital Certificate

Let's explore a real certificate and see how digital signatures and Certificate Authorities appear in practice.

**Step 1: Visit a Website**

1. Open your browser.
2. Visit [https://www.wikipedia.org](https://www.wikipedia.org).
3. Confirm that the website uses HTTPS.

**Step 2: Open the Certificate**

> [!info]- Google Chrome
> 
> 1. Click the **sliders icon** beside the address bar.
>     
> 2. Select **Connection is secure**.
>     
> 3. Click **Certificate is valid**.
>     

> [!info]- Mozilla Firefox
> 
> 4. Click the **padlock icon** beside the address bar.
>     
> 5. Select **Connection secure**, followed by **More Information**.
>     
> 6. Open the **Security** tab.
>     
> 7. Click **View Certificate**.
>     

> [!info]- Other Browsers
> 
> 8. Open the website's security or connection information.
>     
> 9. Look for an option to view its digital certificate.
>     
> 10. Open the certificate details.
>     

**Step 3: Examine the Certificate**

Try to identify the following:

- Which domain names does the certificate cover?
- Which Certificate Authority issued it?
- When does the certificate expire?
- Which public-key algorithm does it use?

---

## Understanding the Chain of Trust

When exploring Wikipedia's certificate, we can see that it belongs to a chain of four certificates. Each certificate is signed by the Certificate Authority (CA) above it.

**Root CA**

ISRG Root X2 is the root of the chain. Your browser trusts this CA because its certificate is included in the trusted certificate store.

![[pki-certificate-view-example-wikipedia-isrg-root-x2.png]]

**Subordinate CA**

Root YE is signed by ISRG Root X2. It is authorized to issue certificates to other CAs.

![[pki-certificate-view-example-wikipedia-root-ye2.png]]

**Intermediate CA**

YE2 is signed by Root YE. It issues website certificates, including Wikipedia's.

![[pki-certificate-view-example-wikipedia-ye2.png]]

**Website Certificate**

Wikipedia's certificate (`*.wikipedia.org`) is signed by YE2. It contains the website's domain names, public key, and validity period.

![[pki-certificate-view-example-wikipedia.png]]

**Public Key**

Each certificate contains a public key. The browser uses the issuer's public key to verify the certificate's digital signature.

![[pki-certificate-view-example-wikipedia-public-key.png]]

Together, these certificates form a **chain of trust**, allowing the browser to verify Wikipedia's certificate against a trusted Root CA.


---

## The Chain of Trust Explained

Think of a school system where someone needs to prove they're a qualified teacher.

- Root CA = Government: The government is already trusted and has the authority to approve schools.
- Subordinate CA = Education Department: The government gives it permission to oversee schools.
- Intermediate CA = School: The education department authorizes the school to issue teaching certificates.
- Website Certificate = Teacher: The teacher receives a certificate proving they're qualified.

Now imagine you want to check whether a teacher is legitimate. You don't personally know the teacher, but you can check:

1. Was their certificate issued by an authorized school?
2. Was that school authorized by the education department?
3. Was the education department authorized by the government?

If everything checks out, you have a **chain of trust**.

You don't always need an education department. Sometimes the government authorizes schools directly.

That's why some certificate chains have three certificates and others have four.

---
## Summary

|Concept|Remember|
|---|---|
|**Digital signature**|Helps verify authenticity and integrity|
|**Private key**|Used to create public-key digital signatures|
|**Public key**|Used to verify corresponding digital signatures|
|**Digital certificate**|Associates a public key with an identity|
|**X.509**|A widely used digital certificate format|
|**Certificate Authority**|Issues and signs digital certificates|
|**Trust store**|Contains trusted certificates or trust anchors|
|**Chain of trust**|Connects a certificate to a trusted authority|

Digital signatures help us verify information, while digital certificates help us establish trust in public keys.

Together, they form an important foundation for secure digital communication and **Public Key Infrastructure (PKI)**.

---

## What's Next?

In the next section, we'll get hands-on with cryptography. 
You'll learn how to generate encryption keys, encrypt and decrypt messages, and experiment with the tools used in real-world security.

Continue on: [[PKI - Hands-On Cryptography with OpenSSL 01]]