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




