# L05 — Cryptography

## 1.Private Key = random number

* A private key is just a big random number. If it can be guessed everything built on it breaks
* Example: eMudhra CA keys were tiny numbers like 4, so fake certs could be made that browsers trusted

## 2. The five primitives

| Primitive | What it is | Provides | Missing |
|---|---|---|---|
| **Hash** | one-way, fixed size, same input = same output | Integrity | secrecy, autheniticity (Eve can swap message and hash) |
| **Symmetric** | one shared key, fast | confidentiality | integrity on its own |
| **Asymmetric** | public + private key | confidentiality without a shared secret | slow, only small inputs|
| ** MAC** (HMAC | hash with a key, needs a pre - shared secret | integrity + authenticity | non-repudation , replay protection |
| **Signature** | has of the message signed with the private key | integrity + authenticity + non reputation | (anyone can verify with the public key) |


Good crypto hash: 

* can't go backwards from the hash to the input
* can't find a second input  with the same hash
* can't find any two inputs with the same hash
* change one letter and the whole hash changes

Which one to use:

* Check that a file didn't get damaged: hash
* store passwords : **Argon2id**
* send secret data: symmetric encryption in **AEAD** mode (encrypts and checks nothing was changed)
* proved a message is real to someone else who has the same key: MAC
* prove a message is real to anyone: signature
* make a shared key with a stranger : Diffle- Hellman + certificate


## 3. When is a hash broken

Three ways to break a hash:

|---|---|---|
|**Attack**|**In simple words**|**When it's needed**|
|Preimage|have a file, make a different file with the same hash|faking a contract that's already signed|
|Collision|make any two files with the same hash|attacker writes two contracts, victim signs the harmless one, attacker swaps it|


* **MD5** and **SHA-1** are broken (collision found), so don't use them for signing



## 4.Storing passwords

* The server never saves the passwords, only its hash. At login it hashes what was typed and compares
* Normal hashes like SHA-26 are too fast. If the database gets stolen, the attacker can try billions of guesses per second
* So use a slow password hash: **Argon2id** (best) , scrypt, bcrypt , PBKDF2
* These have a setting for how slow they are, and it should go up over time as computers get faster

Salt, pepper and noce:






