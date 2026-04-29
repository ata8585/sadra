Vercel XHTTP Relay

A lightweight, zero‑buffer XHTTP relay for Vercel Edge Functions
Hide your Xray backend behind Vercel’s global edge network and the *.vercel.app domain.

https://img.shields.io/badge/Telegram-%40avaco__cloud-26A5E4?style=for-the-badge&logo=telegram&logoColor=white

📢 Join our Telegram channel for tutorials, updates, censorship‑bypass methods and new configs:
👉 https://t.me/avaco_cloud

---

📖 Table of Contents

· Who is this for?
· How it works
· Limitations & warnings
· Prerequisites
· Step 1 – Buy a VPS
· Step 2 – Domain & DNS setup
· Step 3 – SSH into your VPS
· Step 4 – Install Xray
· Step 5 – Obtain a TLS certificate
· Step 6 – Configure Xray with XHTTP
· Step 7 – Deploy on Vercel
· Step 8 – Client configuration
· Vercel limits explained
· Troubleshooting
· FAQ

---

Who is this for?

This project is useful only if you already own an Xray server with XHTTP and want to mask its IP address behind Vercel.

❌ Not for you if:

· You only have a pre‑made config (vless/vmess) from a seller.
· Your config uses WebSocket, gRPC, Reality, Trojan, or TCP.
· You want a proxy without your own VPS, using only Vercel.
· You have heavy traffic (4K streaming, large downloads, torrenting, many users) — the Fast Origin Transfer limit on the Hobby plan will be exhausted quickly and your account will be paused.

✅ For you if:

· You have (or are willing to get) a VPS.
· You can set the transport to XHTTP.
· You want to hide your server’s real IP.
· You need light personal use (chat, web browsing, 1080p video, music).
· Or you are ready to buy the Pro plan for heavy usage.

---

How it works


┌──────────┐  TLS, SNI=vercel.com   ┌──────────────┐  HTTP/2   ┌──────────────┐
│  Client   │ ─────────────────────► │ Vercel Edge  │ ────────► │  Xray server │
│ (v2rayN/  │      XHTTP request     │  (relay)     │  forward  │ XHTTP inbound│
│  Hiddify) │                        │              │           │              │
└──────────┘                        └──────────────┘            └──────────────┘

1. The client connects to your Vercel domain with SNI = vercel.com. To a censor it looks like normal Vercel traffic.
2. The Vercel Edge Function forwards the request body without buffering to your Xray server.
3. The response is streamed back the same way.

---

Limitations & warnings

🔴 Important – Fast Origin Transfer:
On the Hobby plan, every byte is counted twice (client↔️Vercel + Vercel↔️origin). When the transfer limit is reached, Vercel pauses your account → no connections for 30 days unless you upgrade to Pro. See Vercel limits explained.

⚠️ XHTTP only: WebSocket, gRPC, TCP, mKCP, QUIC and Reality do not work on Vercel Edge (runtime limits).

⚠️ Vercel ToS: Using a proxy may violate their terms. If traffic is high, your account can be suspended. Keep usage moderate.

⚠️ Educational purpose: This repository is for personal testing and learning. No SLA or support.

💡 Sustainable usage tips

· 📊 Check Dashboard → Usage weekly. Vercel sends emails at 80% and 100%.
· 🔄 Create multiple Hobby projects with different Google accounts and use Load Balance / Failover in your client.
· ⏸️ Route 4K videos and large downloads outside the proxy (direct or via another proxy).
· 💳 For heavy traffic, get Pro ($20/month) and set a spending cap with Spend Management.

---

Prerequisites

Item Description
VPS A Linux server outside Iran with a public IP (Ubuntu 22.04 or 24.04 recommended)
Domain A domain (paid or free, e.g., DuckDNS) with an A record pointing to your VPS IP
Vercel account Free at vercel.com
Node.js + npm Installed locally for Vercel CLI (you can also deploy from the dashboard)
GitHub account Optional, only needed for dashboard deployment

Required tools by OS

🪟 Windows (10/11)

Tool Installation Purpose
PowerShell Pre‑installed Running commands
O

penSSH Client Pre‑installed SSH connections
Git for Windows git-scm.com Git + Git Bash
Node.js LTS nodejs.org Vercel CLI
PuTTY (optional) putty.org GUI SSH client

💡 Recommendation: After installing Git for Windows, use Git Bash – Unix commands (curl, ssh, cat) work naturally.

🍎 Mac / 🐧 Linux

