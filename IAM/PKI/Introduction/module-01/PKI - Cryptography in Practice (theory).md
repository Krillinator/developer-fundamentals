---
icon: LiBook
---
## Table of Contents

- [[#Overview|Overview]]
- [[#Hashing|Hashing]]
- [[#Digital Signatures and JWTs|Digital Signatures and JWTs]]
    - [[#Practice: Explore and Verify a JWT|Practice: Explore and Verify a JWT]]
- [[#HTTPS and TLS|HTTPS and TLS]]
    - [[#Practice: Explore HTTPS in Your Browser|Practice: Explore HTTPS in Your Browser]]
    - [[#Why Are We Learning About HTTPS and TLS?|Why Are We Learning About HTTPS and TLS?]]
- [[#Establishing a Shared Secret|Establishing a Shared Secret]]
- [[#What Is Diffie-Hellman?|What Is Diffie-Hellman?]]
- [[#What's Next?|What's Next?]]

---

## Overview

![[undraw_secure-server_lz9x.svg|525]]

We've learned how symmetric and asymmetric cryptography protect information using different types of keys.

But securing a server or application involves more than just encryption. We also need ways to verify identities, detect changes to information, and establish secure connections between systems.

Let's explore how **cryptography is used in practice**, through different techniques, protocols, and technologies that help keep information secure.

---

## Hashing

Earlier, we learned how encryption uses a key to protect information, such as a file, and how the correct key allows us to decrypt it again.

![[pki-encryption-decryption-flow-diagram.png]]

But what if we don't need to decrypt the information? 
What if we simply want to check whether it has changed?

**Hashing** takes information and produces a fixed-length result called a **hash**.

Unlike encryption, hashing is designed to work in one direction. You cannot simply decrypt a hash to recover the original information.

![[pki-hash-function-flow-diagram.png]]

One of the most common uses of hashing is **password storage**. Instead of storing passwords directly, applications store their hashes using specialized password-hashing algorithms, making it much harder to recover the original passwords if the database is compromised.

Although hashing isn't a form of encryption, it's still an important part of cryptography and PKI. It's used in **digital signatures** to help verify that information hasn't been modified.

Understanding the difference between hashing and encryption will make it easier to understand how digital signatures and certificates work later.

---

## Digital Signatures and JWTs

Imagine logging into a website. Once you've entered your username and password, the website needs a way to remember that you're logged in as you move between pages (stateless).

But how can the website recognize you without asking for your password every time? And how can it make sure nobody has changed your login information to pretend to be someone else?

![[pki-jwt-flow-diagram.png|413]]

**Digital signatures and JSON Web Tokens (JWTs)** become relevant here. A server can issue a signed JWT containing information such as a user identifier and an expiration time. The frontend then sends this token with subsequent requests, allowing the server to verify its signature and confirm that the token hasn't been modified.

With public-key digital signatures, the server signs the token using its **private key**, while the corresponding **public key** can be used to verify that the token was signed by the expected issuer.

> [!IMPORTANT] JWTs Are Not Automatically Encrypted  
> A signed JWT protects integrity and helps verify its issuer, but its contents are generally still readable.
> 
> For example, **RS256** uses RSA digital signatures with SHA-256.

---

### Practice: Explore and Verify a JWT

Let's see how a **JSON Web Token (JWT)** works in practice.

We'll use an example JWT belonging to Benny and a tool called https://www.jwt.io/ to inspect its contents and verify its signature.

**Step 1: Decode the JWT**

1. Visit [JWT.io](https://www.jwt.io/) and open the JWT Debugger.
2. Replace the example token with the JWT below.
3. Examine the decoded header and payload.

``` text
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJ1c2VyX2lkXzEyMyIsIm5hbWUiOiJCZW5ueSIsImFkbWluIjp0cnVlLCJpYXQiOjE1MTYyMzkwMjJ9.-u2sZ-fPWdQzN2SwA0iJwWN0NDlPhwmLxpvFoEpjFSw
```

You should see information similar to this:

```
{
  "sub": "user_id_123",
  "name": "Benny",
  "admin": true,
  "iat": 1516239022
}
```

Notice how we can read the information without knowing any secret key.

**Step 2: Verify the Signature**
Now let's check whether the JWT was signed using the expected secret.

1. Find the **JWT Signature Verification** section.
2. Enter the following secret:

```
a-really-big-secret-that-should-be-256-bits-or-longer
```

3. Make sure the algorithm is **HS256** and the secret is treated as plain text, not Base64-encoded.
4. Look for the **Signature Verified** message.

If the signature is verified, it means the JWT matches the supplied secret and hasn't been modified since it was signed.

> [!NOTE] What Is HS256?  
> **HS256** uses HMAC with SHA-256 to create and verify a signature using a shared secret key.
> 
> Unlike RSA-based signatures, HS256 doesn't use a public/private key pair. The same secret is used for signing and verification.

**Step 3: Experiment**
Try changing `admin` from `true` to `false` in the decoded payload without generating a new signature.

What happens to the signature verification?

The original signature will no longer match the modified information. This demonstrates how cryptographic signatures help detect changes to a JWT.

> [!IMPORTANT] Remember  
> A signed JWT is **not automatically encrypted**. Its contents can generally be read by anyone who obtains it.
> 
> The signature protects its integrity, while HTTPS protects it during transmission.
> 
> This is a fictional example. Never paste real authentication tokens or production secret keys into public debugging tools.

**Step 4: Why You Should Never Store Sensitive Information in a JWT**
Let's try one final example. This time, Benny's JWT accidentally contains his password.

1. Copy the JWT below into [JWT.io](https://www.jwt.io/).
2. Examine the decoded payload.
3. Find the `password` field.

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJ1c2VyX2lkXzEyMyIsIm5hbWUiOiJCZW5ueSIsImFkbWluIjp0cnVlLCJwYXNzd29yZCI6ImJlbm55LWlzLWJlc3QiLCJpYXQiOjE1MTYyMzkwMjJ9.Nyj-DHtpxkFLHcC9IBRVJPohV0a-HAtPpqqy4Ht1AzM
```

Can you find Benny's password **without knowing the secret key**?

**Indeed we can..**
That's because a signed JWT is **encoded, not encrypted**. Its signature helps verify that the information hasn't been modified, but it doesn't hide the contents.

> [!WARNING] Never Include Sensitive Information in a JWT  
> Avoid including passwords, private keys, or other secrets in JWT payloads.
> 
> **Remember:** JWT signatures are about verifying integrity and authenticity, not keeping information confidential.

**Why JWT?**
Although JWTs aren't an encryption technique, they demonstrate another important use of cryptography: **verifying information rather than hiding it**.

Encryption protects information from being read, while cryptographic signatures help detect whether information has been modified and verify who signed it.

Both are important parts of building secure applications, and understanding this difference helps us see why cryptography involves much more than encryption alone.

---

## HTTPS and TLS

Imagine logging into your bank's website. You enter your username and password, but before that information reaches the bank's server, it travels across the internet.

How can we make sure nobody intercepts and reads your password along the way?

This is where **HTTPS (Hypertext Transfer Protocol Secure)** comes in.

HTTPS uses **TLS (Transport Layer Security)** to establish a secure connection between your browser and the website's server.

TLS helps to:

- **Verify the server's identity** using digital certificates.
    
- **Establish encryption keys** so both sides can communicate securely.
    
- **Protect information** from being read or modified during transmission.
    

For example, when you log into your bank, TLS encrypts the information exchanged between your browser and the server, including your password.

**[Image: Browser and website communicating through an encrypted HTTPS connection]**

> [!NOTE] What About SSL?  
> You may have heard of **SSL (Secure Sockets Layer)**.
> 
> SSL is the older predecessor to TLS and is now obsolete. Although people still use terms such as "SSL certificates," modern HTTPS uses TLS.

---

### Practice: Explore HTTPS in Your Browser

Let's see how HTTPS works in practice using your own web browser.

**Step 1: Visit a Secure Website**

1. Open your browser.
2. Visit [https://www.wikipedia.org](https://www.wikipedia.org).
3. Look at the website's address.

Notice that the address begins with `**https://**` rather than `http://` which indicates that your browser is using HTTPS to communicate with the website.

Your browser lets you inspect a website's **digital certificate** to see which website it belongs to, who issued it, and when it expires.

> [!info]- Google Chrome
> 1. Visit a website using HTTPS, such as `https://www.wikipedia.org`.
> 2. Click the **sliders icon** (View site information) to the left of the website's address.
> 3. Select **Connection is secure**.
> 4. Click **Certificate is valid** to view the certificate details.

> [!info]- Mozilla Firefox
> 1. Visit the same website.
> 2. Click the **padlock icon** to the left of the website's address.
> 3. Select **Connection secure**, followed by **More Information**.
> 4. Open the **Security** tab.
> 5. Click **View Certificate**.

> [!info]- Other Browsers
> Most modern browsers provide similar functionality, although the steps may differ.
>
> 6. Visit a website using HTTPS.
> 7. Look for a **padlock, security, or site information icon** near the address bar.
> 8. Open the connection security information.
> 9. Look for an option to **view the certificate**.

Once you've opened the certificate, look for:

- **Issued to:** The website or domain the certificate identifies.
- **Issued by:** The Certificate Authority that issued it.
- **Validity:** When the certificate becomes valid and when it expires.

Depending on your browser, you may need to open additional security information to find the certificate viewer.

Look for information such as:

- **Issued to:** Which website the certificate identifies.
- **Issued by:** Which Certificate Authority issued the certificate.
- **Validity:** When the certificate becomes valid and when it expires.

These details help your browser determine whether it can trust the website's identity.

**HTTPS uses TLS to encrypt information** exchanged between your browser and a website, such as passwords, messages, and other sensitive data.

Before exchanging information, your browser verifies the website's certificate and establishes encryption keys with the server.

This helps prevent others from **reading or modifying your information** while it travels across the internet.

> [!IMPORTANT] HTTPS Doesn't Mean a Website Is Trustworthy  
> HTTPS protects the connection and helps verify the identity associated with the website's certificate.
> 
> However, a malicious website can also use HTTPS. A secure connection doesn't guarantee that the website itself is safe or legitimate.

---

### Why Are We Learning About HTTPS and TLS?

HTTPS demonstrates how several cryptographic techniques work together in a real application.

**Asymmetric cryptography** helps establish secure connections and authenticate the server, while **symmetric encryption** efficiently protects the information exchanged afterward.

TLS also uses digital certificates, making it one of the most common real-world examples of **PKI in action**.

Understanding HTTPS helps us see how cryptography protects everyday activities, from logging into websites to exchanging sensitive information online.

---

## Establishing a Shared Secret

We've already explored how asymmetric encryption can protect a secret key when sharing it with someone else. But there's another way to establish secure communication.

Imagine Benny visits a website using HTTPS. His browser and the website's server need to agree on encryption keys before exchanging sensitive information.

![[pki-sharing-keys-without-sending-them-problem-diagram.png|670]]

Instead of one side creating a secret key and sending it to the other, **what if both could independently establish the same secret without ever transmitting it?**

This is where **Diffie-Hellman key agreement** comes in.

---

## What Is Diffie-Hellman?

We've learned how asymmetric encryption allows us to securely share a symmetric key, even over an insecure connection.

But there's a potential weakness. If someone records our encrypted communication and later obtains the recipient's private key, they might be able to recover the original symmetric key and decrypt our past messages.

**What if we could establish a shared secret without ever transmitting it, even in encrypted form?**

Rather than one party creating a secret and sending it to the other, **Diffie-Hellman key agreement** allows both parties to independently calculate the same shared secret.

This is particularly useful in **HTTPS**, where your browser and a website's server need to establish encryption keys before communicating securely. Modern TLS commonly uses a temporary form of Diffie-Hellman to establish shared secret material, which is then used to derive symmetric encryption keys that protect your data.

Because these temporary secrets are discarded afterward, this approach can also protect **past connections** if the server's long-term private key is compromised later. This protection is called **forward secrecy**.

---

## What's Next?

We've explored how cryptography protects information, verifies its integrity, and helps establish secure connections.

Next, we'll take a closer look at **digital signatures**, how they use public and private keys, and how they help us verify that information is authentic and hasn't been modified.

Continue on: [[PKI - Digital Signatures and Certificates (theory)]]