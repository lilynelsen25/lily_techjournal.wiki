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

