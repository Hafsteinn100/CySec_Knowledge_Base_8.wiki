# L12 — Threat Modelling

## Key concepts
- **Asset:** what you protect. **Threat:** what could happen to it. **Adversary:** who would do it. **Control:** what you do about it (prevent / detect / recover).
- Ask of every security habit: what does it protect against, and from whom? What does it not protect against? What does it cost? Who has to do it?
- **STRIDE:** Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege

## Habits and what they really cover
| Habit | Protects against | Does not protect against |
|---|---|---|
| Stop before clicking important links | Pressure based phishing | A convincing, calm message |
| MFA, deny unexpected prompts | Stolen passwords | Someone who already has your password and spams prompts |
| Screen lock | Someone at your desk | A stolen, powered-off disk (needs encryption) |
| App runs as its own user | Damage after a compromise | The bug itself |
| Don't pipe downloads into a shell | Running unseen code | A hijacked package from a registry |
| Secret scanning before commit | Keys leaving your machine | Keys already pushed (still in history) |
| SSH key passphrase | A copied key file | An unlocked agent |

## Connections
- [L11](L11-Principles-of-Defense): controls are layers in defence in depth
- [L14](L14-Phishing): phishing is the most common threat these habits address
