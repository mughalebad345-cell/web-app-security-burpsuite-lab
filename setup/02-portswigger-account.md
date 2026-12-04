# Setup 2 — PortSwigger Web Security Academy Account

The **Web Security Academy** is PortSwigger's free online training platform. It provides
hundreds of intentionally-vulnerable labs that are **legal to test** — they exist
specifically for learning web security.

## 1. Create a Free Account

- Go to: https://portswigger.net/web-security
- Click **Register** (top right) and sign up with an email (free, no credit card)
- Verify your email

## 2. How the Labs Work

- Each lab is a self-contained, deliberately-vulnerable web application
- You click **"Access the lab"** and it spins up a private instance just for you
- When you successfully complete the objective, the lab banner turns **green** → **"Solved"**
- Your progress is tracked in **My account → Progress**

## 3. Recommended Learning Path

Start with these topic tracks, in order (each has an "Apprentice" level — start there):

1. **SQL Injection** → https://portswigger.net/web-security/sql-injection
2. **Cross-Site Scripting (XSS)** → https://portswigger.net/web-security/cross-site-scripting
3. **Authentication** → https://portswigger.net/web-security/authentication

Each track has:
- A **learning section** that explains the vulnerability
- **Interactive labs** where you practice against a live vulnerable target

## 4. Workflow for This Repository

For each lab you complete:

1. Read the learning material for that topic
2. Solve the lab (PortSwigger gives hints and a solution if you get stuck)
3. Take a **screenshot** of the "Solved" banner and the key request in Burp
4. Fill in a finding using [`../findings/finding-template.md`](../findings/finding-template.md)
5. Save it in the matching `labs/` subfolder

> 💡 **Tip:** PortSwigger lets you filter labs by difficulty (Apprentice → Practitioner → Expert).
> As a beginner, complete all **Apprentice** labs in a topic before moving up.

> 📸 **Screenshot to capture:** Your Web Security Academy "Progress" page showing solved labs.
