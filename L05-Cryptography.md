****# L05 — Cryptography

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

* The Server only stores the fingerprint (hash) of the password, never the password
* At login it hashes what was typed and compares
* Normal hashes like SHA-256 are too fast. A thief with the database can try billions of guesses per second
* So passwords use a slow hash : **Argon2id** (best), scrypt, bcrypt , PBKDF2.
  The slowness can be turned up over time


|---|---|---|---|
|**Salt**|**Pepper**|**Nonce**|
|What|random extra value per user| one secret value for the whole system| random number used once|
|Secret?|no|yes|no|
|Kept in| database|seperate vault|sent with the message|
|Stops| premade hash lists (rainbow tables)|cracking if only the database is stolen| sending an old message again (replay)|


* Salt : two users with "123456" gets different hashes, so each account has to be cracked one by one
* Cracking = try common leaked passwords + small passwords + small changes (add 2024, capital letter, a to @)
* Wi-Fi (WPA2) uses the network name as the salt , so "NETGEAR" is easier to crack than a unique name


## 5. Randomness

* Every key, salt and nonce has to be truly unguessable
* PRNG, = looks random but can be predicted. Not for keys
* CSPRNG = can't be predicted. Safe
* Random numbers come from the OS (/dev/urandom), never homemade
* Same nonce used twice when signing = private keys leaks
* A badly made key(like a CA key that was just "4") still works normally , so nobody notices until someone guesses it

## 6. Using both kinds together 

* Slow mailbox method (**Diffie -Hellman**) to agree on a shared key
* Fast house-key method to encrypt the actual data
* Diffie - Hellman : both sides mix their own secret with the other's public value and get the same key, without sending it
* Used in HTTPS , SSH , WhatsApp , WPA3 WIFI 
* Problem : it doesn't show who is on the other side. An attacker can sit in the middle and talk to both = **Man in the Middle**. Certificates fix this



## 7. Certificates

* A certificate = an ID card for a website: "this key belongs to bank.com",
  signed by a trusted authority (CA)
* Format: X.509
* Chain : website cert signed by an intermediate CA, signed by a root CA, and the root is built into the browser/OS
* If one CA messes up, everyone is affected because the browser trusts all built-in-roots
* Certificate Transparency = every certificate is written in a public log. Browsers rejects certs that arent in it, so fakes get noticed



## 8. Keys


* ssh-kegyen -t ed25519 makes two files:
   * id_ed25519.pub = public, fine to share
   * id_ed25519 = private, never share
* Key leaked = replace it and everything that trusted it


## 9.Rules

* Don't make your own crypto, use a known library
* No private keys in git or logs
* Random numbers from the OS
* Replace leaked or weak keys
* Renew certificates before they expire
* Salt passwords, make hashing slower over time
* Always AEAD encryption



## 10. Further Studies / Good stuff to know:

* **Catching a tiny CA key**: try small numbers as the private key and see if one fits. Nobody checked because a weak key still works

* **Password manager**: the master passwords unlock the vault on the device, not on a server. If the vault is stolen, only the strength of the master password protects it

* **Quantum Computers**: break the mailbox-type crypto (Diffie- Hellman), signatures, certificates). Hashes and AES are mostly fine with bigger keys (AES-256)

* **Forward secrecy**: every session gets a temporary key that's thrown away after. Stealing the server's main key later doesn't unlock old recorded traffic.



