# SQL Injection Labs

**OWASP Category:** A03:2021 – Injection
**Target:** PortSwigger Web Security Academy — [SQL Injection labs](https://portswigger.net/web-security/sql-injection)

---

## What is SQL Injection?

SQL Injection (SQLi) occurs when user-supplied input is inserted into a database query
without proper sanitization. An attacker can manipulate the query to read, modify, or
delete data they should not have access to — or bypass authentication entirely.

**Simple analogy:** the application expects a *name* but the attacker sends a *command*,
and the database runs the command because the input was never separated from the query.

---

## Labs to Complete (Apprentice level first)

Work through these on PortSwigger, then document each one below:

- [ ] SQL injection vulnerability in WHERE clause allowing retrieval of hidden data
- [ ] SQL injection vulnerability allowing login bypass
- [ ] (Practitioner) UNION-based attacks to retrieve data from other tables

---

## My Findings

> Fill this in as you complete each lab. Use the template in
> [`../../findings/finding-template.md`](../../findings/finding-template.md).
> Add your Burp screenshots to this folder and reference them here.

### Lab 1: _[lab name]_
- **Status:** ⬜ Not started / 🟡 In progress / ✅ Solved
- **Screenshot:** `screenshot-lab1.png`
- **Summary:** _What the vulnerability was and how you confirmed it_

---

## Remediation (The Fix)

| Defense | How it stops SQLi |
|---------|-------------------|
| **Parameterized queries / prepared statements** | Input is sent separately from the query, so it's never executed as code |
| **Input validation** | Reject unexpected characters/formats before processing |
| **Least privilege DB accounts** | Limit what the app's DB user can do if compromised |
| **WAF** | Block known injection patterns at the perimeter |

**Detection (SOC view):** SQLi attempts often show up as unusual characters (`'`, `--`,
`UNION`, `OR 1=1`) in web server logs and WAF alerts — the kind of pattern a SIEM rule
can flag.
