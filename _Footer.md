# L14 — AI and Phishing Websites (guest: Giovanni Apruzzese)

- Phishing keeps growing; blocklists are the main defence
- ML detectors use URL, HTML, reputation and looks; logo detectors only know listed brands
- Evasion: change URL/HTML · adversarial logos · **LogoMorph** (diffusion model makes new logos) · delayed rendering (pixelation, curtain)
- Attacker must fool the detector **and** the person. User study (N=150): only 23% who spotted phishing mentioned the logo; ~70% of delayed-rendering pages were trusted

## Defence in depth
When the detector says "unknown" (treated as benign), the human layer must catch it, then MFA or passkeys.

## Connections
OSINT → [L06](L06-OSINT-OPSEC-and-Networks) · passkeys → [L08](L08-Web-Security) · defence in depth → [L11](L11-Principles-of-Defense)

## Question
**A LogoMorph page gets past the detector. What stops it?** The user, and if they're fooled, MFA or passkeys.

## Sources
L14 slides, Giovanni Apruzzese, RU 2026 · [APWG Phishing Trends](https://apwg.org/trendsreports/)
Reflection (everyone · replace the empty sections)
## Group members
| Full name | Student ID | GitHub |
|---|---|---|
| Christian Sverrir Lechler | (fill in) | chrissverrir |
| Hafsteinn Hugi Hilmarsson | (fill in) | Hafsteinn100 |
| (fill in) | (fill in) | ElvarEldjarn |
| (fill in) | (fill in) | oppenheimerMX |
| Atli (fill in surname) | (fill in) | (fill in) |
| Ívar (fill in surname) | (fill in) | (fill in) |

## How each member contributed
- **chrissverrir:** (e.g. set up the wiki skeleton, glossary, tools page, L01, L02)
- **Hafsteinn100:** (e.g. L03, L07, L08)
- **ElvarEldjarn:** (e.g. L04, L10)
- **oppenheimerMX:** (e.g. L05, L12)
- **Atli:** (e.g. L06, L09, L13)
- **Ívar:** (e.g. L11, L14)

The group had 10 members; 6 contributed. We tried to contact the others on (date / channel) without a reply, and informed the teacher on (date). The Git history shows each contribution.