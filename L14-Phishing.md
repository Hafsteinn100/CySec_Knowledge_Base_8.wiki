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