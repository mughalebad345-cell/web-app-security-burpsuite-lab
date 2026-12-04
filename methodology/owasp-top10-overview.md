# OWASP Top 10 (2021) — Reference

The OWASP Top 10 is the industry-standard list of the most critical web application
security risks. Understanding it is essential for any SOC analyst or security
professional. This is a quick reference; the labs in this repo focus on A03 and A07.

| # | Category | What it means |
|---|----------|---------------|
| **A01** | Broken Access Control | Users can act outside their intended permissions |
| **A02** | Cryptographic Failures | Sensitive data exposed due to weak/missing encryption |
| **A03** | **Injection** | Untrusted input is interpreted as a command (SQLi, XSS) |
| **A04** | Insecure Design | Security flaws baked into the design, not just the code |
| **A05** | Security Misconfiguration | Default configs, open ports, verbose errors |
| **A06** | Vulnerable & Outdated Components | Using libraries/software with known CVEs |
| **A07** | **Identification & Authentication Failures** | Weak login, session, or credential handling |
| **A08** | Software & Data Integrity Failures | Trusting unverified updates or data |
| **A09** | Security Logging & Monitoring Failures | Attacks go undetected due to poor logging |
| **A10** | Server-Side Request Forgery (SSRF) | Server tricked into making requests to internal systems |

---

## Why This Matters for a SOC Analyst

A SOC analyst sits on the **defensive** side. Knowing how these attacks work means you can:

- **Recognize** them in logs, WAF alerts, and SIEM detections
- **Triage** which alerts are real threats vs noise
- **Advise** developers on remediation
- **Map** incidents to a known framework when writing reports

> This connects directly to the detection work in my **Splunk SOC Lab** — where the goal
> is to *detect* these same attack patterns once they hit a real environment.

## References

- OWASP Top 10: https://owasp.org/www-project-top-ten/
- OWASP Web Security Testing Guide: https://owasp.org/www-project-web-security-testing-guide/
