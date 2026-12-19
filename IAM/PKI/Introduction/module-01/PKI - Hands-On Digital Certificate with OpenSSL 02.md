---
icon: LiTestTubeDiagonal
---

## Table of Contents

- [[#Overview|Overview]]
- [[#1. Exploring X.509 Certificates|1. Exploring X.509 Certificates]]
- [[#2. Creating a Certificate Signing Request|2. Creating a Certificate Signing Request]]
- [[#3. Creating Our Own Certificate Authority|3. Creating Our Own Certificate Authority]]
	 - [[#Generating Our CA Key|Generating Our CA Key]]
	 - [[#Creating the Root Certificate|Creating the Root Certificate]]
	 - [[#Inspecting Our CA Certificate|Inspecting Our CA Certificate]]
- [[#4. Signing Our Website Certificate|4. Signing Our Website Certificate]]
	 - [[#Signing the Request|Signing the Request]]
- [[#5. Inspecting and Verifying Our Certificate|5. Inspecting and Verifying Our Certificate]]
	 - [[#Verifying the Certificate|Verifying the Certificate]]
- [[#6. What Happens When Trust Fails?|6. What Happens When Trust Fails?]]
	 - [[#Verifying Using Our New CA (Optional)|Verifying Using Our New CA (Optional)]]
	 - [[#What Have We Learned?|What Have We Learned?]]
- [[#What Did We Practice?|What Did We Practice?]]
- [[#What's Next?|What's Next?]]
	 - [[#Practice What You've Learned|Practice What You've Learned]]
	 - [[#Keep Exploring|Keep Exploring]]

---
# Overview

![[lab-image.jpg]]

In this lab, we'll use **OpenSSL** to create, sign, inspect, and verify X.509 certificates. We'll also create our own Certificate Authority (CA) and investigate what happens when a certificate cannot be trusted.

The goal isn't to memorize commands. We'll continue exploring OpenSSL's tools, solving small challenges, and discovering how the different parts of PKI work together.

> [!NOTE] Before We Begin  
> We'll reuse `private.pem` from our previous lab. Make sure you know where that file is located.
> 
> All certificates and identities created here are for local experimentation. They won't automatically be trusted by browsers or operating systems.

---
# 1. Exploring X.509 Certificates

A certificate contains information about its owner, who issued it, when it's valid, and a digital signature from its issuer.

![[pki-certificate-structure-diagram.png|372]]

Unlike a public key on its own, a certificate provides information that can help us determine **whether we should trust that key**.

Start by exploring:

``` shell
openssl help
```

Look for a command related to **X.509 certificates**, then investigate its available options.

> [!SUCCESS]- Answer
> 
> ```
> openssl x509 -help
> ```
> 
> The `x509` command lets us create, inspect, and process X.509 certificates.
> 
> Look for options such as `-in`, `-text`, `-noout`, `-subject`, `-issuer`, and `-dates`.

Before we create anything, let's understand what information we'll eventually be looking at.

|Field|Description|
|---|---|
|**Subject**|The identity associated with the certificate|
|**Issuer**|The entity that issued the certificate|
|**Public Key**|The public key associated with the subject|
|**Validity**|When the certificate becomes valid and expires|
|**Serial Number**|An identifier assigned by the issuing CA|
|**Signature**|The issuer's digital signature on the certificate|

Certificates can also contain extensions describing their permitted uses and the domain names they cover.

> [!NOTE]- Why Are X.509 Certificates Encoded?  
> There's a flag called `-text` that makes the certificate readable.
> X.509 certificates contain structured binary data, including public keys, digital signatures, and identity information.
> 
> Certificates are commonly stored in two formats:
> 
> - **DER:** Stores the certificate directly as binary data.
> - **PEM:** Uses Base64 to represent that binary data as readable text characters, making it easier to copy, transfer, and store.
> 
> However, Base64 doesn't make the certificate's contents understandable to humans. The `-text` option tells OpenSSL to **decode and interpret the certificate**, displaying information such as its subject, issuer, public key, and validity dates.
> 
> **Remember:** Encoding isn't encryption. Anyone can inspect a public certificate without needing a secret key.

> [!NOTE]- Remember .pem?  
> Earlier, we used `.pem` files to store our public and private keys. Now we're using them for **X.509 certificates**!
> 
> PEM is a text-based format that uses **Base64 encoding** to store binary data. It can contain keys or certificates, and **encoding isn't encryption**.

---

# 2. Creating a Certificate Signing Request

Imagine we've developed a website and want visitors to communicate with it securely.

![[pki-wlan-wpa-encryption-limitation-diagram.png]]

We already have a public and private key pair, but visitors have no reliable way to know whether that public key actually belongs to our website.

To obtain a certificate, we can create a **Certificate Signing Request (CSR)**.

![[pki-csr-explained-step-1-diagram.png]]

A CSR contains our public key and information about the identity we want certified. It also includes a signature made with our private key, demonstrating possession of that key.

Start by exploring and look for `req`:

```
openssl help
```

Look for a command related to **certificate requests**. Once you've found it, investigate its options. 

Look for `req`. Pay attention to `-new`, `-key`, `-out`, and `-subj`.

Our goal is to create a CSR for a fictional website called `example.test`, using the RSA private key from our previous lab.

We'll save the request as `website.csr`.

> [!TIP] Stuck?  
> We need to:
> 
> - Create a new request using `-new`.
> - Provide our existing private key using `-key FILENAME`.
> - Specify an identity using `-subj "/CN=example.test"`.
> - Save the request using `-out FILENAME.csr`.
> 
> The subject `/CN=example.test` identifies the requested Common Name. It identifies who or what the certificate belongs to.

> [!SUCCESS]- Answer
> 
> ```
> openssl req -new -key private.pem -out website.csr -subj "/CN=example.test"
> ```
> 
> This creates `website.csr`, containing our requested identity and public key, along with a signature made using our private key.
> 
> It does **not** create a certificate yet.

Let's see what information OpenSSL included in our CSR.

 ``` shell
 openssl req -in website.csr -text -noout -verify
 ```
 
 Look for:
 
 - `Subject: CN = example.test`
 - `Subject Public Key Info`
 - `Signature Algorithm`
 
the `-verify` option checks the CSR's signature against the public key included in the request.

Notice that the CSR contains our public key, but not our private key.

**Why do you think that matters?**

> [!SUCCESS]- Answer  
> The CA needs our public key to create a certificate, but it doesn't need our private key.
> 
> The private key must remain with its owner. Sharing it would allow someone else to impersonate us.

---

# 3. Creating Our Own Certificate Authority

We've created a certificate request, but who should sign it?

![[pki-csr-ca-validate-explained-step-2-diagram.png]]

Normally, a **Certificate Authority (CA)** reviews certificate requests and issues certificates according to its policies. For this exercise, we'll become our own CA.

A CA needs its own key pair and certificate. We'll create a **self-signed root certificate**, meaning the CA signs its own certificate using its own private key.

---
### Generating Our CA Key

First, create a separate RSA private key for our CA.

We've already practiced generating RSA keys. Try doing this yourself using `openssl genpkey`, saving the result as `ca-private.pem`.

For this exercise, use a **3072-bit RSA key** for our CA. This keeps the lab reasonably fast while providing approximately 128 bits of classical security strength.

> [!SUCCESS]- Answer
> 
> ``` shell
> openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:3072 -out ca-private.pem
> ```
> 
> Our CA now has its own private key, separate from the website's private key.

---
### Creating the Root Certificate

Next, we need to create our CA's certificate.

A **root certificate** belongs to a Root CA and is usually **self-signed**, meaning the CA signs it using its own private key.

Root certificates act as **trust anchors**. Browsers and operating systems maintain stores of trusted root certificates, allowing them to verify certificate chains and establish trust in website certificates.

Unlike our website, the root CA won't ask another CA to sign its certificate. It will sign its own.

We'll give our CA the identity `Practice Root CA` and make its certificate valid for 365 days.

``` shell
 openssl req -new -x509 \
   -key ca-private.pem \
   -out ca.pem \
   -days 365 \
   -subj "/CN=Practice Root CA" \
   -addext "basicConstraints=critical,CA:TRUE" \
   -addext "keyUsage=critical,keyCertSign,cRLSign"
```

Explore:

``` shell
openssl req -help
```

Find the option that creates a **self-signed certificate** instead of an ordinary CSR.

> [!TIP] Explore  
> Look for `-x509`, `-days`, `-key`, `-out`, and `-subj`.
> 
> We'll also use `-addext` to identify the certificate as a CA certificate.


> [!NOTE] Why Is a Root Certificate Self-Signed?  
> A root CA sits at the top of a certificate chain, so it doesn't have a higher CA to sign its certificate.
> 
> However, **self-signing doesn't automatically make a certificate trustworthy**. A root CA becomes trusted when its certificate is deliberately accepted as a trust anchor, such as through an operating system's or browser's trusted root store.

---
### Inspecting Our CA Certificate

Now inspect `ca.pem` using the `x509` command we discovered earlier.

Try displaying its subject, issuer, and validity dates.

``` shell
openssl x509 -in ca.pem -subject -issuer -dates -noout
```

The subject and issuer should both identify `Practice Root CA`. That's expected because our root certificate is self-signed

---

# 4. Signing Our Website Certificate

We now have everything we need:
- A website private key, `private.pem`.
- A certificate signing request, `website.csr`.
- A CA private key, `ca-private.pem`.
- A CA certificate, `ca.pem`.

![[pki-certificate-issuer-chain-of-trust-diagram.png]]

Our next task is to use the CA to **issue a certificate for our website**. Before signing, we need to describe how the website certificate should be used.

Create a file called `website.ext` containing:

``` text
basicConstraints=critical,CA:FALSE
keyUsage=critical,digitalSignature
extendedKeyUsage=serverAuth
subjectAltName=DNS:example.test
```

These settings tell us that the certificate is not a CA certificate, is intended for server authentication, and identifies the DNS name `example.test`.

> [!NOTE] Why Subject Alternative Name?  
> Modern HTTPS clients use the **Subject Alternative Name (SAN)** extension to determine which domain names a certificate covers.
> 
> The Common Name alone isn't sufficient for modern HTTPS hostname verification.

---
### Signing the Request

Our goal is to issue `website.pem`, valid for 365 days.

```shell
 openssl x509 -req \
   -in website.csr \
   -CA ca.pem \
   -CAkey ca-private.pem \
   -CAcreateserial \
   -out website.pem \
   -days 365 \
   -sha256 \
   -extfile website.ext
```
 
 OpenSSL uses our CA's private key to sign the certificate and saves it as `website.pem`.
 
 The resulting certificate contains our website's public key and identity, along with the CA's signature.

We've now issued our first CA-signed certificate!

But does that mean every computer will trust it?

> [!SUCCESS]- Answer  
> **No.** Our CA is not automatically trusted by other computers.
> 
> The certificate can be verified against our CA certificate, but a system must also trust that CA for the verification to establish a trusted identity.

We've essentially created our own miniature **Certificate Authority (CA)**!

- We generated an **RSA key pair** for our CA, allowing it to digitally sign certificates using `ca-private.pem`.
  
  ![[pki-certificate-authority-rsa-key-pair-part-1-diagram.png|477]]
  
- We created a **root certificate** (`ca.pem`) that our CA signed itself.
  
  ![[pki-certificate-authority-private-key-signs-root-certificate-part-2-diagram.png|478]]
  
- We used our CA's private key to sign our **website certificate** (`website.pem`), linking `example.test` to its public key.
  
  ![[pki-certificate-authority-signs-website-certificate-part-3-diagram.png|475]]

**In simple terms:** We created our own authority and used it to issue a digital ID card for our website.

However, **other computers don't automatically trust our CA**. They must first accept our root certificate as trustworthy.

---

# 5. Inspecting and Verifying Our Certificate

Let's examine the certificate we've just issued.

```shell
openssl x509 -in website.pem -text -noout
```

Look for:
- **Subject:** `CN = example.test`
- **Issuer:** `CN = Practice Root CA`
- **Subject Public Key Info:** Our website's public key
- **X509v3 Subject Alternative Name:** `DNS:example.test`
- **X509v3 Basic Constraints:** `CA:FALSE`

![[pki-website.pem.certificate.examination-terminal-results.png]]

Notice that the subject and issuer are different.

![[pki-website.pem.certificate.examination-terminal-2-results.png]]

Our website certificate identifies `example.test`, while its issuer is `Practice Root CA`.

---
### Verifying the Certificate

We've learned how to verify digital signatures, but how can we use OpenSSL to verify a certificate and determine whether its issuing CA is trusted?

Explore:

``` shell
openssl help
```

Find the `verify` command, then investigate its options.

``` shell
openssl verify -help
```

Our goal is to verify `website.pem`, using `ca.pem` as our trusted CA certificate. We also want to check that the certificate is valid for HTTPS server authentication and matches `example.test`.

Look for `-CAfile`, `-purpose`, and `-verify_hostname`.

Once we're done researching, verify with:

```shell
openssl verify \
  -CAfile ca.pem \
  -purpose sslserver \
  -verify_hostname example.test \
  website.pem
```

If verification succeeds, OpenSSL should display:

```text
website.pem: OK
```

We've explicitly told OpenSSL to trust our CA certificate for this verification.

> [!NOTE] Verification vs. Trust  
> Our website certificate was signed by **Practice Root CA**, but how does OpenSSL know whether to trust that authority?
> 
> By using `-CAfile ca.pem`, we're telling OpenSSL: **"For this verification, I trust this CA."**
> 
> OpenSSL can then check that our website certificate was signed by that CA, matches `example.test`, and is suitable for HTTPS.
> 
> **Remember:** We only trusted our CA for this particular command. Our browser and operating system still don't automatically trust it. Browsers and operating systems maintain a trust store, containing root certificates from CAs they've explicitly chosen to trust.
> 
> Our `Practice Root CA` isn't in that store because we just created it ourselves.

---

# 6. What Happens When Trust Fails?

Let's see what happens when we try to verify our website certificate using the wrong CA or hostname.

First, generate a new RSA private key called `other-ca-private.pem`.

``` shell
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:3072 -out other-ca-private.pem
```

Next, create a self-signed root certificate called `other-ca.pem`, identifying it as `Unrelated Root CA`.

``` shell
openssl req -new -x509 \
  -key other-ca-private.pem \
  -out other-ca.pem \
  -days 365 \
  -subj "/CN=Unrelated Root CA" \
  -addext "basicConstraints=critical,CA:TRUE" \
  -addext "keyUsage=critical,keyCertSign,cRLSign"
```

We now have **two separate Certificate Authorities**, each with its own RSA private key and root certificate.

Try verifying our original website certificate using `other-ca.pem` instead of `ca.pem`.

``` shell
openssl verify -CAfile other-ca.pem website.pem
```

**What happens?**
Verification should fail because `website.pem` was signed by **Practice Root CA**, not **Unrelated Root CA** because OpenSSL cannot establish a trusted certificate chain using the CA we've provided.

Now use the correct CA certificate, but deliberately specify the wrong hostname.

``` shell
openssl verify \
  -CAfile ca.pem \
  -purpose sslserver \
  -verify_hostname another.test \
  website.pem
```

**Why does verification fail this time?**
Our certificate belongs to `example.test`, not `another.test`. Even though we trust the issuing CA, the hostname doesn't match the certificate.

---

### Verifying Using Our New CA (Optional)

Finally, let's make verification succeed using our new Certificate Authority.

Our original `website.pem` was signed by **Practice Root CA**, so we need to create a new website certificate signed by **Unrelated Root CA**.

First, sign our existing `website.csr` using the new CA's private key.

``` shell
openssl x509 -req \
  -in website.csr \
  -CA other-ca.pem \
  -CAkey other-ca-private.pem \
  -CAcreateserial \
  -out other-website.pem \
  -days 365 \
  -sha256 \
  -extfile website.ext
```

This creates `other-website.pem`, containing the same website identity and public key, but signed by our new CA.

Now verify it:

``` shell
openssl verify \
  -CAfile other-ca.pem \
  -purpose sslserver \
  -verify_hostname example.test \
  other-website.pem
```

If everything succeeds, OpenSSL displays:

```
other-website.pem: OK
```

**Why does it work now?**
Our new website certificate was signed by **Unrelated Root CA**, which we've explicitly trusted using `-CAfile other-ca.pem`.

We've demonstrated that certificate verification depends on both the **trusted CA** and the **website's identity**.

---
### What Have We Learned?

A certificate must pass more than just a digital signature check. OpenSSL also needs to establish that **we trust the issuing CA** and that **the certificate belongs to the website we're trying to reach**.

Both trust and identity matter when establishing secure HTTPS connections.

---

# What Did We Practice?

In this lab, we created a Certificate Signing Request using an existing RSA private key, built our own Certificate Authority, and used it to issue an X.509 certificate.

We also inspected certificate fields, explored certificate extensions, and verified certificates against a trusted CA. Finally, we investigated why verification fails when the issuer cannot be trusted or the certificate doesn't match the expected identity.

Most importantly, we've learned that **a valid digital signature alone doesn't establish trust**. Certificates, trusted issuers, and identity checks work together to help establish who we're communicating with.

---

# What's Next?

We've explored how encryption, digital signatures, certificates, and Certificate Authorities work together to establish secure communication. We've also used OpenSSL to create our own certificates and verify their authenticity.

For now, this concludes our introduction to PKI. However, there's still plenty you can explore on your own.

---

### Practice What You've Learned

Before moving on, try completing a few small challenges without following the previous instructions step by step.

**Challenge 1: Create Your Own Certificate Authority**

Start from scratch in a new directory. Generate a private key, create a self-signed root certificate, and inspect its contents using OpenSSL. Give your CA a unique name and experiment with different validity periods.

**Challenge 2: Issue Certificates for Multiple Websites**

Use your CA to issue certificates for `shop.test` and `blog.test`. Each website should have its own private key and certificate. Verify both certificates, then experiment with incorrect hostnames to see what happens.

**Challenge 3: Investigate Certificate Expiration**

Create a certificate that expires after just one day. Inspect its validity dates and research how OpenSSL can check whether a certificate is approaching expiration. Consider why expired certificates should no longer be accepted.

**Challenge 4: Explore Real Website Certificates**

Visit a website using HTTPS and inspect its certificate through your browser. Identify the subject, issuer, validity period, and Subject Alternative Names. See whether you can follow its certificate chain back to a trusted root CA.

---
### Keep Exploring

You don't need to complete every challenge immediately. The goal is to become comfortable working with certificates, understanding their contents, and recognizing why verification matters.

> [!TIP]- Turn Your Knowledge Into a Project  
> If you'd like to take things further, try building a small project using what you've learned.
> 
> **Create a local HTTPS server.** Build a simple web application, generate a certificate for `localhost`, and configure your server to use it. Open the application in your browser and investigate why it initially warns about an untrusted certificate. Then explore how to trust your development CA locally.
> 
> **Build a certificate inspection tool.** Write a small Python or Java application that accepts a certificate file and displays its subject, issuer, expiration date, and other useful information. Later, extend it to warn about expired certificates.
> 
> **Create a digital signature verifier.** Build a command-line application that signs files using a private key and verifies their signatures using the corresponding public key. Experiment with modifying the files after signing them.
> 
> Start with the smallest possible version of a project, get it working, and gradually add features. Each project gives you an opportunity to connect the concepts we've covered with practical software development.