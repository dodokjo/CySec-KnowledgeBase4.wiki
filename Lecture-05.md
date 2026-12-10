# Lecture 5 – Cryptography

## Lecture Notes

Cryptography is used to protect confidentiality, integrity and authenticity.

Strong cryptography does not automatically mean strong security. 
Even strong mathematics cannot protect a system if the surrounding procedures are insecure.

## Five tools, five jobs
- **Hash**: One-way mathematical function, fixed size, deterministic. it provides Integrity but it does not provide Secrecy, Authenticity.
- **Symmetric encryption**: One shared key for encryption and decryption, Fast. it provides Confidentiality but it does not provide Integrity on its own.
- **Asymmetric encryption**: has keypairs public and private. it provides Confidentiality to the key holder, with no shared secret. the costs: it's slow and good for Small inputs only. (Public key locks, private key unlocks)
- **MAC — Message Authentication Code**: A hash with a key. HMAC (Hash-based MAC). it provides Integrity and Authenticity but it is not Non-Repudiation, Replay Protection. it needs a pre-shared secret.
- **Signature**: Hash the message, ”encrypt” with the private key. it provides Integrity, Authenticity, Non-Repudiation. Verifier needs only the public key.

**Encryption hides. Hashing checks. MAC authenticates. Signatures prove origin.**

## Storing a password

Passwords should be hashed rather than stored in plain text.

SHA-256 is too fast for password storage because attackers can test many guesses in a short amount of time.


Term | Where it is used | Secret?
-- | -- | --
Nonce | Encryption and sessions | No
Salt | Password hashing, unique per user | No
Pepper | Password hashing, per system | Yes


**random number generators**
PRNG | CSPRNG
-- | --
Pseudorandom Number Generator | Cryptographically Secure Pseudorandom Number Generator
Produces apparently random numbers | Produces cryptographically unpredictable numbers
Can be predicted if its internal state is known | Observing previous outputs should not allow prediction of future outputs


