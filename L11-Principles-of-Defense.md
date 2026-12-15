# L11 — Principles of Defense

## Basics
- Attacker needs one path · Risk = likelihood × impact · handle it: mitigate, avoid, accept, transfer
- Security that's too hard gets bypassed

## Design principles
Least privilege · fail-safe defaults · economy of mechanism · complete mediation · open design · least common mechanism · psychological acceptability

## Defence in depth
Layers: physical, technical, administrative · controls: preventive, detective, corrective · patching: owner, inventory, exposed first, test

## Frameworks, law, incidents
- ISO 27000, NIST CSF, CIS, OWASP · GDPR, NIS2, CRA, DORA · Iceland articles 228 (access) and 257 (damage)
- Assume breach, keep evidence, ship logs to another host · **RPO** = data we can lose, **RTO** = time we can be down · 3-2-1 backups
- Stay in scope · coordinated disclosure, 90 days · **Zero Trust:** never trust, always verify

## Connections
CIA → [L01](L01-Introduction) · sudo/SUID → [L04](L04-Operating-System-Security) · STRIDE → [L12](L12-Threat-Modelling)

## Question (Further Studies)
**How does BeyondCorp trust a device, and what's its weak point?** Device inventory and certificates plus user identity, checked at an access proxy on every request; the proxy is a single point of failure. See [Further Research](Further-Research).

## Sources
L11 slides, Stephan Schiffel, RU 2026 · [Saltzer & Schroeder](https://www.cs.virginia.edu/~evans/cs551/saltzer/) · [NIST CSF](https://www.nist.gov/cyberframework)