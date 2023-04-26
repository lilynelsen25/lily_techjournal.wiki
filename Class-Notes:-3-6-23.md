# Cryptography

## Asymmetric Encryption

> There are two problems with symmetric key cryptography:
* Distribution of key – Secret key sharing among senders and receivers. 
* Authenticity – Trust and Authenticity of two parties.

> The Public Key Cryptography (PKC) concept was invented by Whitefield Diffie and Martin Hellman in 1976
* only the public key is shared
* private keys are not transmitted or shared

### Why Asymmetric Key Cryptography?

So two strangers can talk privately on Internet

> Ex: Bob wants to talk to Alice & Carol secretly
* Instead of sharing different pairs of secret keys with each (as in symmetric key crypto)
* Bob has 2 keys: public key and private (or secret) key
* Alice and Carol can send secrets to Bob encrypted with his public key
* Only Bob (with his secret key) can read them

![Picture1](https://user-images.githubusercontent.com/90794089/234722291-2052b9bf-3b67-40de-929f-fb9ffb2798ca.png)

### Types of Asymmetric Encryption:

**RSA (Rivest, Shamir, Adleman) Encryption:** 
1. Computes the product of two large prime numbers of equal length: (n = p * q). The length is usually 154-bit or 512-bit.
2. Chooses a random public key, e, so that e < n and relatively prime to the product of (p-1)(q-1).
3. Computes the private key component, d, using the equation: d = e-1 mod [(p-1)(q-1)].
4. The private key is then expressed as (d,n) and the public key is expressed as (e,n).
5. To encrypt a message, p, the formula is c = p^e mod n where c is the final ciphertext.  To decrypt a message, the formula is p = c^d mod n.

There’s also Diffie Hellman, and Digital Signature Algorithm 

**CIA Triad:** Combination of Public and Private keys can be used to ensure Confidentiality, Authenticity, or both. 

### Advantages of Public Key Cryptography: 

* Another key cannot be derived from one key
* The confidentiality of the message can be ensured by using the public key cryptography
* It is possible to establish authentication of the sender by using public key cryptography (digital signature)
* It is possible to ensure the confidentiality and authentication of the message at the same time
* It is possible to use public key cryptography for session key exchange

## Symmetric vs. Asymmetric Key Cryptography: 

**Symmetric-Crypto (DES, 3DES, AES)**
* Efficient (smaller keys / faster encryption) because of simpler operations (e.g. discrete log)
* Key agreement problem
* Online

**Asymmetric-Crypto (RSA, ECC)**
* RSA 1000x slower than DES, more complicated operations (e.g. modular exponentiation)
* How to publish public keys? Requires PKI / CAs
* Offline or Online

**A public key infrastructure consists of...**
* A Certificate Authority (CA) that issues and verifies digital  certificates. A certificate includes the public key or information about  public key
* A registration Authority (RA) which verifies the user’s authenticity for CA before CA issues
* a digital certificate
* A secured storage place to hold the certificates and public keys
* A certificate management system
* Hardware, software, policies, procedures, and people used to create, manage, and revoke  digital certificates along with the distribution and storage of the digital certificates

## Certificate Authority

* Responsible for issuing certificates. 
* Issues the digital certificate based on the recommendation of RA. 
* Digital certificate is signed by the CA using its own private key.
* The CA issues the certificate which contains the public key of the party who owns the certificate. 
* Can issue a certificate only  after it confirms all the credentials to prove your identity. Once identity is proved, it stamps the certificate to prevent Modifications of the details contained in the certificate
* Trusted third party: CA verifies people’s identities
* Authenticates Bob & creates public key certificate (binds Bob’s identity to his public key)
* CA also revokes keys and certificates → Certificate Revocation List: compromised keys
* Public Key Infrastructure (PKI): CA + everything required for public key encryption

### Digital Certificate

* Provides an electronic identity to conduct secure transactions by providing your identity (authentication). It is similar to a passport or driver’s license. 
* An organization can provide authentication for all the transactions. 
* Assures identity among all the parties involved in the transactions. 
* Uses public key cryptography to verify the integrity of the certificate itself.
* Common format of digital certificate defined by the CCITT X.509 standard. 

## Cryptanalytic Attacks
* Ciphertext-only  try algorithm different cyphertext to find patterns 
* Known-plaintext, able to deduce algorithm from plaintext and ciphertext
* Chosen-plaintext – able to select plaintext
* Chosen-ciphertext – able to decrypt chosen ciphertext
* Brute force vs. dictionary attacks 
* Man-in-the-middle – sniff encryption key
* Meet-in-the-middle – have both plaintext and ciphertext. Work at encrypting plaintext and decrypting ciphertext.
* Recreate the key – try to guess random number used to generate encryption key
* Rubber hose – steal them

# Hashing

* also called message digests
* use a fixed length hash value to transform the data
* makes it difficult  for someone to decrypt or change the data without affecting the hash value, thus securing the data from intruders.
* Hashing functions are one-way mathematical functions that are easy to compute but hard to reverse

## Hashing In Cryptography
* A hashing function is applied to the message.
* Result (digest) should be a unique set of values
* If a slightly different message is sent, a different hash digest is generated.
* If a message is tampered with , the digests won’t match.
* The hash function should be fast.
* Should not be able to get the same digest from two different messages.

### Hashing Algorithms
* MD5: Message Digest X
* SHA-1: Secure Hash Algorithm X
* SHA-256

## Non-Repudiation

* the assurance that someone cannot deny something. 
* refers to the ability to ensure that a party to a contract or a communication cannot deny the authenticity of their signature on a document or the sending of a message that 
* they originated.
* http://searchsecurity.techtarget.com/definition/nonrepudiation
* means of authentication cannot later be refuted—the user cannot later deny that he or she performed the activity   
* https://www.us-cert.gov/sites/default/files/publications/infosecuritybasics.pdf
* **Digital Signatures can be used to ensure non-repudiation**
