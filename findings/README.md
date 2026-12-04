# Findings

This folder explains how findings are documented in this lab. Each vulnerability I
confirm in a PortSwigger lab is written up like a mini security report — the same way a
professional would document a finding in a real assessment.

## How to Document a Finding

1. Complete the lab on PortSwigger (banner turns green = "Solved")
2. Take screenshots:
   - The **"Solved"** banner
   - The key **request/response in Burp** that proves the vulnerability
3. Copy [`finding-template.md`](finding-template.md) and fill it in
4. Save it in the matching `labs/` subfolder, with screenshots alongside

## Severity Guide

| Severity | Meaning |
|----------|---------|
| 🔴 **Critical** | Full system/data compromise (e.g. auth bypass, data dump) |
| 🟠 **High** | Significant impact (e.g. stored XSS, SQLi reading other users' data) |
| 🟡 **Medium** | Limited impact (e.g. reflected XSS requiring user interaction) |
| 🟢 **Low** | Minor info disclosure |

## Why This Format Matters

In interviews and on the job, you'll be asked: *"Walk me through a vulnerability you
found and how you'd fix it."* This format trains you to answer that clearly — the
vulnerability, the proof, the impact, and the remediation.
