# Finding: Reflected Cross-Site Scripting (XSS)

| Field | Detail |
|-------|--------|
| **Lab** | Reflected XSS into HTML context with nothing encoded |
| **OWASP Category** | A03:2021 – Injection |
| **Severity** | 🟡 Medium |
| **Status** | ✅ Solved |
| **Date** | 2026-12-04 |

---

## Description

The search feature reflects the user's search term back into the page without encoding it.
Because the input is placed directly into the HTML, a `<script>` payload is executed by the
browser instead of being displayed as text.

## Where It Was Found

The product search box (the search query is reflected into the results page).

## How I Confirmed It

I submitted a script payload in the search box. Instead of showing the text, the browser
executed it and displayed a JavaScript alert popup — confirming that attacker-controlled
script runs in the page.

**Screenshot:**
- `xss-lab1-reflected-solved.png` — alert popup fired, lab "Solved"

## Impact

An attacker can craft a malicious link that, when opened by a victim, runs JavaScript in
the victim's browser. This can steal session cookies, perform actions as the victim, or
redirect them to a malicious site.

## Remediation

- Apply **output encoding** so user input is rendered as text, not HTML/JavaScript
- Add a **Content Security Policy (CSP)** to restrict script execution
- Mark session cookies **HttpOnly** so scripts cannot read them

## What I Learned

The difference between data being *displayed* and data being *executed*, and why output
encoding is the core defense against XSS.
