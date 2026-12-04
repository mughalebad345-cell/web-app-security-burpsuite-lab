# Web Application Testing Methodology

My overall approach to testing a web application for security issues. This mirrors the
phases used in professional web application security assessments (aligned with the
**OWASP Web Security Testing Guide**).

---

## Phase 1 — Reconnaissance & Mapping

Understand the application before testing it.

- Browse every page and feature while Burp records traffic (**Proxy → HTTP history**)
- Identify all **input points**: login forms, search boxes, URL parameters, headers, cookies
- Note the technologies in use (server headers, frameworks, error messages)
- Build a mental map: *what data goes in, where does it go, what comes back*

## Phase 2 — Identify Input Points

Every place the user can send data is a potential attack surface:

- URL query parameters (`?id=1`)
- Form fields (login, search, comments)
- HTTP headers (User-Agent, Referer, Cookie)
- JSON / API request bodies

## Phase 3 — Test for Vulnerability Classes

For each input point, test the main OWASP categories:

| Test | Question I'm asking |
|------|---------------------|
| **Injection (SQLi)** | Does my input reach a database query unescaped? |
| **XSS** | Does my input get reflected into the page as executable script? |
| **Authentication** | Can I bypass login, brute-force, or reuse weak sessions? |
| **Access Control** | Can I access data or actions I shouldn't be allowed to? |

Use **Burp Repeater** to send a request, change one thing, and observe how the
response changes. This is the core loop of manual testing.

## Phase 4 — Confirm & Document

- Confirm the vulnerability is real (not a false positive)
- Capture the request/response that proves it (screenshot in Burp)
- Record the **severity** and **impact**

## Phase 5 — Remediation (the Defender's View)

For every vulnerability, I document the fix. A SOC analyst / security professional must
understand not just *how* an attack works, but *how to stop it*:

| Vulnerability | Primary Fix |
|---------------|-------------|
| SQL Injection | Parameterized queries / prepared statements |
| XSS | Output encoding + Content Security Policy |
| Weak Authentication | MFA, account lockout, strong session management |

---

## The Golden Rule

> I only ever test systems I own or have **explicit written permission** to test.
> In this repository, that means **PortSwigger's Web Security Academy labs** — and
> nothing else. Unauthorized testing of real systems is **illegal**.