Tool Installation
Terminal Pre‑installed
ssh, curl, dig Pre‑installed
Homebrew (Mac) /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
Node.js brew install node (Mac) or apt install nodejs npm (Linux)
Git brew install git (Mac) or apt install git (Linux)

---

Step 1 – Buy a VPS

Recommended providers

Provider Monthly price Suggested location
Hetzner ~€4.5 Frankfurt / Helsinki
Contabo ~$4.5 EU / US
Vultr $5-6 EU / US
DigitalOcean $6 Multiple

Minimal specs

· RAM: 1 GB
· CPU: 1 vCPU
· Disk: 20 GB SSD
· Bandwidth: at least 1 TB/month
· OS: Ubuntu 22.04 or 24.04

After purchase, note the public IP and SSH password from your dashboard.

---

Step 2 – Domain & DNS setup

If you do not own a domain

· Paid: Namecheap, Porkbun, Cloudflare Registrar
· Free: DuckDNS

Add an A record (example using Cloudflare)

1. Go to dash.cloudflare.com
2. Click your domain → DNS → Records
3. Add record:

Field Value
Type A
Name xray (subdomain of your choice, e.g., xray.yourdomain.com)
IPv4 address Your VPS public IP (e.g., 203.0.113.45)
Proxy status ⚫ DNS only (grey, not orange)
TTL Auto

🔴 Proxy status must be DNS only. If proxied (orange), Cloudflare interferes and it will not work.

Test DNS

🍎 Mac / 🐧 Linux:

dig @8.8.8.8 xray.yourdomain.com +short

🪟 Windows (PowerShell):

Resolve-DnsName xray.yourdomain.com -Server 8.8.8.8 -Type A

or

nslookup xray.yourdomain.com 8.8.8.8

🪟 Windows (Git Bash):

nslookup xray.yourdomain.com 8.8.8.8

It should return your VPS IP. Propagation may take 1–5 minutes.

---

Step 3 – SSH into your VPS

🍎 Mac / 🐧 Linux / 🪟 Windows (PowerShell or Git Bash)

ssh root@YOUR_VPS_IP

Type yes on first connection, then enter your password (it will not be visible – that is normal).

🪟 Windows with PuTTY

1. Open PuTTY
2. Host Name (or IP address): YOUR_VPS_IP
3. Port: 22
4. Connection type: SSH
5. Click Open
6. Accept the key on first connection
7. Login: root + Enter, then enter your password

💡 From now on, every command prefixed with # (or showing root@vps:~#) is meant to be run inside the VPS – regardless of whether you connected from Mac or Windows.

Check OS version

cat /etc/os-release

You should see Ubuntu 22.04 or 24.04.

---

Step 4 – Install Xray

Update system and install packages

apt update && apt upgrade -y
apt install -y curl socat cron ufw

Install Xray using the official script

bash -c "$(curl -L https://github.com/XTLS/Xray-install/raw/main/install-release.sh)" @ install

After a few seconds:


info: Xray vXX.X.X is installed.

Verify version

xray version

⚠️ Version must be at least v1.8.16 (for XHTTP). Newer versions (e.g., 26.x) are recommended.

Generate a UUID

xray uuid

Example output:


xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx

Save this UUID – you will need it in both server and client configs.

Enable the service

systemctl enable xray

Configure firewall

ufw allow 22/tcp      # SSH
ufw allow 80/tcp      # for certificate issuance
ufw allow 443/tcp     # for future use
ufw allow 2096/tcp    # Xray port
ufw --force enable
ufw status

⚠️ Make sure port 22 is allowed before ufw --force enable, otherwise your SSH connection will be lost.

---

Step 5 – Obtain a TLS certificate

We use acme.sh with Let's Encrypt (free, auto‑renewal).

Install acme.sh

curl https://get.acme.sh | sh -s email=your@email.com
source ~/.bashrc

Set default CA

~/.acme.sh/acme.sh --set-default-ca --server letsencrypt

Ensure port 80 is free

ss -tlnp | grep :80

If something is listening (e.g., apache or nginx), stop it:

```bash
systemctl stop apache2 2>/dev/null
sy

stemctl disable apache2 2>/dev/null
systemctl stop nginx 2>/dev/null


Issue the certificate

```bash
~/.acme.sh/acme.sh --issue -d xray.yourdomain.com --standalone -k ec-256

Replace xray.yourdomain.com with your actual domain.

Successful output:


