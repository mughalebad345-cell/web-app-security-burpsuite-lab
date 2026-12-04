# Finding: SQL Injection — Retrieval of Hidden Data

| Field | Detail |
|-------|--------|
| **Lab** | SQL injection vulnerability in WHERE clause allowing retrieval of hidden data |
| **OWASP Category** | A03:2021 – Injection |
| **Severity** | 🟠 High |
| **Status** | ✅ Solved |
| **Date** | 2026-12-04 |

---

## Description

The shop's product category filter builds a SQL query directly from user input without
sanitization. By injecting SQL into the `category` parameter, the application can be
forced to return products it would normally hide (unreleased products).

## Where It Was Found

The product category filter — the `category` parameter in the URL
(`/filter?category=...`).

## How I Confirmed It

I selected a product category, then modified the `category` parameter in the URL to break
out of the intended query and bypass the `released = 1` condition. The page then returned
unreleased products that are normally hidden, confirming the injection worked.

**Screenshot:**
- `sql-injection-lab1-solved.png` — lab marked "Solved" with hidden products displayed

## Impact

An attacker can read data the application intends to keep hidden. The same weakness can be
extended to extract data from other database tables — including usernames and password
hashes — making this a serious, high-impact vulnerability.

## Remediation

- Use **parameterized queries (prepared statements)** so user input is never treated as
  part of the SQL command
- Apply **input validation** on the category value
- Run the database with a **least-privilege** account

## What I Learned

How unvalidated input flows straight into a database query, and why parameterized queries
are the primary defense against injection.
