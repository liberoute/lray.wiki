# lray Wiki

Welcome to the lray wiki — a censorship bypass tool using domain fronting through Google infrastructure.

## Pages

- [Getting Started](Getting-Started)
- [Configuration](Configuration)
- [Exit Modes](Exit-Modes)
- [Browser Setup](Browser-Setup)
- [SSH Tunnel](SSH-Tunnel)
- [Server Deployment](Server-Deployment)
- [Dashboard](Dashboard)
- [Architecture](Architecture)
- [Building from Source](Building-from-Source)
- [Troubleshooting](Troubleshooting)

## Quick Start

```bash
git clone https://github.com/liberoute/lray.git
cd lray
pip install -r requirements.txt
lray setup
lray start
```

Set browser proxy to `127.0.0.1:2801` or use PAC: `http://127.0.0.1:8086/proxy.pac`

## How It Works

```
Browser → lray (local proxy) → [SNI: www.google.com] → Google Apps Script → Exit → Internet
```

DPI only sees traffic to `www.google.com`. The actual payload goes through Google Apps Script to reach blocked websites.
