# Finding: SQL Injection — Login Bypass

| Field | Detail |
|-------|--------|
| **Lab** | SQL injection vulnerability allowing login bypass |
| **OWASP Category** | A03:2021 – Injection |
| **Severity** | 🔴 Critical |
| **Status** | ✅ Solved |
| **Date** | 2026-12-04 |

---

## Description

The login form builds its SQL query directly from the username and password fields. By
injecting SQL into the username field, the password check can be commented out entirely,
allowing login as any user without knowing their password.

## Where It Was Found

The login form (`My account` → username field).

## How I Confirmed It

I entered an administrator username followed by a SQL comment sequence in the username
field, and an arbitrary value in the password field. The injected comment caused the
database to ignore the password condition, and I was logged in as the administrator.

**Screenshot:**
- `sql-injection-lab2-login-bypass-solved.png` — logged in as administrator, lab "Solved"

## Impact

Complete authentication bypass. An attacker can log in as any user — including an
administrator — without a valid password, gaining full control of the account. This is a
critical-severity issue.

## Remediation

- Use **parameterized queries** for the authentication query
- Never build SQL by concatenating user input
- Add **multi-factor authentication** as a defense-in-depth layer

## What I Learned

How a SQL comment (`--`) can remove part of a query, and why the login query must never be
built from raw user input.