## Terminology Glossary
[View in the central Terminology Glossary](https://github.com/dodokjo/CySec-KnowledgeBase4/wiki/Terminology-Glossary#lecture-05---cryptography)

| Term | Definition | Context / Example | Related Concepts | Source |
|---|---|---|---|---|
| Cryptography | The use of mathematical techniques to protect information and communications. | Protecting sensitive information transmitted over the internet. | Confidentiality, Integrity, Authenticity | Lecture 05 slides |
| Cryptographic Hash | A one-way function that produces a fixed-length digest from input data. | Comparing file hashes to detect accidental changes. | Integrity, SHA-256, Collision Resistance | Lecture 05 slides |
| Symmetric Encryption | An encryption method that uses the same secret key for encryption and decryption. | Encrypting data using a shared secret key. | Confidentiality, Shared Key, AEAD | Lecture 05 slides |
| Asymmetric Encryption | An encryption method that uses a public key for encryption and a corresponding private key for decryption. | Encrypting a message that only the intended recipient can decrypt. | Public Key, Private Key, Confidentiality | Lecture 05 slides |
| MAC (Message Authentication Code) | A cryptographic value generated using a message and a shared secret key to verify integrity and authenticity. | Verifying that a message has not been modified. | Shared Secret, Integrity, HMAC | Lecture 05 slides |
| HMAC (Hash-based Message Authentication Code) | A type of MAC constructed using a cryptographic hash function and a secret key. | Authenticating messages between systems sharing a secret key. | MAC, Cryptographic Hash, Authenticity | Lecture 05 slides |
| Digital Signature | A cryptographic mechanism that uses a private key to sign data and a public key to verify the signature. | Verifying the authenticity and integrity of signed software. | Public Key, Private Key, Non-Repudiation | Lecture 05 slides |
| AEAD (Authenticated Encryption with Associated Data) | An encryption method that provides confidentiality and integrity while also authenticating associated data. | Protecting data transmitted through an encrypted connection. | Symmetric Encryption, Integrity, Authentication | Lecture 05 slides |
| Preimage Resistance | The property of a hash function that makes finding an input matching a given hash computationally difficult. | Preventing easy recovery of an input from its hash. | Cryptographic Hash, Password Hashing | Lecture 05 slides |
| Second-Preimage Resistance | The property that makes finding a different input with the same hash as a specific existing input computationally difficult. | Preventing replacement of an existing signed document with another document having the same hash. | Cryptographic Hash, Digital Signature | Lecture 05 slides |
| Collision Resistance | The property that makes finding any two different inputs producing the same hash computationally difficult. | The SHAttered demonstration showed that two different PDF files could have the same SHA-1 hash. | SHA-1, MD5, Cryptographic Hash | [CWI – SHA-1 Collision](https://www.cwi.nl/en/news/cwi-and-google-announce-first-collision-for-industry-security-standard-sha-1/) |
| Avalanche Effect | A property where a small change in the input produces a substantial change in the resulting hash. | Changing one character in a message produces a significantly different digest. | Cryptographic Hash, Integrity | Lecture 05 slides |
| Password Hashing | Converting passwords into hashes using specialised functions designed to make password guessing expensive. | Storing an Argon2id password hash instead of a plaintext password. | Salt, Pepper, Work Factor | [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) |
| Argon2id | A memory-hard password hashing algorithm designed to resist password-guessing attacks. | Securely storing user passwords in a database. | Password Hashing, Salt, Work Factor | [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) |
| Work Factor | A configurable parameter that controls the computational cost of a password hashing function. | Increasing password hashing costs as computing hardware becomes faster. | Argon2id, Password Hashing | [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) |
| Salt | A unique random value combined with a password during hashing and stored alongside the resulting hash. | Two users with identical passwords receive different password hashes when different salts are used. | Password Hashing, Rainbow Table | [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) |
| Pepper | An additional secret value used in password hashing and stored separately from the password database. | Keeping a password pepper in a secure vault. | Salt, Password Hashing, Secret Management | [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) |
| Nonce | A value intended to be used only once within a particular cryptographic context. | Using a unique nonce for each encryption operation under the same key when required by the algorithm. | Encryption, Replay Attack, Digital Signature | Lecture 05 slides |
| Rainbow Table | A precomputed data structure used to help recover inputs corresponding to password hashes. | Unique salts prevent the same precomputed table from being reused across accounts. | Salt, Password Hashing | Lecture 05 slides |
| PRNG (Pseudorandom Number Generator) | An algorithm that generates apparently random values from an internal state. | Generating random values for a simulation. | Randomness, Internal State, CSPRNG | Lecture 05 slides |
| CSPRNG (Cryptographically Secure Pseudorandom Number Generator) | A random number generator designed to make future outputs computationally unpredictable from previously observed outputs. | Generating secure cryptographic keys using operating system randomness. | PRNG, Entropy, Key Generation | Lecture 05 slides |
| Entropy | A measure of uncertainty or unpredictability used in generating secure random values. | Insufficient entropy weakened cryptographic key generation in Debian's OpenSSL implementation. | CSPRNG, Randomness, Key Generation | [Debian Security Tracker – CVE-2008-0166](https://security-tracker.debian.org/tracker/CVE-2008-0166) |
| Key Agreement | A cryptographic mechanism allowing parties to establish a shared secret without transmitting the secret directly. | Establishing a shared encryption key using Diffie-Hellman. | Diffie-Hellman, Shared Secret, TLS | Lecture 05 slides |
| Man-in-the-Middle Attack (MitM) | An attack in which an unauthorized party intercepts and potentially modifies communications between two parties. | Unauthenticated key agreement may allow an attacker to impersonate communicating parties. | Key Agreement, Authentication, Certificates | Lecture 05 slides |
| Digital Certificate (X.509) | A digitally signed document that binds a public key to an identity according to its issuer. | A website presenting its certificate during an HTTPS connection. | Public Key, Certificate Authority, TLS | Lecture 05 slides |
| Certificate Authority (CA) | A trusted entity that issues and digitally signs certificates. | A CA issuing a certificate for a website. | Digital Certificate, Chain of Trust | Lecture 05 slides |
| Chain of Trust | A sequence of certificates linking an end-entity certificate through intermediate certificates to a trusted root. | A browser validating a website certificate against a trusted root certificate. | Root Certificate, Intermediate Certificate, Trust Store | Lecture 05 slides |
| Certificate Transparency (CT) | A system of publicly auditable, append-only logs used to monitor certificate issuance. | Monitoring publicly trusted website certificates for unexpected issuance. | Certificate Authority, Digital Certificate, Trust | [RFC 9162 – Certificate Transparency](https://www.rfc-editor.org/rfc/rfc9162) |
| Key Lifecycle Management | Managing cryptographic keys throughout their generation, storage, use, replacement and retirement. | Replacing a compromised private key and updating the systems that trust it. | Key Generation, Key Rotation, Secret Management | Lecture 05 slides |
| LinPEAS | A Linux security enumeration tool that identifies potential privilege escalation weaknesses and insecure configurations. | Reviewing permission and configuration weaknesses in an authorised laboratory VM. | Reconnaissance, Privilege Escalation, SUID, Sudo, Cron | Lab 5 |

## Additional Research

**The eMudhra keys were valid for about eighteen months before anyone noticed. What check would have caught a one-byte private key at issuance, and why does no authority appear to run it?**

Normal certificiate validation does not guarantee a secure private key - a weak key check at issuance could have detected the problem.


**Why is a password manager’s master password not subject to the work-factor argument in the same way?**

They are often human selected, the security depends on it being unpredictable - added security with Argon2id to make pw guessing expensive for an attacker.

**Post-quantum key exchange: which rows of the table above are actually threatened, and which are not?**

Symmetric cartography - Alice and bob share the same secret key

Asymmetric cartography - related key pairs, one is public, the other is secret - More threatened by quantum computing 

**What stops an attacker who records today’s traffic from reading it after stealing the server’s key next year?**

The permanent server key is not the key used to encrypt all your traffic. Temporary session keys are established and discarded after use.



