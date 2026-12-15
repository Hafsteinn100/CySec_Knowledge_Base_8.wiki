# L09 — AI Security

## Basics
- Normal software is deterministic, AI is probabilistic
- Instructions and data share one context window (in-band) → prompt injection = "SQL injection without the fix"
- Agent = model in a loop with tools, run by a harness

## Attacks
- Prompt injection · jailbreaking (roleplay, encoding, translating, splitting) · indirect injection (hidden text → confused deputy) · model inversion · data poisoning
- Using AI: polymorphic malware, phishing, deepfakes, finding zero-days
- Development: `eval()` on LLM output · hallucination squatting (fake package names)

## Defence
Treat output as untrusted · guardrails and sandwich defence (not a fix) · human approves irreversible actions · least privilege, sandbox, logging · no secrets in the system prompt. **Real controls belong in the harness.**

## Connections
SQL injection → [L08](L08-Web-Security) · agents → [L13](L13-AI-Agents) · phishing → [L14](L14-Phishing)

## Question
**Why can't a system prompt be a security boundary?** It's in the same channel as the attacker's text, not an access control enforced outside the model.

## Sources
L09 slides, Stephan Schiffel, RU 2026 · [OWASP Top 10 for LLMs](https://genai.owasp.org/llm-top-10/)/)