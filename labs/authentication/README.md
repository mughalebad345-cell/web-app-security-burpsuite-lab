# Authentication Vulnerability Labs

**OWASP Category:** A07:2021 – Identification & Authentication Failures
**Target:** PortSwigger Web Security Academy — [Authentication labs](https://portswigger.net/web-security/authentication)

---

## What are Authentication Failures?

These vulnerabilities let an attacker bypass or break the login process — through weak
passwords, flawed logic, brute-forceable logins, or poor session handling. If an
attacker can log in as someone else, every other control fails.

**Common issues:**
- No protection against **brute-force** (unlimited login attempts)
- **Username enumeration** (the app reveals which usernames exist)
- Weak or predictable **session tokens**
- Flawed **password reset** or **multi-factor** logic

---

## Labs to Complete (Apprentice level first)

- [ ] Username enumeration via different responses
- [ ] Password brute-force via password change / login
- [ ] (Practitioner) Broken brute-force protection (bypassing lockout)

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

| Defense | How it helps |
|---------|--------------|
| **Account lockout / rate limiting** | Stops brute-force after N failed attempts |
| **Multi-Factor Authentication (MFA)** | A stolen password alone isn't enough |
| **Generic error messages** | "Invalid credentials" — don't reveal if username exists |
| **Strong session management** | Random, long, expiring session tokens |

**Detection (SOC view):** Repeated failed logins = classic brute-force signature
(**MITRE ATT&CK T1110**) — exactly the kind of event detected in my Splunk SOC Lab.
