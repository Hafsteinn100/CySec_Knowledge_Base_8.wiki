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




### Q: Why are Meltdown and Spectre especially dangerous in the cloud?
**Raised in:** [L02 Virtualization](L02-Virtualization)
 
**Answer:** Customers' VMs share the same physical CPU caches, and the hypervisor only isolates them logically. Speculative execution leaves traces of other tenants' data in the cache that an attacker can read by timing, with no crash and no log entry. Customers can't choose their neighbours, and the fixes (disabling SMT, dedicated hosts) cost performance.
 
**Sources:** [meltdownattack.com](https://meltdownattack.com/)



### Q: How can a filename attack a script?
**Raised in:** [L03 Command Line](L03-Command-Line)
 
**Answer:** The shell expands `*` before the program runs, so a file named `-rf` turns `rm *` into `rm -rf …` and is read as an option (wildcard injection). Prevent it with `rm -- *` (ends option parsing) or `rm ./*` (no name starts with `-`).
 
**Sources:** [GNU Bash – Filename Expansion](https://www.gnu.org/software/bash/manual/html_node/Filename-Expansion.html)




### Q: Why is sudo safer than logging in as root?
**Raised in:** [L03 Command Line](L03-Command-Line)
 
**Answer:** With sudo you have root only for one command (least privilege), so typos and hijacked sessions do less damage. Every sudo command is logged with the user's name, giving an audit trail that a shared root login lacks.
 
**Sources:** [Sudoers manual](https://www.sudo.ws/docs/man/sudoers.man/)




### Q: What does a sudo rule for `find` really grant?
**Raised in:** [L04 Operating System Security](L04-Operating-System-Security)
 
**Answer:** Full root: `sudo find . -exec /bin/sh \; -quit` starts a shell that inherits uid 0, because the rule names a program, not what it can do. If the goal is reading logs, give read access instead (the `adm` group or an ACL) without sudo.

**Sources:** [GTFOBins – find](https://gtfobins.github.io/gtfobins/find/)


### Q: Why do permissions not stop a Thunderbolt DMA attack?
**Raised in:** [L04 Operating System Security](L04-Operating-System-Security)
 
**Answer:** Thunderbolt devices can read RAM directly without going through the kernel, where accounts and permissions are enforced. Thunderspy showed this can expose a sleeping laptop's disk-encryption key. Defences: an IOMMU (Kernel DMA Protection), firmware updates, and shutting down instead of sleeping.
**Sources:** [thunderspy.io](https://thunderspy.io/)


### Q: Can recorded TLS traffic be read if the server key is stolen later?
**Raised in:** [L05 Cryptography](L05-Cryptography)
 
**Answer:** Not with forward secrecy. TLS 1.3 agrees a fresh Diffie-Hellman key for each session and discards it, while the long-term key only signs the handshake, so old recordings stay encrypted.
**Sources:** [Wikipedia – Forward secrecy](https://en.wikipedia.org/wiki/Forward_secrecy) · [RFC 8446](https://datatracker.ietf.org/doc/html/rfc8446)


### Q: How can HTTPS inspection weaken security?
**Raised in:** [L07 Network Security](L07-Network-Security)
 
**Answer:** The inspecting box acts as a man-in-the-middle with a company root CA installed on all devices, which breaks end-to-end encryption and makes that CA a single high-value target. A 2017 study found that most intercepted connections had weaker security than the browser alone.
 
**Sources:** [Durumeric et al., NDSS 2017](https://www.ndss-symposium.org/ndss2017/ndss-2017-programme/security-impact-https-interception/)
 
### Q: What is CSRF, and how does it differ from XSS?
**Raised in:** [L08 Web Security](L08-Web-Security)
 
**Answer:** In CSRF another website makes your browser send a request to a site you're logged into, and your cookie goes along automatically. XSS runs script inside the trusted site and can read its data; CSRF only sends requests. Defences: anti-CSRF tokens and `SameSite` cookies.
 
**Sources:** [OWASP – CSRF](https://owasp.org/www-community/attacks/csrf)

### Q: What happened in the 2024 Hong Kong deepfake scam?
**Raised in:** [L09 AI Security](L09-AI-Security)
 
**Answer:** An Arup finance employee joined a video call where the "CFO" and colleagues were all deepfakes, and made 15 transfers totalling about US$25.6 million. Prevention: confirm payments through a separate trusted channel (call back on a known number) and require approval by more than one person.
 
**Sources:** [Fortune, May 2024](https://fortune.com/europe/2024/05/17/arup-deepfake-fraud-scam-victim-hong-kong-25-million-cfo/)
 
### Q: How does BeyondCorp trust a device, and what is its weak point?
**Raised in:** [L11 Principles of Defense](L11-Principles-of-Defense)
 
**Answer:** A device is trusted only if it is in the company inventory, has a device certificate and is up to date; an access proxy checks every request (complete mediation). The proxy is a single point of failure: if it is down nobody can work, and if it is compromised the attacker reaches everything.
 
**Sources:** [Ward & Beyer, BeyondCorp](https://research.google/pubs/pub43231/)
 
### Q: How does k-anonymity protect people in published data?
**Raised in:** 2025 exam, question 26
 
**Answer:** Quasi-identifiers such as age and postcode are generalised (age 34 → 30–39) so each record matches at least k−1 others, and no one can be singled out. If a whole group shares the same sensitive value, it still leaks (fix: l-diversity).
 
**Sources:** [Wikipedia – k-anonymity](https://en.wikipedia.org/wiki/K-anonymity)
 