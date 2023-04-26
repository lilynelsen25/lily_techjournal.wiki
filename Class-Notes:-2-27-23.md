# Cryptography

**Cryptography** (crypto)– study of how to mathematically encode & decode messages
* Caesar Cipher - All letters rotated by a set number (A->B, B->C, etc)
* Vigenere Cipher - Uses interwoven Caesar ciphers to encrypt text.


## Encryption Basics:

**Issues:**

* Algorithm privacy, no true randomness, encryption impacts CPU and network performance, as processing power increases, encryption codes easier to break and more powerful encryption becomes possible 

**2 Main Types:**
* Symmetric - Shared key
* Asymmetric - public & private keys
* Hashing - One way encryption

A good encryption seems random, equal chance a bit could be a 1 or 0

## Symmetric Encryption

Two types of symmetric cryptography: stream mode or block mode 

**Block Ciphers:**
Block of bits encrypted at a time
* Examples: Data Encryption Standard (DES), Triple DES, Advanced Encryption Standard (AES), Internal Data Encryption Algorithm (IDEA), Blowfish, Skipjack, etc.
* DES and Triple DES are easily broken, use AES when possible

**Stream Ciphers**
* Faster than block ciphers
* Encrypts one byte of plaintext at a time
* Uses Keystream - infinite sequence of random bits used as key

## Key Distribution:

* Distribution of the key and managing the key between different sets of users is the most challenging task. 
* Symmetric key cryptography is more useful for encryption of files or file systems in the local machines and less useful for communication between the two systems in the network because of “key distribution” challenges.