Cert success.
Your cert is in: /root/.acme.sh/xray.yourdomain.com_ecc/...

Install the certificate for Xray

mkdir -p /etc/xray

~/.acme.sh/acme.sh --install-cert -d xray.yourdomain.com --ecc \
  --fullchain-file /etc/xray/cert.pem \
  --key-file /etc/xray/key.pem \
  --reloadcmd "systemctl restart xray"

chown -R nobody:nogroup /etc/xray
chmod 644 /etc/xray/cert.pem
chmod 640 /etc/xray/key.pem
ls -la /etc/xray/

You should see cert.pem and key.pem.

---

Step 6 – Configure Xray with XHTTP

Prepare log directory

mkdir -p /var/log/xray
touch /var/log/xray/access.log /var/log/xray/error.log
chown -R nobody:nogroup /var/log/xray
cp /usr/local/etc/xray/config.json /usr/local/etc/xray/config.json.bak 2>/dev/null || true

Write the configuration

📝 Before pasting, replace these placeholders:

· YOUR-UUID-HERE → the UUID from xray uuid
· xray.yourdomain.com → your real domain
· /yourpath → any path you like (e.g., /myapppath)

cat > /usr/local/etc/xray/config.json << 'EOF'
{
  "log": {
    "loglevel": "warning",
    "access": "/var/log/xray/access.log",
    "error": "/var/log/xray/error.log"
  },
  "inbounds": [
    {
      "tag": "xhttp-in",
      "listen": "0.0.0.0",
      "port": 2096,
      "protocol": "vless",
      "settings": {
        "clients": [
          { "id": "YOUR-UUID-HERE", "flow": "" }
        ],
        "decryption": "none"
      },
      "streamSettings": {
        "network": "xhttp",
        "security": "tls",
        "tlsSettings": {
          "alpn": ["h2", "http/1.1"],
          "certificates": [
            {
              "certificateFile": "/etc/xray/cert.pem",
              "keyFile": "/etc/xray/key.pem"
            }
          ]
        },
        "xhttpSettings": {
          "path": "/yourpath",
          "host": "xray.yourdomain.com",
          "mode": "auto"
        }
      }
    }
  ],
  "outbounds": [
    { "protocol": "freedom", "tag": "direct" },
    { "protocol": "blackhole", "tag": "blocked" }
  ]
}
EOF

⚠️ After pasting, open the file with nano /usr/local/etc/xray/config.json and replace the three placeholders with your real values.

Test the configuration syntax

xray -test -config /usr/local/etc/xray/config.json

Expected output: Configuration OK.

Start Xray

systemctl restart xray
systemctl status xray --no-pager
ss -tlnp | grep 2096

Local test

curl -vk https://xray.yourdomain.com:2096/yourpath

It should show your VPS IP, not your local IP.

---

Step 7 – Deploy on Vercel

Clone the relay code

git clone https://github.com/your-username/vercel-xhttp-relay.git
cd vercel-xhttp-relay

If you don't have the code yet, create an api/index.js file as shown in the original repository.

Install Vercel CLI and login

npm install -g vercel
vercel login

Set the environment variable

vercel env add TARGET_DOMAIN

When prompted, enter:


https://xray.yourdomain.com:2096/yourpath

Deploy

vercel --prod

After deployment, Vercel will give you a URL like:


https://your-project.vercel.app

🔴 Important: In your Vercel dashboard → Project Settings → Deployment Protection, disable authentication (otherwise you will get a 401 login page).

---

Step 8 – Client configuration

Use v2rayN, Hiddify, or Nekobox with the following settings:

· Protocol: VLESS
· Address: your-project.vercel.app (or your custom domain)
· Port: 443
· UUID: the same UUID you used on the server
· Flow: leave empty (or xtls-rprx-vision if supported)
· Encryption: none
· Transport: xhttp
· Path: / (or the path you defined in Vercel – the relay uses the full URL)
· Host: your-project.vercel.app (for SNI)
· Header Type: http
· Security: tls
· ALPN: h2

📌 The TARGET_DOMAIN environment variable contains the complete backend URL including pa

th, so the client can use / as its path.

---

Vercel limits explained

⚠️ These numbers are based on official Vercel documentation at the time of writing. They may change. Check vercel.com/pricing and vercel.com/docs/limits for the latest details.

General limits

