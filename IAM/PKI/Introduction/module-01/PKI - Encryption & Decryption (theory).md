---
icon: LiBook
---
## Table of Contents

- [[#The Problem Encryption Solves|The Problem Encryption Solves]]
- [[#What Is Encryption?|What Is Encryption?]]
- [[#What Is Decryption?|What Is Decryption?]]
- [[#Encrypting Files|Encrypting Files]]
- [[#End-to-End Encryption (E2EE)|End-to-End Encryption (E2EE)]]
- [[#WLAN Encryption|WLAN Encryption]]
	- [[#What Are WPA2 and WPA3?|What Are WPA2 and WPA3?]]
	- [[#What does Wi-Fi Encryption Protect?|What Does Wi-Fi Encryption Protect?]]
- [[#Encryption Keys|Encryption Keys]]
- [[#What's Next?|What's Next?]]

---

# Overview

![[undraw_mobile-encryption_flk2.svg|306]]


Encryption and decryption are among the most important concepts in modern digital security.

What's particularly interesting is that **we can protect information even when it travels through networks we don't control**. Someone might intercept the information, but that doesn't necessarily mean they can understand it.

This is possible because of cryptography, which allows us to transform information into a protected form and recover it when needed.

Understanding **encryption and decryption** is our first step toward learning how cryptographic keys work and, eventually, how PKI helps establish secure and trusted communication.

---

## The Problem Encryption Solves

When we send information over the internet, it travels between devices and networks before reaching its destination.

Without encryption, someone who intercepts that information may be able to read it.

Consider sending a password to a website:

```
Username: benny
Password: my-password-123
```

If this information is sent as plain text, anyone who manages to intercept it could potentially read it.

We need a way to protect the information, even if someone gets access to it.



---

## What Is Encryption?

**Encryption** transforms readable information, called _plaintext_, into an unreadable form called _ciphertext_.

![[pki-cipher-encryption.png]]

The encrypted information may look like random characters, but it can be recovered using the correct cryptographic key.

> [!info] Cryptographic Keys  
> A **cryptographic key** is a value used by an encryption algorithm to encrypt or decrypt information.
> 
> We'll explore different types of keys in the next section.

---

## What Is Decryption?

**Decryption** reverses encryption, transforming ciphertext back into its original readable form.

![[pki-cipher-decryption-diagram.png]]

This allows information to travel in an encrypted form and be recovered by someone with the appropriate key.

---

## Encrypting Files

![[pki-encrypted-files-diagram.png]]

Encryption isn't only used to protect information traveling across the internet. It can also protect **files stored on our devices**.

For example, a company might encrypt sensitive documents containing customer information, financial records, or personal details.

Even if someone manages to steal these files, they won't be able to easily read their contents without the correct **decryption key**.

However, encryption can also be used for malicious purposes.

> [!warning] When Encryption Is Used Against Us  
> **Ransomware** is malicious software that encrypts victims' files and demands payment for their recovery, with no guarantee that paying will restore access.

This demonstrates how encryption itself is simply a tool. Whether it protects information or causes harm depends on how it's used.

---

## End-to-End Encryption (E2EE)

Have you ever noticed that certain apps and online services mention **end-to-end encryption** when talking about protecting your messages, files, or personal information?

End-to-end encryption (E2EE) protects messages so that **only the sender and intended recipient can read them**.

When you send a message, it gets encrypted on your device and remains encrypted while traveling through the internet. It's only decrypted when it reaches the recipient's device.

![[pki-encrypted-files-e2ee-diagram.png]]

Notice that several systems are involved. Your laptop, the server, and the recipient's laptop all play a role in securely delivering the file.

Without end-to-end encryption, a service provider may be able to access the contents of files or messages while processing or storing them.

Consider what might happen if the provider experiences a **data breach**. An attacker who gains access to its systems could potentially read sensitive conversations, personal documents, or other private information.

![[pki-encrypted-files-without-e2ee-diagram.png]]

Consider the same scenario, but with the question of **trust**.
Even if a provider has good intentions, should its employees or systems be able to access your private information in the first place?

This is where **end-to-end encryption** becomes particularly valuable. It ensures that only the intended endpoints have the keys needed to decrypt the information, meaning even the service provider cannot read its contents.

---

# WLAN Encryption

Wireless signals travel through the air and can potentially be detected by nearby devices.

![[pki-radiowaves-routers-diagram.png|431]]

This is usually how your Wi-Fi router communicates with devices around your home. It uses radio waves to send and receive information without requiring a physical cable between them.

When you connect your laptop or smartphone to a Wi-Fi network, information travels through the air using **radio signals**.

![[pki-radiowaves-routers-and-devices-wlan-diagram.png|431]]

Unlike a wired connection, these signals can potentially be picked up by other devices nearby.

**What prevents someone nearby from intercepting and reading the information you're sending?**

**The solution**
WLAN (Wireless Local Area Network) encryption protects information traveling between your device and a wireless access point, such as your Wi-Fi router.

When you connect to a secured Wi-Fi network, your device and the access point establish **encryption keys** that allow them to communicate securely.

Here's a simplified example:
1. Your laptop encrypts information before sending it over Wi-Fi.
2. Your router receives the encrypted information and decrypts it.
3. The router forwards the information toward its destination.

Someone nearby might still capture the wireless signals, but without the correct encryption keys, they cannot easily read the protected information.

---

## What Are WPA2 and WPA3?

You may have encountered terms such as **WPA2** or **WPA3** when connecting to a Wi-Fi network.

These are security protocols designed to protect wireless communication.

| Protocol | Description                                                                              |
| -------- | ---------------------------------------------------------------------------------------- |
| WEP      | An outdated system with serious security weaknesses.                                     |
| WPA      | An older security protocol that is no longer considered secure.                          |
| WPA2     | A widely used standard that provides strong protection when configured correctly.        |
| WPA3     | A newer standard that improves security, particularly against password-guessing attacks. |

Today, **WPA2 and WPA3** are the most relevant standards to know about.

> [!TIP] Try It Yourself!  
> Curious about which security protocol your Wi-Fi network uses?
> 
> Grab your smartphone and open your **Wi-Fi settings**. Tap the network you're currently connected to and look for information about its security.
> 
> Can you find out whether your network uses **WPA2 or WPA3**?
> 
> _Hint: Some phones don't display this information directly. If you can't find it, you may be able to check your router's settings instead._

---
## What does Wi-Fi Encryption Protect?

WLAN encryption primarily protects the wireless connection **between your device and the access point**.

![[pki-wlan-wpa-encryption-limitation-diagram.png]]

Once the router receives and decrypts the information, that particular layer of encryption ends.
So.. what happens when your information continues traveling across the internet?

This is where other technologies, such as **HTTPS**, become important.

For example, when you visit your bank's website:
- **WLAN encryption** protects information traveling between your laptop and Wi-Fi router.
- **HTTPS** protects communication between your browser and the bank's website.

Both can protect the same information, but at different parts of its journey.

---

## Encryption Keys

Think of a key as a secret code, such as `X7k9P2mQ`. 
An encryption algorithm uses this code to scramble information in a particular way.

To turn the scrambled information back into something readable, the correct key is needed.
Without the correct key, recovering the original information should be extremely difficult.

Interestingly, encryption and decryption don't always use the same key.

This brings us to two important concepts we'll explore next: **symmetric and asymmetric encryption**.

---

## What's Next?

Now that we understand the basics of encryption and decryption, let's explore **symmetric and asymmetric encryption**, and discover how encryption keys are used to protect information.

Continue on: [[PKI - Symmetric & Asymmetric Encryption (theory)]]