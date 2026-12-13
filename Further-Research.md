# Further Research

| Lecture | Questions |
|---|---|
| [L01 Introduction](L01-Introduction) | [WannaCry](#q-how-did-wannacry-spread-on-its-own) |
| [L02 Virtualization](L02-Virtualization) | [Meltdown in the cloud](#q-why-are-meltdown-and-spectre-especially-dangerous-in-the-cloud) |
| [L03 Command Line](L03-Command-Line) | [Wildcard injection](#q-how-can-a-filename-attack-a-script) · [sudo vs root](#q-why-is-sudo-safer-than-logging-in-as-root) |
| [L04 Operating System Security](L04-Operating-System-Security) | [sudo find](#q-what-does-a-sudo-rule-for-find-really-grant) · [Thunderspy](#q-why-do-permissions-not-stop-a-thunderbolt-dma-attack) |
| [L05 Cryptography](L05-Cryptography) | [Forward secrecy](#q-can-recorded-tls-traffic-be-read-if-the-server-key-is-stolen-later) |
| [L07 Network Security](L07-Network-Security) | [HTTPS inspection](#q-how-can-https-inspection-weaken-security) |
| [L08 Web Security](L08-Web-Security) | [CSRF vs XSS](#q-what-is-csrf-and-how-does-it-differ-from-xss) |
| [L09 AI Security](L09-AI-Security) | [Hong Kong deepfake](#q-what-happened-in-the-2024-hong-kong-deepfake-scam) |
| [L11 Principles of Defense](L11-Principles-of-Defense) | [BeyondCorp](#q-how-does-beyondcorp-trust-a-device-and-what-is-its-weak-point) |
| Privacy | [k-anonymity](#q-how-does-k-anonymity-protect-people-in-published-data) |
 
---


### Q: How did WannaCry spread on its own?
**Raised in:** [L01 Introduction](L01-Introduction)
 
**Answer:** WannaCry (2017) was a ransomware worm that scanned for machines with SMB (port 445) open and exploited the SMBv1 flaw MS17-010 using EternalBlue, an NSA exploit leaked by the Shadow Brokers. The flaw allowed remote code execution, so no user had to click anything, and each victim started scanning for the next. A patch had been out for two months, so only unpatched systems were hit.
 
**Sources:** [Wikipedia – WannaCry](https://en.wikipedia.org/wiki/WannaCry_ransomware_attack) · [Microsoft MS17-010](https://learn.microsoft.com/en-us/security-updates/securitybulletins/2017/ms17-010)