Limit Hobby (free) Pro
Fast Data Transfer (client ↔️ Vercel) 100 GB / month 1 TB / month
Fast Origin Transfer (Vercel ↔️ backend) limited (critical for relays!) ~10× Hobby
Edge Requests 1M / month 10M / month
Active CPU Time 4 hours / month 40 hours / month
Initial Response (Edge) 25 seconds 25 seconds
Max streaming duration 300 seconds 300 seconds

🔴 Why Fast Origin Transfer matters for relays

Every byte you send or receive is counted twice:


┌─────────┐   Fast Data    ┌────────┐   Fast Origin   ┌───────────┐
│ Client  │ ─────────────► │ Vercel │ ─────────────► │ Xray server│
│         │   Transfer     │  Edge  │   Transfer      │           │
└─────────┘                └────────┘                 └───────────┘
            (quota 1 — client)         (quota 2 — origin)

· Downloading 1 GB consumes 1 GB of Fast Data and 1 GB of Fast Origin.
· If your Fast Origin quota is exhausted, your Hobby account is paused for 30 days (or until you upgrade).

Estimated Hobby usage (conservative)

Considering both Fast Data and Fast Origin:

Activity Approximate
Chat / Telegram / WhatsApp virtually unlimited
Music streaming (Spotify) virtually unlimited
Normal web browsing virtually unlimited
YouTube 720p ~50 hours / month
YouTube 1080p ~20-30 hours / month
YouTube 4K / large downloads ~7 hours / month

💡 For daily use (chat, browsing, music, 720p video) the Hobby plan is perfectly sufficient. For 4K streaming or heavy downloads, either get the Pro plan or create multiple Hobby projects and load‑balance between them.

---

Troubleshooting

502 Bad Gateway: Tunnel Failed

Vercel cannot reach your backend. Check:

· TARGET_DOMAIN is exactly right (https://...:port/path)
· Xray is running: systemctl status xray
· Firewall port is open: ufw status

500 Misconfigured: TARGET_DOMAIN is not set

Environment variable not set or redeploy needed. Run:

vercel env ls
vercel --prod

401 Unauthorized with an HTML login page

Vercel Authentication is enabled. In your dashboard → Settings → Deployment Protection → set to Disabled.

Client connects but no traffic goes through

· Disable Mux
· Set core to Xray-core
· Enable Routing → Bypass Iran

TLS handshake error in client

· Change SNI from vercel.com to your-project.vercel.app
· Set ALPN to only h2

Client works on Wi-Fi but not on mobile data

Your mobile ISP may be throttling .vercel.app. Add a Custom Domain to Vercel (Settings → Domains) and use that.

Configuration OK but Xray crashes

Check error logs:

tail -50 /var/log/xray/error.log

Usually a permission issue on cert/key files. Fix with:

chown -R nobody:nogroup /etc/xray /var/log/xray

---

FAQ

Can I do this with Cloudflare instead of Vercel?

Yes, but with different code (Cloudflare Workers). For WebSocket, Cloudflare Workers are better. For XHTTP, Vercel is more reliable because of its WebStreams streaming.

What if .vercel.app gets blocked in Iran?

Add a custom domain to Vercel (Settings → Domains → Add). Then use that domain for both host and address in your client.

How many users can connect simultaneously?

There is no hard limit. For multiple users, create separate UUIDs:

"clients": [
  { "id": "uuid-1", "email": "user1@example.com" },
  { "id": "uuid-2", "email": "user2@example.com" }
]

Can I change port 2096?

Yes. Change the port in config.json, allow it in ufw, and set the same port in TARGET_DOMAIN on Vercel.

How do I view Vercel logs?

vercel logs --follow

Or in the dashboard → your project → Logs.

What to do after changing Xray config?

xray -test -config /usr/local/etc/xray/config.json
systemctl restart xray

Will the certificate auto‑renew?

Yes. acme.sh sets up a cron job and renews every 60 days automatically. You can test manually:

```bash
~/.acme.sh/acme.sh --renew -d

xray.yourdomain.com --force --ecc
```

---

License

MIT – same as the original project.

Disclaimer

This project is for educational and personal testing only. Responsibility for use lies with you. Please comply with local laws and Vercel’s ToS.

---

📢 Contact

If this guide helped you, or if you have questions or suggestions, join our Telegram channel:

<div align="center">

https://img.shields.io/badge/Join us-Avaco Cloud-26A5E4?style=for-the-badge&logo=telegram&logoColor=white

https://t.me/avaco_cloud

More tutorials • Updated configs • Bypass methods • Support

</div>

---

⭐ If this project is useful to you, please Star it on GitHub to help others discover it.
