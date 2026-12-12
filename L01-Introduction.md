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