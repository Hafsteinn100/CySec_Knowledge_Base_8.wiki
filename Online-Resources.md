# Online Resources

| Name | URL | Description | Relevance to the course | Tags |
|---|---|---|---|---|
| NVD (National Vulnerability Database) | https://nvd.nist.gov/ | US government database of CVEs with severity scores and affected versions | Look up a CVE number to see how serious it is and whether a fix exists | vulnerabilities, CVSS |
| CVE Program | https://www.cve.org/ | The official list of CVE IDs, one per publicly known vulnerability | Check what a CVE ID refers to | vulnerabilities |
| FIRST CVSS calculator | https://www.first.org/cvss/calculator/3.1 | Work out a CVSS score from its metrics | Score a vulnerability yourself and see what drives the number | vulnerabilities, CVSS |
| CISA Known Exploited Vulnerabilities | https://www.cisa.gov/known-exploited-vulnerabilities-catalog | CVEs confirmed to be exploited in the wild | Decide what to patch first (Lab 1) | vulnerabilities, patching |
| Exploit-DB | https://www.exploit-db.com/ | Archive of public exploits, searchable by CVE or software | Check whether an outdated service has a public exploit | exploits |
| GTFOBins | https://gtfobins.github.io/ | How normal Unix programs can be abused for a shell or file access | Check sudo rights and SUID programs for a way to root (Lab 5) | linux, privesc |
| explainshell | https://explainshell.com/ | Explains each part of a shell command | Understand an unfamiliar command before running it (Lab 3) | linux, shell |
| OWASP Top 10 | https://owasp.org/Top10/ | The ten most critical web application security risks | Name the category of each web vulnerability you exploit (Lab 8) | web |
| OWASP Cheat Sheet Series | https://cheatsheetseries.owasp.org/ | Short guides on how to prevent specific attacks | Find the proper fix for the XSS and SQL injection you exploited (Lab 8) | web, defense |
| OWASP Top 10 for LLM Applications | https://genai.owasp.org/llm-top-10/ | Top risks for LLM apps, such as prompt injection | Classify the jailbreaks you tried and what would stop them (Lab 9) | AI, LLM |
| MITRE ATT&CK | https://attack.mitre.org/ | Knowledge base of real attacker tactics and techniques | Identify what the raiders are doing and pick a defense for it (Lab 11) | threat intel, defense |
| Wayback Machine | https://web.archive.org/ | Archived snapshots of websites | Find old or deleted versions of a page (Lab 6) | OSINT |
| Meltdown & Spectre | https://meltdownattack.com/ | Explanations of CPU attacks that leak memory between programs | Understand why virtual machines and containers can still leak through the CPU | hardware, side channels |
| BeyondCorp paper (Google) | https://research.google/pubs/pub43231/ | Google's zero-trust model | Why being inside the network shouldn't mean being trusted | zero trust, defense |
| Saltzer & Schroeder, "The Protection of Information in Computer Systems" | https://www.cs.virginia.edu/~evans/cs551/saltzer/ | The classic paper on security design principles, such as least privilege | Name the principle a defense follows or breaks (Lab 11) | principles, defense |