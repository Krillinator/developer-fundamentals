---
icon: LiBook
---

## Table of Contents

- [[#Overview|Overview]]
- [[#X.509 Certificate Explained|X.509 Certificate Explained]]
	 - [[#Certificate Signing Request (CSR) Explained|Certificate Signing Request (CSR) Explained]]
- [[#From a Certificate Request to a Secure HTTPS Connection|From a Certificate Request to a Secure HTTPS Connection]]
	 - [[#Step 1. Generating Our Keys and CSR|Step 1. Generating Our Keys and CSR]]
	 - [[#Step 2. Sending the CSR to a Certificate Authority|Step 2. Sending the CSR to a Certificate Authority]]
	 - [[#Step 3. Receiving Our Signed Certificate|Step 3. Receiving Our Signed Certificate]]
	 - [[#Step 4. Installing Our Certificate|Step 4. Installing Our Certificate]]
- [[#What Happens When Someone Visits Our Website?|What Happens When Someone Visits Our Website?]]
	 - [[#Step 5. Establishing a TCP Connection|Step 5. Establishing a TCP Connection]]
	 - [[#Step 6. Establishing a Secure TLS Connection|Step 6. Establishing a Secure TLS Connection]]
	 - [[#Step 7. Exchanging Encrypted HTTP Requests and Responses|Step 7. Exchanging Encrypted HTTP Requests and Responses]]
- [[#Putting Everything Together|Putting Everything Together]]
- [[#What's Next?|What's Next?]]

---

# Overview

![[undraw_server-push_1lbi.svg|378]]

In this section, we'll explore **X.509 certificates**, Certificate Signing Requests (CSRs), and how Certificate Authorities (CAs) issue and sign digital certificates.

We'll follow the entire process, from requesting a certificate to installing it on a web server, before exploring how **TCP, TLS, and HTTPS** work together to establish secure communication.

---

# X.509 Certificate Explained

An **X.509 certificate** is a digital document that associates a public key with an identity, such as a website or organization.

![[pki-certificate-structure-diagram.png|324]]

Think of it as a **digital identity card**. Just as a physical ID contains information about its owner and the authority that issued it, a digital certificate contains information about who it belongs to, who issued it, and how long it's valid.

The certificate also contains a **digital signature from its issuer**, typically a Certificate Authority (CA). This signature allows others to verify that the certificate hasn't been modified and was signed by the issuer's private key.

However, a valid signature alone doesn't guarantee trust. We also need to determine whether the issuing authority is trustworthy, which is something we'll explore throughout this lab.

---

### Certificate Signing Request (CSR) Explained

A **Certificate Signing Request (CSR)** is a digital request sent to a **Certificate Authority (CA)** asking it to issue an X.509 certificate.

![[pki-csr-certificate-signing-request-diagram.png]]

Think of it as **applying for a digital identity card**. Before an authority can issue your ID, you need to provide information about yourself and prove that you possess the private key associated with the public key you want certified.

A CSR contains your **identity information**, your **public key**, and a **digital signature** created using your private key. This signature proves that you possess the corresponding private key without having to share it.

The Certificate Authority then validates the relevant identity information. If everything meets its requirements, it issues an **X.509 certificate**, digitally signed by the CA, that connects your identity to your public key.

**Remember:** A CSR is the application, while the X.509 certificate is the digital identity card you receive.

---

## From a Certificate Request to a Secure HTTPS Connection

We've learned that a **Certificate Signing Request (CSR)** is like applying for a digital identity card. But what happens after we create one, and how does the resulting certificate actually protect our website?

Let's follow the process, from generating our keys to establishing a secure HTTPS connection.

### Step 1. Generating Our Keys and CSR

![[pki-csr-explained-step-1-diagram.png]]

First, our server generates a **public and private key pair**. The private key must remain secret, while the public key will eventually become part of our digital certificate.

We then create a CSR containing our public key, requested identity information (such as our domain name), and a digital signature created using our private key.

> [!IMPORTANT] Keep Your Private Key Secret  
> The CSR can be shared with a Certificate Authority, but **the private key must never be included**. It stays under our control and will be needed later when establishing secure HTTPS connections.

### Step 2. Sending the CSR to a Certificate Authority

![[pki-csr-ca-validate-explained-step-2-diagram.png]]

Next, we submit our CSR to a **Certificate Authority (CA)**. This can be done through a website, an API, or an automated service such as Let's Encrypt.

Before issuing a certificate, the CA must validate our request. For a typical website certificate, this involves verifying that we control the domain name we're requesting a certificate for.

> [!NOTE] How Does the CA Verify Domain Ownership?  
> A CA might ask us to place a specific file on our web server or create a DNS record containing a unique value.
> 
> If the CA can successfully verify this information, it has evidence that we control the domain.

### Step 3. Receiving Our Signed Certificate

![[pki-csr-certificate-from-validation-explained-step-3-diagram.png]]

Once validation succeeds, the CA issues an **X.509 certificate** containing our public key and validated identity information.

The CA digitally signs the certificate using **its own private key**, allowing others to verify that the certificate was issued by that CA and hasn't been modified.

We then receive the signed certificate, sometimes accompanied by intermediate CA certificates that help establish a chain of trust.

Remember our identity card metaphor? **The CSR was our application, and the signed certificate is the digital identity card we've now received.**

### Step 4. Installing Our Certificate

![[pki-csr-install-certificate-explained-step-4-diagram.png]]

Now we configure our web server, such as Nginx, Apache, or our own application, to use the signed certificate alongside its corresponding private key.

The certificate can be shared with visitors, while the private key remains protected on the server.

Certificates also have expiration dates, so they must be **renewed before they expire** to avoid interrupting secure connections.

---

## What Happens When Someone Visits Our Website?

We've successfully obtained and installed our certificate. But how does a browser actually use it?

When someone visits `https://example.com`, the browser and server establish a secure connection before exchanging ordinary HTTP requests and responses.

For HTTPS over TCP, this happens in three main stages.

### Step 5. Establishing a TCP Connection

![[pki-csr-tcp-explained-step-5-diagram.png]]

Before TLS can begin, the browser and server establish a **TCP connection** using a three-way handshake.

1. **SYN:** The browser requests a connection.
    
2. **SYN-ACK:** The server acknowledges the request.
    
3. **ACK:** The browser confirms the connection.
    

At this point, the browser and server can communicate reliably, but **the connection isn't encrypted yet**.

> [!NOTE] Why TCP First?  
> TCP provides reliable, ordered delivery of data between the browser and server. TLS can then use that connection to establish secure communication.
> 
> This example uses HTTPS over TCP, as in HTTP/1.1 and HTTP/2. HTTP/3 instead uses QUIC over UDP.

### Step 6. Establishing a Secure TLS Connection

![[pki-csr-tls-explained-step-6-diagram.png]]

Now the **TLS handshake** begins. Its purpose is to authenticate the server and establish encryption keys that both sides can use for secure communication.

The browser sends a `ClientHello`, followed by the server's `ServerHello`. These messages contain supported cryptographic parameters and temporary key-exchange values.

Using **ephemeral Diffie-Hellman**, both sides can independently calculate the same shared secret and derive encryption keys without sending those secrets across the network.

The server then sends its certificate and proves possession of the corresponding private key by signing handshake data. The browser checks the certificate, its chain of trust, the requested domain name, and the digital signature.

Finally, both sides exchange their `Finished` messages to complete the handshake.

> [!NOTE] Why Does the Server Still Need Its Private Key?  
> Remember the private key we generated in Step 1?
> 
> During the TLS handshake, the server uses that private key to create a digital signature. The browser verifies it using the public key in the certificate.
> 
> This proves that the server possesses the private key corresponding to the certified public key, without revealing the private key itself.

> [!IMPORTANT] Two Different Uses of Private Keys
> 
> - **The CA's private key** signs the website's certificate.
>     
> - **The server's private key** signs TLS handshake data to prove possession of its certified key.
>     
> 
> The temporary keys used to encrypt communication are established separately through the TLS key exchange.

### Step 7. Exchanging Encrypted HTTP Requests and Responses

![[pki-csr-https-explained-step-7-diagram.png]]

Once the TLS handshake is complete, the browser can finally send its **HTTP request** through the encrypted connection.

For example, the browser might request `/index.html`, and the server responds with the requested HTML document.

Both the request and response are protected using **symmetric encryption**, with keys established during the TLS handshake.

The same TLS connection can also carry multiple HTTP requests and responses without performing a new handshake for every request.

> [!TIP] Remember the Difference
> 
> - **TCP** establishes a reliable connection.
>     
> - **TLS** authenticates the server and establishes secure communication.
>     
> - **HTTP** transfers requests and responses.
>     
> 
> **HTTPS is HTTP protected by TLS.**

---

## Putting Everything Together

We've followed the entire process, from generating our first key pair and submitting a CSR to obtaining a signed certificate and using it to establish a secure HTTPS connection.

The most important distinction is that **the certificate doesn't encrypt our HTTP traffic by itself**. Instead, it helps the browser authenticate the server during the TLS handshake, while the resulting symmetric encryption keys protect the actual communication.

This is how the cryptographic concepts we've already explored, including asymmetric keys, digital signatures, certificates, and symmetric encryption, work together in practice.

---

# What's Next?

We've generated our own keys and used them to create digital signatures, but we haven't yet established a trustworthy identity for those keys.

Next, we'll explore how to create and inspect **digital certificates**, bringing us one step closer to understanding how PKI works in practice.

Continue on: [[PKI - Hands-On Digital Certificate with OpenSSL 02]]