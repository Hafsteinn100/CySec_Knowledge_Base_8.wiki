# Glossary

## Fundamentals

| Term | Definition | Context / Example | Related concepts | Source |
|---|---|---|---|---|
| Attack surface | Every way an attacker could get into a system | Open ports, login pages, USB ports, phishable staff. Turning off unused services makes it smaller | least privilege, hardening | [NIST](https://csrc.nist.gov/glossary/term/attack_surface), [L01](L01-Introduction) |
| CIA triad | The three goals of security: confidentiality (secret), integrity (unchanged), availability (working) | Ransomware breaks availability; a tampered bank record breaks integrity | defence in depth, MitM | [Wikipedia](https://en.wikipedia.org/wiki/Information_security), [L01](L01-Introduction) |
| CVE | A public ID number for a known vulnerability | CVE-2024-3094, the xz backdoor | CVSS, NVD, patching | [cve.org](https://www.cve.org/), [L01](L01-Introduction) |
| CVSS | A 0 to 10 score for how severe a vulnerability is. Severity is not the same as risk | 9.8 Critical: exploitable over the internet with no login | CVE, NVD, risk | [FIRST CVSS](https://www.first.org/cvss/), [L01](L01-Introduction) |
| Zero-day | A vulnerability thats unknown to the vendor | Patching can't help, so you rely on other defences | patching, defence in depth | [NIST](https://csrc.nist.gov/glossary/term/zero_day_attack), [L01](L01-Introduction) |
| Defence in depth | Several layers of protection, so one failing isn't the end | Firewall, patching, least privilege and logging together | least privilege, fail-safe defaults | [NIST](https://csrc.nist.gov/glossary/term/defense_in_depth), [L11](L11-Principles-of-Defense) |
| Least privilege | Give users and programs only the access they need | A web server running as its own user, not root | privilege escalation, Saltzer and Schroeder | [NIST](https://csrc.nist.gov/glossary/term/least_privilege), [L04](L04-Operating-System-Security), [L11](L11-Principles-of-Defense) |
| Fail-safe defaults | Deny by default; only allow what's explicitly permitted | A firewall that blocks everything except listed ports | least privilege, defence in depth | [Saltzer & Schroeder](https://www.cs.virginia.edu/~evans/cs551/saltzer/), [L07](L07-Network-Security), [L11](L11-Principles-of-Defense) |

## Virtualization

| Term | Definition | Context / Example | Related concepts | Source |
|---|---|---|---|---|
| Hypervisor (Type 1 vs Type 2) | Software that runs VMs. Type 1 runs on the hardware, Type 2 runs on top of an OS | Type 1: ESXi, Xen. Type 2: VirtualBox. Type 1 is smaller, so safer | VM escape, container | [NIST](https://csrc.nist.gov/glossary/term/hypervisor), [L02](L02-Virtualization) |
| Container | Isolated processes that share the host's kernel | Docker. Lighter than a VM, but a kernel bug can break the isolation | VM escape, hypervisor | [Wikipedia](https://en.wikipedia.org/wiki/OS-level_virtualization), [L02](L02-Virtualization) |
| VM escape | Breaking out of a VM to reach the host or other VMs | The runc bug (CVE-2024-21626) let attackers escape containers | hypervisor, container | [Wikipedia](https://en.wikipedia.org/wiki/Virtual_machine_escape), [L02](L02-Virtualization) |
| Side-channel attack | Leaking secrets through side effects like timing or cache use | Spectre and Meltdown leak memory through the CPU, a problem on shared cloud servers | VM escape, multi-tenant cloud | [NIST](https://csrc.nist.gov/glossary/term/side_channel_attack), [L02](L02-Virtualization) |

## OS security

| Term | Definition | Context / Example | Related concepts | Source |
|---|---|---|---|---|
| Kernel vs user space | The kernel has full control (ring 0); normal programs are restricted (ring 3) and ask the kernel through system calls | Opening a file is a system call | privilege, TCB | [Wikipedia](https://en.wikipedia.org/wiki/User_space_and_kernel_space), [L04](L04-Operating-System-Security) |
| SUID | A permission that makes a program run as its owner, not as you | passwd runs as root so you can change your password | privilege escalation, GTFOBins | [Wikipedia](https://en.wikipedia.org/wiki/Setuid), [L04](L04-Operating-System-Security) |
| Privilege escalation | Getting more access than you should have | Abusing a sudo rule, or a root cron script anyone can edit | SUID, least privilege | [Wikipedia](https://en.wikipedia.org/wiki/Privilege_escalation), [L04](L04-Operating-System-Security), Lab 5 |
| TOCTOU | Something is checked, then changed by the attacker before it's used | A file is checked, then swapped for a link to /etc/shadow before it's opened | race condition | [CWE-367](https://cwe.mitre.org/data/definitions/367.html), [L04](L04-Operating-System-Security) |
| DAC vs MAC | DAC: the owner sets permissions. MAC: the system sets them and users can't change them | DAC: chmod. MAC: SELinux, AppArmor | least privilege, access control | [NIST](https://csrc.nist.gov/glossary/term/mandatory_access_control), [L04](L04-Operating-System-Security) |

## Cryptography

| Term | Definition | Context / Example | Related concepts | Source |
|---|---|---|---|---|
| Hash function | Turns any data into a fixed-length fingerprint that can't be reversed | SHA-256 to check a download. Even one extra character changes the whole hash | integrity, salt, HMAC | [NIST](https://csrc.nist.gov/glossary/term/hash_function), [L05](L05-Cryptography) |
| Salt | Random data added to a password before hashing | Same password, different hashes, so precomputed tables don't work | hash function, password storage | [NIST](https://csrc.nist.gov/glossary/term/salt), [L05](L05-Cryptography) |
| MAC / HMAC | A tag made with a shared secret key that proves a message wasn't changed | Signing API requests. Both sides have the key, so it can't prove who sent it | hash function, digital signature | [Wikipedia](https://en.wikipedia.org/wiki/HMAC), [L05](L05-Cryptography) |
| Digital signature | Signed with a private key, checked with the public key. Proves who signed and that nothing changed | Signed software updates | certificate, public key crypto | [NIST](https://csrc.nist.gov/glossary/term/digital_signature), [L05](L05-Cryptography) |
| Certificate / CA | A certificate links a public key to a name; a CA signs it. Browsers trust a list of CAs | Website TLS certificates. A company root CA lets them inspect TLS traffic | digital signature, TLS | [NIST](https://csrc.nist.gov/glossary/term/certificate_authority), [L05](L05-Cryptography), [L07](L07-Network-Security) |

## Networks

| Term | Definition | Context / Example | Related concepts | Source |
|---|---|---|---|---|
| OSINT | Gathering information from public sources | whois, crt.sh, social media, the Wayback Machine | OPSEC, reconnaissance | [Wikipedia](https://en.wikipedia.org/wiki/Open-source_intelligence), [L06](L06-OSINT-OPSEC-and-Networks), Lab 6 |
| OPSEC | Protecting your own information from being gathered | Not posting photos of your badge; removing location data from photos | OSINT | [Wikipedia](https://en.wikipedia.org/wiki/Operations_security), [L06](L06-OSINT-OPSEC-and-Networks) |
| NAT | Shares one public IP between many private ones. Not a firewall | A home router. UPnP can open ports through it | firewall, private IP ranges | [Wikipedia](https://en.wikipedia.org/wiki/Network_address_translation), [L07](L07-Network-Security) |
| ARP poisoning | Faking ARP replies so traffic goes through the attacker | Used for MitM on a local network | MitM | [Wikipedia](https://en.wikipedia.org/wiki/ARP_spoofing), [L07](L07-Network-Security) |
| SYN flood | Sending tons of half-finished connections to overload a server | An attack on availability; SYN cookies help | DoS, CIA triad | [Wikipedia](https://en.wikipedia.org/wiki/SYN_flood), [L07](L07-Network-Security) |
| MitM | An attacker secretly sits between two parties and reads or changes traffic | ARP poisoning, fake Wi-Fi. TLS protects the content, not the metadata | ARP poisoning, TLS | [Wikipedia](https://en.wikipedia.org/wiki/Man-in-the-middle_attack), [L07](L07-Network-Security) |

## Web

| Term | Definition | Context / Example | Related concepts | Source |
|---|---|---|---|---|
| XSS | Getting your JavaScript to run in other users' browsers on a site | A comment with a script that steals cookies. Fixes: output encoding, CSP, HttpOnly | CSRF, input validation | [OWASP XSS](https://owasp.org/www-community/attacks/xss/), [L08](L08-Web-Security), Lab 8 |
| SQL injection | User input changes a database query | ' OR '1'='1 in a login form. Fix: parameterized queries | input validation | [OWASP SQLi](https://owasp.org/www-community/attacks/SQL_Injection), [L08](L08-Web-Security), Lab 8 |
| IDOR | Changing an ID in a request to see someone else's data | invoice?id=1001 to 1002. Fix: check ownership on the server | access control | [OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html), [L08](L08-Web-Security) |
| CSRF | A malicious site makes your browser send a request to a site you're logged into | A hidden form that transfers money. Fixes: CSRF tokens, SameSite cookies | XSS, session cookies | [OWASP CSRF](https://owasp.org/www-community/attacks/csrf), [L08](L08-Web-Security) |

## AI

| Term | Definition | Context / Example | Related concepts | Source |
|---|---|---|---|---|
| Prompt injection (direct / indirect) | Text that tricks an AI into following it as instructions. Direct: typed by the attacker. Indirect: hidden in content the AI reads | Hidden text in a document telling an AI agent to leak data | jailbreak, AI agents | [OWASP LLM Top 10](https://genai.owasp.org/llm-top-10/), [L09](L09-AI-Security), [L13](L13-AI-Agents) |
| Jailbreak | Getting an AI to ignore its safety rules | Persona role-play prompts | prompt injection, guardrails | [OWASP LLM01](https://genai.owasp.org/llmrisk/llm01-prompt-injection/), [L09](L09-AI-Security), Lab 9 |

## Binary exploitation

| Term | Definition | Context / Example | Related concepts | Source |
|---|---|---|---|---|
| Buffer overflow | Writing past the end of a buffer and overwriting other memory | Overwriting the return address to control what runs next | ASLR, NX/DEP, stack canary | [Wikipedia](https://en.wikipedia.org/wiki/Buffer_overflow), [L10](L10-Binary-Exploitation) |
| ASLR | Randomizes memory addresses each run so attackers can't guess them | Beaten if the program leaks an address | buffer overflow, NX/DEP | [Wikipedia](https://en.wikipedia.org/wiki/Address_space_layout_randomization), [L10](L10-Binary-Exploitation) |
| NX / DEP | Stops code on the stack or heap from running | Blocks injected shellcode; ROP gets around it | ROP, ASLR | [Wikipedia](https://en.wikipedia.org/wiki/Executable-space_protection), [L10](L10-Binary-Exploitation) |
| ROP | Chaining small pieces of existing code to do what the attacker wants | Used to get around NX, e.g. to call system() | buffer overflow, NX/DEP | [Wikipedia](https://en.wikipedia.org/wiki/Return-oriented_programming), [L10](L10-Binary-Exploitation) |