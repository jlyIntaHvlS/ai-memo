---
name: public-https-tunnel
description: "Use when a local service needs public HTTPS with no domain."
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos]
metadata:
  hermes:
    tags: [tunnel, https, qr, exposure, cloudflared, localhost.run]
    category: software-development
---

# Public HTTPS for a local HTTP service without a domain

## When to Use

A phone's built-in camera / a remote webhook / an OAuth callback must open a
local HTTP service, and the host only has an IP: no domain to buy, no ICP
filing, no certificate, no 443 listener. The player in the link is usually a
QR code (e.g. a one-time confirm page generated at checkout).

**If the host has a public IP and port 80 is reachable, skip the tunnels: Let's Encrypt issues certificates for a bare IP (short-lived profile), giving a stable `https://<ip>:<port>` URL — see 首选 below.**

## Option table

| Option | Needs | URL shape | Reality check |
|---|---|---|---|
| **Let's Encrypt IP 证书** (certbot against the bare IP, short-lived profile) | public IP + port 80 reachable for webroot + certbot | `https://<ip>:<port>` | **Prefer this**: stable URL, no tunnel process, no renewal-aware link rotation; the cert lasts ~6 days so auto-renew must work |
| `localhost.run` ssh reverse tunnel | `ssh` only, no account | `https://<rand>.app.lhr.life` | Fastest path; free tier adds latency (measured 3–6 s per page) |
| `cloudflared tunnel --url` (quick tunnel) | the binary, no account | `https://<rand>.trycloudflare.com` | Provisioning often answers **HTTP 429** from a shared IP — it gives up immediately, so retry in a loop |
| Free subdomain (DuckDNS etc.) + Let's Encrypt DNS-01 + non-443 port (8443) | DNS-provider account + certbot | `https://<sub>.<host>:8443` | On mainland-China clouds, 80/443 for an ICP-unregistered domain is blocked; a non-443 port dodges it |
| IP + self-signed cert | nothing | `https://<ip>` | Not an option: phone camera/browser rejects the cert |

## 首选：给公网 IP 签 Let's Encrypt 证书（不需要域名，也不需要隧道）

条件：主机有公网 IP、外网能访问 80（ACME webroot 校验）、想要固定 URL。证书主体即 IP 字面量（`openssl x509 -ext subjectAltName` 显示 `IP Address:<ip>`），Let's Encrypt short-lived profile 实测有效期 6 天。

1. 在 80 的 nginx server 加 webroot 通道：`location /.well-known/acme-challenge/ { root /var/www/letsencrypt; }`，目录先建好。
2. certbot 以 webroot 方式对 IP 申请，profile 选 short-lived（先 `certbot --help` 确认本机版本/插件的 profile 参数写法）。产物：`/etc/letsencrypt/live/<ip>/fullchain.pem` + `privkey.pem`，续期配置 `/etc/letsencrypt/renewal/<ip>.conf`。
3. 业务端口任意（不一定要 443）：nginx 用该证书终结 TLS 再反代本地应用端口——`listen <port> ssl http2; ssl_certificate /etc/letsencrypt/live/<ip>/fullchain.pem; ssl_certificate_key .../privkey.pem; proxy_pass http://127.0.0.1:<app_port>;`。
4. 验证要看证书校验位，不能只看 200：
   ```
   openssl x509 -in /etc/letsencrypt/live/<ip>/fullchain.pem -noout -subject -issuer -dates -ext subjectAltName
   curl -s -o /dev/null -w '%{http_code} verify=%{ssl_verify_result}\n' https://<ip>:<port>/login   # verify=0 才算通
   ```
5. 续期：`systemctl list-timers | grep -i certbot` 应有 certbot-renew.timer；6 天效期意味着长期依赖 80 的 webroot 路径，改 80 的 nginx 配置前先确认 challenge 路径还通。

## Procedure

1. **Check outbound reachability first** (seconds, saves a download):
   `curl -s -o /dev/null -w '%{http_code}\n' --max-time 10 https://localhost.run` (any HTTP code incl. 405 = reachable).
2. **localhost.run — nothing to install, start here:**
   run in a background terminal with a timeout guard:
   ```
   timeout 180 bash -c 'sleep 170 | ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null \
     -o ConnectTimeout=10 -o ServerAliveInterval=10 -R 80:localhost:<port> nokey@localhost.run' > lhr.log 2>&1
   ```
   `sleep N |` keeps stdin open — in a non-tty session ssh exits at once if stdin is closed.
   Wait ~12–15 s, then: `grep -oE 'https://[a-z0-9]+\.app\.lhr\.life' lhr.log | head -1`
3. **cloudflared quick tunnel (fallback):**
   - Download with resume in a background process if needed (GitHub release is slow from CN VPS: ~22 KB/s; mirror `https://ghfast.top/https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64` helps; expected size 40420102 B). Check `./cloudflared --version` before using.
   - Start: `timeout 600 ./cloudflared tunnel --url http://127.0.0.1:<port> --no-autoupdate > cf.log 2>&1`
   - On `failed to request quick Tunnel: ... 429` loop it: `for i in 1 2 3; do timeout 25 ./cloudflared tunnel --url ... > cf.log 2>&1; U=$(grep -oE 'https://[a-z0-9-]+\.trycloudflare\.com' cf.log | head -1); [ -n "$U" ] && break; sleep 20; done`
4. **Verify end to end — the printed URL is not evidence:**
   ```
   curl -s -o /tmp/p.html -w 'http=%{http_code} t=%{time_total}s size=%{size_download}\n' --max-time 25 "$URL/login"
   grep -oiE '<title>[^<]*</title>' /tmp/p.html      # must be the real app title
   ```
   302 → /login then 200 with the app's `<title>` is the pass condition for an auth-gated app.
5. **Stop the tunnel after the test** (both processes outlive the call unless bounded).

## Pitfalls

- **先判断能不能签 IP 证书，再选隧道**：有公网 IP + 80 可达时 IP 证书给的是恒定 URL，省掉隧道随机域名、常驻守护进程、断线重连三件事；localhost.run / cloudflared 只在没有公网 IP 或 80 被封时用。
- **The hostname is random and changes on every restart / reconnect.** Never bake it into a QR or config at deploy time: run a supervisor that parses the URL out of the tunnel log, writes it to a file the app reads (e.g. `tunnel_url.txt`), and rewrites it after a reconnect. Links built from a stale hostname die silently.
- **429 ≠ blocked in this region.** Quick-tunnel provisioning is rate-limited per IP; the third consecutive attempt can succeed. Retry before writing the option off.
- **Never `pkill -f <pattern>` when `<pattern>` also appears in your own command line** — it matches the shell running it and kills your own call (exit -15). `pgrep -a` first and kill by pid, or use a pattern absent from the command.
- Free-tier latency is part of the user-visible experience (a confirm page taking 5 s at the checkout counter is a product problem, not a detail): measure `time_total` and report it.
- Server-side curl only proves the tunnel + app; **cellular-4G reachability is proven by the user scanning the QR once from a phone off-WiFi** — ask for that before calling it done.
- Cloudflared from GitHub can be a truncated download: verify size/version, a partial binary starts but fails oddly.
