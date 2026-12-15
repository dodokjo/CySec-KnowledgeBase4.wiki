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

### Weak Private Keys and Certificate Authorities

**The eMudhra keys were valid for about eighteen months before anyone noticed. What check would have caught a one-byte private key at issuance, and why does no authority appear to run it?**

A weak-key screening check could have detected that the private keys belonged to an extremely small and predictable range of values.

Normal certificate validation checks whether a certificate is valid, correctly signed and connected to a trusted Certificate Authority. However, it does not necessarily verify that the private key was generated using sufficient randomness.

A weak private key can still produce mathematically valid signatures. Therefore, normal functionality tests may not detect the weakness.

This problem demonstrates that strong cryptographic algorithms cannot guarantee security if key generation is insecure.

Possible preventive measures include:

- Using a Cryptographically Secure Pseudorandom Number Generator (CSPRNG).
- Using trusted cryptographic libraries and secure key generation procedures.
- Screening public keys for known weak-key patterns.
- Using Hardware Security Modules (HSMs) to generate and protect sensitive keys.
- Revoking and replacing certificates associated with compromised keys.

The lecture does not establish why individual Certificate Authorities failed to perform this specific check.

Sources:
- Lecture 05 slides.
- [Red Hat – eMudhra Security Advisory](https://access.redhat.com/security/vulnerabilities/RHSB-2026-012)
- [NIST – Key Management](https://csrc.nist.gov/projects/key-management)

### Password Managers and Work Factors

**Why is a password manager's master password not subject to the work-factor argument in the same way?**

A normal authentication server must process login requests from many users. Therefore, an excessively expensive password hashing function could increase server resource consumption and affect performance.

A password manager typically derives an encryption key when the user unlocks the vault. Because this operation happens less frequently and often locally, a higher computational cost may be acceptable.

However, the work-factor argument still applies. If an attacker obtains an encrypted password vault, they may attempt to guess the master password offline.

Security depends on:

- A strong, long and unpredictable master password.
- A secure password-based key derivation function.
- An appropriate work factor.
- A unique random salt.
- Secure protection of the encrypted vault.

Argon2id increases the computational and memory costs of password guessing.

A high work factor improves security but does not compensate completely for a weak master password.

Sources:
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- [RFC 9106 – Argon2](https://www.rfc-editor.org/rfc/rfc9106)

### Post-Quantum Cryptography

**Post-quantum key exchange: which rows of the table above are actually threatened, and which are not?**

Large-scale quantum computers would affect different cryptographic mechanisms in different ways.

Shor's algorithm threatens traditional public-key cryptography based on integer factorization and discrete logarithms, including RSA, Diffie-Hellman and elliptic-curve cryptography.

Grover's algorithm provides a theoretical speed improvement for searching possible values, affecting the security margins of symmetric encryption and hash functions.

| Cryptographic Mechanism | Quantum Computing Impact |
| --- | --- |
| Cryptographic Hash | Reduced security margins, but not completely broken. |
| Password Hashing | Password guessing may become more efficient, but strong passwords and expensive key derivation remain important. |
| Symmetric Encryption | Reduced effective security against theoretical quantum search. Larger keys, such as AES-256, provide stronger security margins. |
| Asymmetric Encryption | Traditional RSA and elliptic-curve encryption are seriously threatened by sufficiently powerful quantum computers. |
| MAC / HMAC | Generally less affected than traditional public-key cryptography when appropriate algorithms and key sizes are used. |
| Digital Signature | Traditional RSA, DSA and elliptic-curve signatures are threatened. Post-quantum signature algorithms are needed. |
| Key Agreement | Traditional Diffie-Hellman and ECDH are threatened. Post-quantum alternatives are needed. |

NIST has standardized post-quantum algorithms, including:

- ML-KEM: A mechanism for establishing shared secrets.
- ML-DSA: A post-quantum digital signature algorithm.
- SLH-DSA: A hash-based digital signature algorithm.

The main conclusion is that traditional public-key cryptography requires replacement, while symmetric encryption and hashing generally require appropriate security parameters rather than complete replacement.

Sources:
- [NIST Post-Quantum Cryptography](https://csrc.nist.gov/projects/post-quantum-cryptography)
- [FIPS 203 – ML-KEM](https://csrc.nist.gov/pubs/fips/203/final)
- [FIPS 204 – ML-DSA](https://csrc.nist.gov/pubs/fips/204/final)
- [FIPS 205 – SLH-DSA](https://csrc.nist.gov/pubs/fips/205/final)

### Forward Secrecy

**What stops an attacker who records today's traffic from reading it after stealing the server's key next year?**

Forward Secrecy, also called Perfect Forward Secrecy (PFS), protects previous encrypted communications against the later compromise of long-term private keys.

Instead of using the server's permanent private key directly to encrypt all communication, modern protocols can establish temporary session keys using ephemeral key agreement.

Examples include:

- DHE: Ephemeral Diffie-Hellman.
- ECDHE: Ephemeral Elliptic-Curve Diffie-Hellman.

The temporary key agreement secrets are discarded after use.

If the server's long-term private key is compromised later, previously recorded communications remain protected, provided that the temporary secrets were securely erased and the underlying cryptography remains secure.

However, forward secrecy does not protect a session if its session keys are compromised directly.

It also does not automatically protect traditional Diffie-Hellman exchanges against future quantum computers.

Sources:
- [RFC 8446 – TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)
- Lecture 05 slides.

### Lab 5 – Privilege Escalation

**What is privilege escalation, and why is it dangerous?**

Privilege escalation occurs when a user or process obtains permissions beyond those originally intended.

In Lab 5, the virtual machine contains three independent security misconfigurations involving SUID, sudo and cron.

These weaknesses demonstrate how incorrect system configuration can undermine operating system security, even when authentication mechanisms are working correctly.

**What are the differences between the three privilege escalation vectors?**

| Vector | Security Misconfiguration | Prevention |
| --- | --- | --- |
| SUID | An insecure privileged executable has the SUID permission enabled. | Remove unnecessary SUID permissions, audit privileged executables and keep software updated. |
| Sudo | A low-privilege user has excessive permissions through sudo. | Restrict sudo permissions to necessary administrative operations and apply least privilege. |
| Cron | A privileged scheduled task depends on a file that an unauthorized user can modify. | Restrict ownership and write permissions on scheduled scripts and their directories. |

**What is LinPEAS, and what are its limitations?**

LinPEAS is a Linux security enumeration tool that identifies potential privilege escalation weaknesses and insecure system configurations.

However, automated security enumeration has limitations:

- A reported finding does not automatically prove that a vulnerability is exploitable.
- Some findings may be false positives.
- Automated tools may miss unusual or application-specific weaknesses.
- Findings require manual investigation and verification.
- Security enumeration should only be performed on authorized systems.

**How does privilege escalation relate to cryptographic security?**

Strong cryptography cannot fully protect information if an unauthorized user obtains administrative privileges.

A compromised privileged account may expose sensitive information such as:

- Private cryptographic keys.
- Password databases.
- Application secrets.
- Decrypted information in memory.
- Security configurations.

Therefore, cryptography must be combined with operating system security, access control, least privilege, secure key storage and system monitoring.

Sources:
- Lab 5: The Root of Chaos.
- [PEASS-ng Documentation](https://github.com/peass-ng/PEASS-ng)
- [Sudo Documentation](https://www.sudo.ws/docs/man/sudoers.man/)
- [Linux Manual – File Permissions](https://man7.org/linux/man-pages/man2/chmod.2.html)
- [Linux Manual – Crontab](https://man7.org/linux/man-pages/man5/crontab.5.html)
- [NIST – Key Management](https://csrc.nist.gov/projects/key-management)