---
icon: LiTestTubeDiagonal
---

## Table of Contents

- [[#Overview|Overview]]
- [[#1. Getting Started with OpenSSL|1. Getting Started with OpenSSL]]
- [[#2. Creating Our First Secret Message|2. Creating Our First Secret Message]]
- [[#3. Finding an Encryption Command|3. Finding an Encryption Command]]
- [[#4. Encrypting Our Message|4. Encrypting Our Message]]
- [[#5. Decrypting Our Message|5. Decrypting Our Message]]
	 - [[#What Happens if We Use the Wrong Key?|What Happens if We Use the Wrong Key?]]
- [[#6. Generating an RSA Key Pair|6. Generating an RSA Key Pair]]
	 - [[#Extracting Our Public Key|Extracting Our Public Key]]
- [[#7. Creating a Digital Signature|7. Creating a Digital Signature]]
- [[#8. What Happens if the Message Changes?|8. What Happens if the Message Changes?]]
	 - [[#One final question|One Final Question]]
- [[#What Did We Practice?|What Did We Practice?]]
- [[#What's Next?|What's Next?]]

---

# Overview

![[lab-image.jpg]]

We've explored how encryption, public and private keys, and digital signatures help protect information. Now it's time to put that knowledge into practice!

In this lab, we'll use **OpenSSL**, a command-line tool that allows us to work directly with cryptography. We'll encrypt and decrypt messages, generate our own keys, create digital signatures, and investigate what happens when something goes wrong.

The goal isn't to memorize commands. Just like in our previous hands-on exercises, we'll practice exploring the available tools and figuring things out ourselves.

---

# 1. Getting Started with OpenSSL

Let's make sure OpenSSL is available on the computer.

Open your terminal and run:

``` shell
openssl version
```

If OpenSSL is installed, you should see its version information. 
For this lab, **OpenSSL 3.x** is recommended.

> [!NOTE]- Different Versions  
> Your version might look different, especially on macOS, where the `openssl` command may use LibreSSL.
> 
> You can install OpenSSL from [its official website](https://www.openssl.org/) or through your operating system's package manager.

OpenSSL provides built-in help that we can use to discover commands without having to memorize them.

Try:

``` shell
openssl help
```

You'll notice quite a few commands. Some deal with encryption, others with certificates, keys, and digital signatures. We don't need to understand everything yet, but knowing where to find information will become useful throughout this lab.

> [!TIP] Learn to Explore  
> OpenSSL provides help for individual commands too:
> 
> ```
> openssl <command> -help
> ```
> 
> Whenever you encounter something unfamiliar, try asking OpenSSL for help before searching elsewhere.

---

# 2. Creating Our First Secret Message

Let's begin by creating something we can encrypt. We'll use a simple text file containing a message, then see how cryptography can protect its contents.

First, create a folder for our experiments and navigate into it:

``` shell
mkdir cryptography-lab
cd cryptography-lab
```

Now create a text file containing a secret message.

**macOS / Linux**

``` text
echo "This is my secret message!" > message.txt
```

**Windows PowerShell**

``` text
"This is my secret message!" | Set-Content message.txt
```

Open `message.txt` and confirm that you can read its contents. At the moment, there's nothing protecting this information. Anyone with access to the file can read exactly what we've written.

---

# 3. Finding an Encryption Command

Earlier, we learned that **symmetric encryption** uses the same secret key to encrypt and decrypt information. Let's see how OpenSSL allows us to perform these operations.

Start by exploring the available commands again:

``` shell
openssl help
```

Look through the list and find a command called `enc`. This command allows us to encrypt and decrypt data using different symmetric encryption algorithms.

Let's investigate it:

``` shell
openssl enc -help
```

There's quite a lot of information here, but we only need a few options to get started.

Explore the help output and try to identify how we can choose an encryption algorithm, specify an input file, specify an output file, and tell OpenSSL whether we want to encrypt or decrypt something.

 You can also explore the available encryption algorithms using:

 ``` shell
openssl enc -list
 ```

Look for `aes-cbc`

> [!SUCCESS]- Answer
> 
> - `-in` specifies the input file.
>     
> - `-out` specifies the output file.
>     
> - `-e` encrypts data.
>     
> - `-d` decrypts data.
>     
> - `-aes-256-cbc` selects AES encryption with a 256-bit key in CBC mode.
>     
> 
> AES is a symmetric encryption algorithm, while CBC is one way AES can process data.

---

# 4. Encrypting Our Message

We'll use **AES-256-CBC**, a symmetric encryption algorithm that requires a **256-bit secret key**. Instead of using a password, we'll generate our own encryption key and use it to encrypt our message.

![[pki-github-appendix-algorithms-asvs.png]]
*Read more: [GitHub-Owasp-appendix-asvs](https://github.com/OWASP/ASVS/blob/master/5.0/en/0x92-Appendix-C_Cryptography.md) Image from 2026-10-22*

OpenSSL can generate cryptographically secure random bytes using the `rand` command.

Let's generate a 256-bit key:

``` shell
openssl rand -hex 32 > secret.key
```

This creates a file called `secret.key` containing 32 random bytes, represented as 64 hexadecimal characters.

Open the file and examine its contents. You'll notice that the key looks like a long sequence of random letters and numbers.

> [!IMPORTANT] Keep Your Secret Key Private  
> In symmetric encryption, the same secret key is used for both encryption and decryption. Anyone who obtains this key and the required IV can decrypt our message.
> 
> For this exercise, we'll store it in a file, but real encryption keys must be protected against unauthorized access.

AES-CBC also requires an **Initialization Vector (IV)**. This is a random value that helps ensure encrypting the same message with the same key doesn't always produce identical ciphertext.

Let's generate one:

``` shell
openssl rand -hex 16 > iv.txt
```

Unlike our secret key, the IV doesn't need to be kept secret. However, CBC requires a fresh, unpredictable IV for each encryption operation.

> [!NOTE] Why 16 Bytes?  
> AES always processes data in blocks of 128 bits (16 bytes), regardless of whether we use AES-128, AES-192, or AES-256.
> 
> That's why our encryption key is 32 bytes, while our IV is only 16 bytes.

Now that we have our secret key and IV, we can finally encrypt our message.

**macOS / Linux**

``` shell
openssl enc -aes-256-cbc -e \
  -in message.txt \
  -out message.enc \
  -K "$(cat secret.key)" \
  -iv "$(cat iv.txt)"
```

**Windows**

``` shell
openssl enc -aes-256-cbc -e `
  -in message.txt `
  -out message.enc `
  -K (Get-Content secret.key -Raw).Trim() `
  -iv (Get-Content iv.txt -Raw).Trim()
```

The `-K` option provides our encryption key, while `-iv` provides the Initialization Vector. Both values must be supplied as hexadecimal characters.

Once the command finishes, you should have the following files:

```
message.txt
message.enc
secret.key
iv.txt
```

Try opening `message.enc` in a text editor. Unlike our original file, its contents should no longer be readable. OpenSSL has transformed our plaintext into **ciphertext**, which requires the correct key and IV to recover.

Before moving on, let's experiment a little. Generate a **new IV** and use it to encrypt the original message again, saving the result as `message2.enc`. Make sure you keep the original IV in `iv.txt` so we can decrypt our first message later.

Compare `message.enc` and `message2.enc`. Are they identical, even though we used the same message and secret key?

> [!SUCCESS]- Answer  
> First, generate a new IV:
> 
> ```
> openssl rand -hex 16 > iv2.txt
> ```
> 
> Then encrypt the message again:
> 
> ```
> openssl enc -aes-256-cbc -e \
>   -in message.txt \
>   -out message2.enc \
>   -K "$(cat secret.key)" \
>   -iv "$(cat iv2.txt)"
> ```
> 
> The two encrypted files should be different, even though we used the same message and secret key.
> 
> This happens because **CBC uses the IV to introduce randomness into the encryption process**. Both files can still be decrypted using the same secret key, but each requires its corresponding IV.

> [!NOTE] A Small Security Detail  
> AES-CBC provides confidentiality but doesn't verify whether encrypted data has been modified. For real applications, authenticated encryption such as AES-GCM is generally preferred.
> 
> We're using CBC here to understand the relationship between a secret key, an IV, and encrypted data.

---

# 5. Decrypting Our Message

We've successfully encrypted a message, but encryption wouldn't be particularly useful if we couldn't recover the original information.

![[pki-symmetric-encryption-diagram.png]]

Remember that symmetric encryption uses the same secret for both operations. Since we encrypted our message using a password, we'll need that password again to decrypt it.

Return to the command's help page:

``` shell
openssl enc -help
```

Find the option that tells OpenSSL to **decrypt** rather than encrypt. Once you've found it, try completing the following command using our existing `secret.key` and `iv.txt` files.

**macOS / Linux**

``` shell
openssl enc -aes-256-cbc <decrypt-option> \
  -in message.enc \
  -out recovered.txt \
  -K "$(cat secret.key)" \
  -iv "$(cat iv.txt)"
```

**Windows PowerShell**

``` shell
openssl enc -aes-256-cbc <decrypt-option> `
  -in message.enc `
  -out recovered.txt `
  -K (Get-Content secret.key -Raw).Trim() `
  -iv (Get-Content iv.txt -Raw).Trim()
```

> [!SUCCESS]- Answer  
> **macOS / Linux**
> 
> ```
> openssl enc -aes-256-cbc -d \
>   -in message.enc \
>   -out recovered.txt \
>   -K "$(cat secret.key)" \
>   -iv "$(cat iv.txt)"
> ```
> 
> **Windows PowerShell**
> 
> ```
> openssl enc -aes-256-cbc -d `
>   -in message.enc `
>   -out recovered.txt `
>   -K (Get-Content secret.key -Raw).Trim() `
>   -iv (Get-Content iv.txt -Raw).Trim()
> ```
> 
> If everything worked, OpenSSL should create a new file called `recovered.txt` containing:
> 
> ```
> This is my secret message!
> ```

---
### What Happens if We Use the Wrong Key?

Let's deliberately make a mistake. Generate a new 256-bit key and save it as `wrong.key`, keeping our original `secret.key` unchanged.

``` shell
openssl rand -hex 32 > wrong.key
```

Now try decrypting `message.enc` again, but this time use `wrong.key` instead of `secret.key`. Save the result as `failed.txt` so we don't overwrite our successfully recovered message.

What happens?

> [!TIP] Stuck?  
> Use the same decryption command as before, but change:
> 
> - `secret.key` to `wrong.key`
>     
> - `recovered.txt` to `failed.txt`
>     

> [!SUCCESS]- Answer  
> OpenSSL will usually display an error similar to:
> 
> ```
> bad decrypt
> ```
> 
> This happens because we're attempting to decrypt the ciphertext using a different secret key from the one used during encryption.
> 
> However, AES-CBC doesn't reliably detect incorrect keys or modified ciphertext. Occasionally, decryption may appear to succeed but produce meaningless or corrupted data.

We've now demonstrated one of the most important properties of symmetric encryption: **the same secret key must be available to both the sender and the recipient**.

The IV is also required to recover the original message correctly, although unlike the secret key, it doesn't need to remain private.

> [!NOTE] A Small Security Detail  
> AES-CBC provides confidentiality but doesn't authenticate encrypted data. This means it cannot reliably detect tampering.
> 
> Modern applications generally prefer authenticated encryption, such as AES-GCM, which provides both confidentiality and integrity protection.

---

## 6. Generating an RSA Key Pair

So far, we've worked with **symmetric encryption**, where the same secret key is used for encryption and decryption. But what if we want to communicate securely without sharing a secret key beforehand?

 We've already covered this before with **asymmetric encryption**.

![[pki-asymmetric-encryption-diagram.png]]

**Which algorithm are we going to use this time?**
RSA is an asymmetric cryptographic algorithm that uses two mathematically related keys: a **public key** that can be shared and a **private key** that must remain secret.

Before generating anything, let's find out which public-key algorithms OpenSSL supports.

Start by exploring:

``` shell
openssl list -help
```

Find the option that displays the available **public-key algorithms**, then run it.

> [!SUCCESS]- Answer
> 
> ``` shell
> openssl list -public-key-algorithms
> ```
> 
> Look through the results. Can you find **RSA**?
> 
> Look for: 
>  ```
> Name: OpenSSL RSA implementation
 > IDs: { 1.2.840.113549.1.1.1, 2.5.8.1.1, RSA, rsaEncryption } @ default 
 > ```
  
Now that we've identified RSA, we need to find the OpenSSL command responsible for generating private keys.

Explore the available commands:

``` shell
openssl help
```

Look for a `standard command` related to **generating private keys** AKA `genpkey`. 
Once you've found it, explore its options using `-help`.

> [!SUCCESS]- Answer
> 
> ```
> openssl genpkey -help
> ```
> 
> The `genpkey` command generates private keys for public-key cryptographic algorithms, including RSA. 
> 
> Extra useful here is checking for `-pkeyopt` and `-out`

Our goal is to generate an **RSA private key** and save it as `private.pem`.

Remember the table comparing cryptographic security strengths? RSA belongs to the **Integer Factorization** category. According to the table, a **15360-bit RSA key** provides approximately **256 bits of security strength**, equivalent to AES-256.

![[pki-github-appendix-algorithms-asvs.png]]
*Read more: [GitHub-Owasp-appendix-asvs](https://github.com/OWASP/ASVS/blob/master/5.0/en/0x92-Appendix-C_Cryptography.md) Image from 2026-10-22*

We'll use this key size to maintain the same security strength as our earlier symmetric encryption exercise. However, larger RSA keys require significantly more processing power and take longer to generate.

The command will look something like this:

``` shell
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:15360 -out private.pem
```

Executing this command will take anywhere between 30 seconds to several minutes. 
Grab some water and wait.

> [!NOTE] Why Do We Use PEM Files?  
> **PEM (Privacy-Enhanced Mail)** originated in the early 1990s as a standard for securing email communications. Although the original technology is largely obsolete, its text-based format became widely adopted for storing cryptographic keys and certificates.
> 
> We use PEM because it's **widely supported, easy to recognize, and convenient to transfer**. It represents binary data as Base64-encoded text, surrounded by recognizable headers such as `-----BEGIN PRIVATE KEY-----`.
> 
> Unlike DER, which stores data in binary form, PEM can be opened and inspected in a text editor.
> 
> **Important:** PEM is a file format, not an encryption method. A private key stored in a `.pem` file isn't necessarily encrypted or password-protected.

---

### Extracting Our Public Key

We've generated our private key, but how do we obtain the corresponding public key?

Explore the available OpenSSL commands again:

``` shell
openssl help
```

Look for a command that handles **public and private keys**, then inspect its help options. Find an option for exporting a public key.

> [!TIP] Stuck?  
> Look for the `pkey` command and explore:
> 
> ``` shell
> openssl pkey -help
> ```
> 
> Pay particular attention to `-in`, `-pubout`, and `-out`.

Once you've identified the options, try extracting the public key from `private.pem` and saving it as `public.pem`.

> [!SUCCESS]- Answer
> 
> ``` shell
> openssl pkey -in private.pem -pubout -out public.pem
> ```
> 
> We now have two files:
> 
> - `private.pem` contains our private key.
>     
> - `public.pem` contains our public key.
>     
> 
> Both belong to the same RSA key pair.

> [!NOTE] Keep Your Private Key Safe  
> The private key must remain secret, while the public key can be shared. For simplicity, our private key is stored without password protection in this exercise. In real applications, private keys need appropriate protection.

---

# 7. Creating a Digital Signature

Now that we have a public and private key, let's use them for something different: **digital signatures**.

Earlier, we learned that digital signatures allow us to verify whether information has been modified and whether it was signed using the private key corresponding to a particular public key.

We already have everything we need: our original message, a private key, and its corresponding public key.

Let's sign our message:

``` shell
openssl dgst -sha256 -sign private.pem -out signature.bin message.txt
```

This command uses SHA-256 to hash our message and our RSA private key to create a digital signature. The resulting signature is stored in `signature.bin`.

But how can someone else verify that signature without knowing our private key?

That's where the public key comes in.

Explore:

``` shell
openssl dgst -help
```

Find the options that allow us to verify a signature using a public key. Your task is to verify `signature.bin` against our original `message.txt`.

> [!TIP] Stuck?  
> Look for the options `-verify` and `-signature`.
> 
> You'll need to provide the public key, the signature file, and the original message.

> [!SUCCESS]- Answer
> 
> ```
> openssl dgst -sha256 -verify public.pem -signature signature.bin message.txt
> ```
> 
> If everything matches, OpenSSL should display:
> 
> ```
> Verified OK
> ```
> 
> This confirms that the signature matches the message and the supplied public key.

---

# 8. What Happens if the Message Changes?

We've successfully created and verified a digital signature. But one of the most important properties of digital signatures is their ability to detect changes to the original information.

Let's test that ourselves.

Open `message.txt` and change just one character. It doesn't matter what you change, as long as the message is no longer identical to the one we signed.

Save the file and run the verification command again:

```
openssl dgst -sha256 -verify public.pem -signature signature.bin message.txt
```

Notice what happens. We're still using the same public key and signature, but the original message has changed.

> [!SUCCESS]- Answer  
> OpenSSL should display:
> 
> ```
> Verification failure
> ```
> 
> Even a tiny change to the original message causes signature verification to fail.
> 
> This happens because the modified message produces a different hash, which no longer matches the information protected by the original signature.

---
### One final question

We've seen how digital signatures can detect changes, but there's still an important problem.

What if someone creates their own key pair, signs a fake message, and gives us their public key?

The signature could still verify successfully, because the public key matches the private key used to sign it. But that doesn't prove the key belongs to the person they claim to be.

This is precisely why **digital certificates and PKI** exist. They help us establish trust in the public keys we receive.

---

# What Did We Practice?

In this lab, we used OpenSSL to explore cryptography through practical experiments. We encrypted and decrypted messages using AES, generated an RSA key pair, created digital signatures, and discovered how even a small change to a message can cause signature verification to fail.

We also practiced using OpenSSL's built-in help to find commands and options independently, rather than simply memorizing them.

Most importantly, we've started connecting the theoretical concepts we've learned to real cryptographic operations.

---

# What's Next?

We've generated our own keys and created digital signatures, but how can we know who actually owns a public key?

Next, we'll explore **X.509 certificates**, Certificate Signing Requests (CSRs), and how Certificate Authorities establish trust. We'll also see how certificates are used to secure HTTPS connections.

Continue on: [[PKI - Digital Certificate & CSR]]