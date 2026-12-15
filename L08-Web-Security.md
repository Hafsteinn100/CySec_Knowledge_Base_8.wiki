# L08 — Web Security
**Never trust the client.** Validate on the server.

## Vulnerabilities
| Vulnerability | Fix |
|---|---|
| SQL injection `' OR '1'='1`, `UNION SELECT` | Parameterised queries |
| IDOR: change the id, see others' data | Check ownership on the server |
| Path traversal / LFI `../../etc/passwd` | Check the resolved path stays in the folder |
| XSS: script runs in another user's browser | Output encoding, HttpOnly, CSP |
| CSRF: another site sends a request with your cookies | CSRF token, SameSite |
| SSRF: server fetches an attacker's URL | Allow-list destinations |
| Broken authentication | MFA, standard libraries |

JWTs are base64, not encrypted.

## Login
OAuth 2.0 (token, app never sees the password), OIDC (adds who you are), SSO, passkeys (nothing to phish)
OAuth bug: unchecked `redirect_uri`: fix: exact match + `state` + PKCE

## Defence and tools
Defence in depth, least privilege, no security by obscurity, logging, F12, curl, Burp Suite, ZAP, Gobuster, Nikto, SQLMap

## Connections
Passwords: [L05](L05-Cryptography), prompt injection = injection without a fix: [L09](L09-AI-Security), open design: [L11](L11-Principles-of-Defense)

## Question (Further Studies)
**CSRF vs XSS?** XSS runs the attacker's script inside the site; CSRF makes your browser send a request to the site from elsewhere. See [Further Research](Further-Research).

## Sources
L08 slides, Stephan Schiffel, RU 2026, [OWASP Top 10](https://owasp.org/Top10/), [OWASP Cheat Sheets](https://cheatsheetseries.owasp.org/)