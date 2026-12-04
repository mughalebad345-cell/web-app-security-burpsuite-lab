# Cross-Site Scripting (XSS) Labs

**OWASP Category:** A03:2021 – Injection
**Target:** PortSwigger Web Security Academy — [XSS labs](https://portswigger.net/web-security/cross-site-scripting)

---

## What is XSS?

Cross-Site Scripting happens when an application includes untrusted user input in a web
page without proper encoding, allowing an attacker's script to run in another user's
browser. This can steal session cookies, perform actions as the victim, or deface pages.

**Three main types:**
- **Reflected XSS** — the malicious input is reflected back in the immediate response
- **Stored XSS** — the input is saved and served to other users later (more dangerous)
- **DOM-based XSS** — the vulnerability is in client-side JavaScript

---

## Labs to Complete (Apprentice level first)

- [ ] Reflected XSS into HTML context with nothing encoded
- [ ] Stored XSS into HTML context with nothing encoded
- [ ] (Practitioner) DOM XSS in document.write / innerHTML sinks

---

## My Findings

> Fill this in as you complete each lab. Use the template in
> [`../../findings/finding-template.md`](../../findings/finding-template.md).

### Lab 1: _[lab name]_
- **Status:** ⬜ Not started / 🟡 In progress / ✅ Solved
- **Screenshot:** `screenshot-lab1.png`
- **Summary:** _What the vulnerability was and how you confirmed it_

---

## Remediation (The Fix)

| Defense | How it stops XSS |
|---------|------------------|
| **Output encoding** | Encode user input so the browser treats it as text, not code |
| **Content Security Policy (CSP)** | Restrict what scripts the browser is allowed to run |
| **Input validation** | Reject or sanitize dangerous input on the way in |
| **HttpOnly cookies** | Stop JavaScript from reading session cookies |

**Detection (SOC view):** XSS payloads (`<script>`, `onerror=`, `javascript:`) in request
parameters or stored content are detectable patterns for a WAF and SIEM.
