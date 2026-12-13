# L01 — Introduction

## What is cyber security?
Protecting the **confidentiality, integrity and availability** of information and systems against threats, using technical, human and organisational measures.

## The CIA triad
| Principle | Meaning | Protected by | Example attack |
|---|---|---|---|
| **Confidentiality** | Only authorized people can see data | Encryption, access control (Zero trust) | Data breach |
| **Integrity** | Data won´t be altered without authorization | Hashes, signatures | Stuxnet faking sensor readings |
| **Availability** | For example, a company website remains available to customers through high traffic (systems work when needed | Backups, redundancy, DDoS protection | WannaCry, Ukraine grid |

## Key concepts
- **Attack surface** — the sum of all points where an attacker could try to subvert a system (services, open ports, accounts, plugins). Fewer entry points = smaller surface.
- **Risk ≈ threat × vulnerability × impact.** Security is managing risk, not eliminating it.
- **CVE** — a unique public ID for a known vulnerability (e.g. CVE-2017-0144).
- **CVSS** — a 0–10 severity score. It rates the flaw *in general*, not the risk to *your* machine. A 9.8 in a service you don't run is low risk for you.

## Threat categories
- **Unauthorised access** — getting in without permission
- **Denial of authorised access** — blocking legitimate users (e.g. DDoS, ransomware)
- **Spoofing** — pretending to be someone or something trusted
- *(Not a threat: "corporate stewardship")*

## Cyber defence
Both **Proactive** and **Reactive**, also **Technical** and **Human**:
- Anticipates threats: Vulnerability discovery, intelligence, disruption
- Secures infrastructure — threat-hunting, deception
- Protects human decision-making — against manipulation and disinformation
- It is **not** just post-breach incident response, and **not** limited to technical assets.

## Computer security evolution
| Incident | Attack vector | Impact | Vulnerabilities |
|---|---|---|---|
| **Morris Worm (1988)** | Self-spreading worm | ~6,000 machines (~10% of the internet); reinfection caused DoS; led to CERT | fingerd buffer overflow, sendmail debug, rsh trust, weak passwords |
| **Citibank Heist (1994)** | Stolen credentials over dial-up | ~$10M transferred, most recovered | Weak authentication (static passwords) |
| **Melissa (1999)** | Word macro emailed to 50 Outlook contacts | Mail servers overloaded, ~$80M | Auto-running macros, Outlook scripting, trust in known senders |
| **Olympic Games / Stuxnet (2009)** | USB into air-gapped network → Siemens PLCs | ~1,000 centrifuges destroyed; first cyberweapon with physical damage | 4 Windows zero-days, stolen certificates, hardcoded password |
| **Ukraine Power Grid (2015)** | Spear-phishing (BlackEnergy) → VPN → remote control of breakers | ~225,000 people without power | Macros, no MFA on VPN, poor IT/OT separation |
| **WannaCry (2017)** | Ransomware worm via SMB (EternalBlue) | 200,000+ machines, 150 countries, NHS disrupted | Unpatched SMBv1 (MS17-010), Windows XP |



## Attack surface: three kinds
- **Digital:** public websites, APIs, open ports, unpatched OS, third-party supply chain
- **Physical:** laptops, USB drives, IoT, open doors
- **Human:** phishing links, social manipulation, weak passwords, insiders
- **Reduce it:** remove unused services, segment (VLANs, firewalls, Zero Trust), least privilege, patching, training

## More history
Creeper 1971 (first worm, printed a message) · North Korea trains cyber warriors 1986 (Mirim College) · Aurora 2007 (30 lines of code destroy a generator) · Mirai 2016 (IoT default passwords → record DDoS: Netflix, Twitter, GitHub down)

## Malware
Worm (spreads itself) · trojan (hides in legit software) · ransomware · persistence (survives reboot) · command and control

## More on threats and defence
- Also: unauthorised modification, unauthorised disclosure, forgery, repudiation, information warfare (targets people, not machines)
- Security = prevent what you can, detect what you can't, respond and recover
- **Privacy** = who has the right to the data; **security** = how access is enforced

## Connections
Design principles → [L11](L11-Principles-of-Defense) · WannaCry/SMB → [L07](L07-Network-Security) · phishing → [L14](L14-Phishing)

## Question
**Why isn't a CVSS 9.8 automatically urgent for you?** It rates the flaw in general; if you don't run or expose the service, your risk is low.

## Sources
L01 slides, Stephan Schiffel, RU 2026 · [CCDCOE: Ukraine 2015](https://cyberlaw.ccdcoe.org/wiki/Power_grid_cyberattack_in_Ukraine_(2015)) · [Cloudflare: Mirai](https://blog.cloudflare.com/inside-mirai-the-infamous-iot-botnet-a-retrospective-analysis/) · [cve.org](https://www.cve.org/)