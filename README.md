# Web Application Security — Burp Suite Lab

A hands-on web application security testing lab built using **Burp Suite** and the
**PortSwigger Web Security Academy**. This repository documents my methodology and
findings while learning to identify, exploit (in a legal lab environment), and
remediate common web application vulnerabilities from the **OWASP Top 10**.

> ⚠️ **Legal & ethical note:** All testing in this repository is performed exclusively
> against **PortSwigger's Web Security Academy** — intentionally vulnerable labs that
> are free, legal, and designed for security training. No testing is ever performed
> against systems I do not own or have explicit written permission to test.

---

## 🎯 Objectives

- Learn to use **Burp Suite** as an intercepting proxy for web traffic analysis
- Understand and identify the most common web application vulnerabilities
- Map each finding to the **OWASP Top 10** and understand real-world impact
- Document findings in a professional, report-ready format
- Learn the **remediation** for each vulnerability class (the defender's perspective)

---

## 🧰 Tools & Environment

| Tool | Purpose |
|------|---------|
| **Burp Suite Community** | Intercepting proxy, repeater, decoder |
| **PortSwigger Web Security Academy** | Free, legal, intentionally-vulnerable target labs |
| **Firefox / Chrome** | Browser configured to route traffic through Burp |
| **FoxyProxy** (optional) | Quick proxy switching in the browser |

---

## 📂 Repository Structure

```
web-app-security-burpsuite-lab/
├── setup/
│   ├── 01-burp-suite-setup.md      # Installing & configuring Burp Suite
│   └── 02-portswigger-account.md   # Setting up the Web Security Academy
├── methodology/
│   ├── 00-testing-methodology.md   # My overall testing approach
│   └── owasp-top10-overview.md     # OWASP Top 10 reference
├── labs/
│   ├── sql-injection/              # SQL Injection labs & findings
│   ├── xss/                        # Cross-Site Scripting labs & findings
│   └── authentication/             # Authentication vulnerability labs
├── findings/
│   ├── README.md                   # How findings are documented
│   └── finding-template.md         # Reusable finding report template
└── .gitignore
```

---

## 🔍 Vulnerability Classes Covered

| Class | OWASP Category | Lab Folder |
|-------|----------------|------------|
| SQL Injection | A03:2021 – Injection | [`labs/sql-injection/`](labs/sql-injection/) |
| Cross-Site Scripting (XSS) | A03:2021 – Injection | [`labs/xss/`](labs/xss/) |
| Authentication Flaws | A07:2021 – Identification & Authentication Failures | [`labs/authentication/`](labs/authentication/) |

---

## 📸 Findings

Each completed lab is documented in its folder with:
- A short description of the vulnerability
- The OWASP category and severity
- Screenshots of the finding (request/response in Burp)
- The remediation / fix

See [`findings/`](findings/) for the documentation format.

---

## 📚 What I Learned

- How HTTP requests and responses actually look "on the wire"
- How user input reaches a database or page, and why unvalidated input is dangerous
- How to use Burp Repeater to test and refine a request
- The defender's view: input validation, parameterized queries, output encoding, MFA

---

## 🔗 References

- [PortSwigger Web Security Academy](https://portswigger.net/web-security) (free)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [Burp Suite Documentation](https://portswigger.net/burp/documentation)
