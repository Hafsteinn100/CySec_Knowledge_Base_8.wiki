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