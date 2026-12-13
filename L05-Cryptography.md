# L05 — Cryptography

## 1.Private Key = random number

* A private key is just a big random number. If it can be guessed everything built on it breaks
* Example: eMudhra CA keys were tiny numbers like 4, so fake certs could be made that browsers trusted

## 2. The five primitives

<h2 data-heading="2. The five primitives" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">2. The five primitives</h2>
Primitive | What it is | Provides | Missing
-- | -- | -- | --
Hash | one-way, fixed size, same input = same output | integrity | secrecy, authenticity (Eve can swap message and hash)
Symmetric | one shared key, fast | confidentiality | integrity on its own
Asymmetric | public + private key | confidentiality without a shared secret | slow, only small inputs
MAC(HMAC) | hash with a key, needs a pre-shared secret | integrity + authenticity | non-repudiation, replay protection
Signature | hash of the message signed with the private key | integrity + authenticity + non-repudiation | (anyone can verify with the public key)



