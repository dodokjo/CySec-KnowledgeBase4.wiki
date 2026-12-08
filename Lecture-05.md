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
- Non-repudiation means providing evidence that the sender signed something, so they cannot credibly deny it afterward.
- AEAD: Authenticated Encryption with Associated Data — encryption with integrity built in.

