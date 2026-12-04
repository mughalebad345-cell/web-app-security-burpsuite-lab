# Setup 1 — Installing & Configuring Burp Suite

This guide covers installing Burp Suite Community Edition and configuring the browser
to route traffic through it, so HTTP requests can be intercepted and analyzed.

## 1. Download Burp Suite Community

- Go to: https://portswigger.net/burp/communitydownload
- Download the **Community Edition** (free)
- Install it (Windows / Linux / Mac)

## 2. Start Burp Suite

- Launch Burp Suite
- Choose **Temporary project** → **Use Burp defaults** → **Start Burp**

## 3. Use Burp's Built-in Browser (easiest)

Burp Suite ships with a pre-configured Chromium browser that already routes traffic
through the proxy — no manual setup needed.

- Go to the **Proxy** tab → **Intercept** → click **Open Browser**
- Browse normally; all traffic flows through Burp automatically

## 4. (Alternative) Configure Your Own Browser

If you prefer Firefox/Chrome:

1. In Burp: **Proxy → Proxy settings** — confirm the listener is on `127.0.0.1:8080`
2. In the browser, set the HTTP proxy to `127.0.0.1` port `8080`
   (FoxyProxy extension makes this easy to toggle)
3. Install Burp's CA certificate:
   - With the proxy on, browse to `http://burp`
   - Download the **CA Certificate**
   - Import it into the browser's trusted certificates (so HTTPS pages don't error)

## 5. Verify It Works

- With intercept ON, browse to any site
- You should see the request paused in Burp's **Intercept** tab
- Click **Forward** to let it through, or **Drop** to block it

## Key Burp Tabs You'll Use

| Tab | What it does |
|-----|--------------|
| **Proxy → Intercept** | Pause and inspect live requests |
| **Proxy → HTTP history** | See every request that passed through |
| **Repeater** | Resend and modify a single request repeatedly |
| **Decoder** | Encode/decode data (URL, Base64, etc.) |

> 📸 **Screenshot to capture:** Burp Suite open with the Proxy tab showing a captured request.
