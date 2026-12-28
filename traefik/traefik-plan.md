# Traefik Reverse Proxy Plan for Proxmox LXC Containers

> Based on [proxmox-pve.md](../proxmox-pve.md) (generated Dec 25, 2026) and [proxmox-pve-mini.md](../proxmox-pve-mini.md).
> Management UI: **Traefik Manager** running on port `5000` (expected at `http://192.168.1.76:5000`).

---

## 1. Goal & Target Architecture

Replace memorized `http://<ip>:<port>` bookmarks with clean, consistent **`*.home.arpa`** hostnames (e.g., `https://jellyfin.home.arpa`, `https://pihole.home.arpa`) fronted by the existing **Traefik LXC (CT 100)** and managed through **Traefik Manager (`:5000`)**.

- **Strictly on-network (LAN-only)** — zero public port forwarding required, using Pi-hole for local DNS. Tailscale is out of scope for this setup.
- **Non-disruptive rollout** — existing direct URLs (`http://192.168.1.x:<port>`) continue working while routes are added and tested.

```mermaid
flowchart LR
    Client["Browser / Mobile App (LAN)"] -->|"1. Resolve *.home.arpa"| PiHole["Pi-hole (CT 101)<br/>192.168.1.248:53"]
    PiHole -->|"Returns 192.168.1.76"| Client
    Client -->|"2. HTTP(S) :80 / :443"| Traefik["Traefik (CT 100)<br/>192.168.1.76"]
    Admin["Admin"] -.->|"Manage via UI :5000"| TM["Traefik Manager<br/>192.168.1.76:5000"]
    TM -.->|"Writes config"| Traefik
    Traefik -->|"3. Proxy by Host header"| Apps["13 Web-UI LXC Containers<br/>(192.168.1.x:port)"]
```

---

## 2. Confirmed Decisions

| Decision | Confirmed Choice | Details |
| --- | --- | --- |
| **Base domain** | **`home.arpa`** | RFC 8375 special-use local domain (safe, no mDNS `.local` conflicts). |
| **Scope / Tailscale** | **LAN-only** | Strictly on-network. Existing Tailscale installs on CTs 102/103/104/106 are out of scope and left untouched. |
| **TLS / HTTPS** | **Local CA (`mkcert`)** | Generate a wildcard certificate for `*.home.arpa` + `home.arpa`, configure it as Traefik's default TLS cert, and install `rootCA.pem` on your trusted LAN devices (zero browser warnings; works with **ESPConnect Web Serial** and mobile apps). |
| **IP stability** | **Confirmed: Done** | Router DHCP reservations are already configured for the containers (MACs kept in Section 3 for reference). |

---

## 3. Container Inventory & Routing Matrix

All **16 LXC containers** from [proxmox-pve.md](../proxmox-pve.md) are accounted for below. Containers use DHCP with router reservations already in place.

| CT ID | Hostname | Current IP | MAC Address (`net0`) | Current Service URL | Proposed Hostname | Traefik Backend URL | Proxy? | Notes / Gotchas |
| :---: | --- | --- | --- | --- | --- | --- | :---: | --- |
| **100** | `traefik` | `192.168.1.76` | `BC:24:11:6F:DE:68` | Traefik Manager `:5000` | `traefik.home.arpa` *(optional)* | `http://192.168.1.76:5000` | Optional | Reverse proxy itself; **2G rootfs** (watch logs). Keep direct `:5000` working as fallback. |
| **101** | `pihole` | `192.168.1.248` | `BC:24:11:75:83:EE` | `http://pihole:80/admin` | `pihole.home.arpa` | `http://192.168.1.248:80` | **Yes** | Needs **`/` → `/admin` redirect middleware**. DNS (`:53`) stays direct — do **not** proxy DNS. |
| **102** | `excalidraw` | `192.168.1.74` | `BC:24:11:97:BD:11` | `http://excalidraw:3000` | `excalidraw.home.arpa` | `http://192.168.1.74:3000` | **Yes** | Standard HTTP/WS. |
| **103** | `audiobookshelf` | `192.168.1.180` | `BC:24:11:4D:D9:51` | `http://audiobookshelf:13378` | `audiobookshelf.home.arpa` | `http://192.168.1.180:13378` | **Yes** | Uses WebSockets (Socket.IO). Mobile apps strongly prefer valid HTTPS. |
| **104** | `jellyfin` | `192.168.1.203` | `BC:24:11:30:2D:33` | `http://jellyfin:8096` | `jellyfin.home.arpa` | `http://192.168.1.203:8096` | **Yes** | Add `192.168.1.76` to Jellyfin's **Known Proxies** setting. Uses WebSockets. |
| **105** | `freshrss` | `192.168.1.179` | `BC:24:11:AE:CD:99` | `http://freshrss:80` | `freshrss.home.arpa` | `http://192.168.1.179:80` | **Yes** | Simple HTTP backend. Great pilot route. Check base URL if using RSS mobile apps over HTTPS. |
| **106** | `stirling-pdf` | `192.168.1.186` | `BC:24:11:4D:0E:09` | `http://stirling-pdf:8080` | `stirling.home.arpa` *(or `pdf.home.arpa`)* | `http://192.168.1.186:8080` | **Yes** | Test large PDF upload/OCR timeouts. |
| **109** | `qbittorrent` | `192.168.1.45` | `BC:24:11:20:01:5D` | `http://qbittorrent:8090` | `qbittorrent.home.arpa` *(or `qbt.home.arpa`)* | `http://192.168.1.45:8090` | **Yes** | **CSRF / Host header check** often blocks proxied logins until adjusted in qBittorrent WebUI settings. |
| **111** | `espconnect` | `192.168.1.34` | `BC:24:11:1C:33:7B` | `https://espconnect:443` *(doc said `http://`)* | `espconnect.home.arpa` | `https://192.168.1.34:443` | **Yes** | **Confirmed HTTPS** on `:443` (attach `insecure-transport` for backend cert). **Web Serial requires trusted HTTPS** (`mkcert` fixes this). |
| **112** | `metube` | `192.168.1.247` | `BC:24:11:C7:AA:72` | `http://metube:8081` | `metube.home.arpa` | `http://192.168.1.247:8081` | **Yes** | Uses WebSockets (Socket.IO) for download progress. Good pilot route. |
| **113** | `ansible` | `192.168.1.90` | `BC:24:11:88:5C:65` | *(none)* | — | — | **No** | CLI/control node (Fedora). Keep SSH direct on `:22`. |
| **114** | `semaphore` | `192.168.1.11` | `BC:24:11:B7:FF:82` | `http://semaphore:3000` | `semaphore.home.arpa` | `http://192.168.1.11:3000` | **Yes** | Uses WebSockets for live Ansible run logs. Verify cookie/origin behavior on HTTPS. |
| **115** | `n8n` | `192.168.1.241` | `BC:24:11:0E:AB:36` | `http://n8n:5678` | `n8n.home.arpa` | `http://192.168.1.241:5678` | **Yes** | Set `N8N_HOST`, `N8N_PROTOCOL`, `WEBHOOK_URL`, and proxy-hop env vars (see Phase 5). |
| **116** | `convertx` | `192.168.1.18` | `BC:24:11:10:FB:5C` | `http://convertx:3000` | `convertx.home.arpa` | `http://192.168.1.18:3000` | **Yes** | Test large file uploads/conversions and secure cookie settings on HTTPS. |
| **117** | `centos` | `192.168.1.117` | `BC:24:11:44:69:DD` | *(none)* | — | — | **No** | General OS container (CentOS). No web UI; keep SSH direct. |
| **119** | `homebridge` | `192.168.1.126` | `BC:24:11:64:F4:CB` | `http://homebridge:8581` | `homebridge.home.arpa` | `http://192.168.1.126:8581` | **Yes** | Proxy Config UI X (`:8581`) only. Do **not** proxy HomeKit HAP/mDNS ports. |

---

## 4. Phase 1 — Prerequisites & Network Stability ✅ Complete

1. ~~**Create DHCP reservations on your router**~~ — **Already done** (keep the MAC/IP table in Section 3 as reference when adding future containers).
2. ~~**Review Proxmox startup order**~~ — **Done** (`pihole` and `traefik` startup order updated to start before app containers).
3. ~~**Check CT 100 (`traefik`) health & disk space:**~~ — **Confirmed OK** (enough disk space on `2G` rootfs and Traefik Manager access at `http://192.168.1.76:5000` is working; still avoid verbose unrotated access logs).
4. ~~**Confirm Traefik dynamic config path & ports on CT 100:**~~ — **Confirmed ready** (`:80` / `:443` configured, Traefik Manager synced to CT 100 config, and backups enabled).
5. ~~**Pre-check `espconnect` (CT 111) protocol on port 443:**~~ — **Confirmed HTTPS** (`https://192.168.1.34:443`). Use `serversTransport: insecure-transport` on its Traefik service if its backend cert is self-signed.

---

## 5. Phase 2 — Local DNS in Pi-hole (CT 101) ✅ Complete

Point `home.arpa` to Traefik (`192.168.1.76`) so every client on the LAN resolves `*.home.arpa` automatically.

### Recommended: Single Wildcard Record (No Per-App DNS Editing)
Adding a wildcard lets you spin up new Traefik routes later without touching Pi-hole again.

Check Pi-hole version first (`pihole -v` inside CT 101), because v5 and v6 handle custom dnsmasq settings slightly differently:

- **Pi-hole v6:** Enable `misc.etc_dnsmasq_d = true` in Settings → All settings (or `/etc/pihole/pihole.toml`), then add `/etc/dnsmasq.d/99-traefik-wildcard.conf`:
  ```text
  address=/.home.arpa/192.168.1.76
  ```
  Restart DNS (`pihole reloaddns`).
- **Pi-hole v5:** Create `/etc/dnsmasq.d/99-traefik-wildcard.conf` with the same single line, then run `pihole restartdns`.

### Alternative: Individual Local DNS Records
If you prefer explicit records only, add one A record per routed hostname in **Pi-hole → Local DNS → DNS Records**, each pointing to `192.168.1.76`.

### Verify DNS
```bash
dig +short freshrss.home.arpa @192.168.1.248
dig +short jellyfin.home.arpa @192.168.1.248
```
Both should return `192.168.1.76`. (If your DHCP server hands out a secondary non-Pi-hole DNS server like `1.1.1.1`, remove it so clients don't bypass Pi-hole and fail to resolve local names.)

---

## 6. Phase 3 — Base Traefik Configuration (in Traefik Manager `:5000`) ✅ Complete

Configure these shared building blocks **before** creating individual container routes.

1. **Entrypoints (Static Config in Traefik Manager):**
   - `web` on `:80`
   - `websecure` on `:443`
   - *(Optional, once HTTPS is working)* Enable HTTP → HTTPS permanent redirect on the `web` entrypoint so typing `http://jellyfin.home.arpa` automatically upgrades to `https://`.
2. **Local CA & Wildcard Certificate (`mkcert` for `*.home.arpa`):**
   1. On your workstation (install `mkcert` via your package manager if not already installed), initialize the local CA and generate the wildcard cert:
      ```bash
      mkcert -install
      mkcert -cert-file home.arpa.crt -key-file home.arpa.key "*.home.arpa" home.arpa
      ```
      *(Keep `rootCA-key.pem` private — never copy it to servers or commit it to Git. Only `rootCA.pem` gets distributed to client devices.)*
   2. Copy the server cert and key to CT 100 (`traefik`) and lock down permissions:
      ```bash
      ssh root@192.168.1.76 "mkdir -p /etc/traefik/certs"
      scp home.arpa.crt home.arpa.key root@192.168.1.76:/etc/traefik/certs/
      ssh root@192.168.1.76 "chmod 600 /etc/traefik/certs/home.arpa.key && chmod 644 /etc/traefik/certs/home.arpa.crt"
      ```
   3. Register `home.arpa.crt` and `home.arpa.key` as Traefik's **default TLS certificate** in dynamic config (see the `tls:` block in the reference YAML below, configurable via Traefik Manager's raw YAML editor or dynamic config file).
   4. Locate `rootCA.pem` with `mkcert -CAROOT` and install it on each LAN device you want to trust `https://*.home.arpa`:
      - **Linux workstation:** already trusted by `mkcert -install` (or import into system/Firefox trust store as needed).
      - **macOS:** double-click `rootCA.pem` → Keychain Access → System → Always Trust.
      - **Windows:** import into *Trusted Root Certification Authorities*.
      - **iOS / Android:** install `rootCA.pem` profile (on iOS, also enable full trust under *Settings → General → About → Certificate Trust Settings*).
3. **ServersTransport for Self-Signed Backends:**
   - Handled in Traefik Manager's **YAML** tab (dynamic config under `http.serversTransports`, see reference YAML in Phase 4) — or via the **Skip TLS Verify** toggle directly when creating the `espconnect` route in Phase 4C.
   - Use this **only** for backends that serve HTTPS with a self-signed cert (`espconnect`, and optionally Proxmox VE later) — not globally.
4. **Shared Middlewares (in Traefik Manager → Middlewares):**
   - `pihole-admin-redirect`: `redirectRegex` redirecting bare root `^https?://([^/]+)/?$` → `https://${1}/admin/` (adjust scheme if HTTP-only).
   - `security-headers` *(optional)*: basic safe headers (`frameDeny: false` or `SAMEORIGIN`, `contentTypeNosniff: true`, `browserXssFilter: true`) — test carefully so you don't break embedded UIs like n8n, Homebridge, or Excalidraw.
   - `lan-only` *(optional defense-in-depth)*: `ipAllowList` restricting admin routes (`traefik`, `pihole`, `qbittorrent`, `semaphore`, `n8n`) to `192.168.1.0/24`.
5. **Turn on Config Backups:**
   - Take a manual backup snapshot in Traefik Manager before adding routes.

---

## 7. Phase 4 — Add Routes in Traefik Manager

### Step 4A: Pilot Batch (3 Routes First)
Add these three first to validate the full path (DNS → TLS → proxy → WebSockets → middleware):
1. **`freshrss.home.arpa`** → `http://192.168.1.179:80` (simplest HTTP test)
2. **`metube.home.arpa`** → `http://192.168.1.247:8081` (validates WebSockets / Socket.IO)
3. **`pihole.home.arpa`** → `http://192.168.1.248:80` + `pihole-admin-redirect` middleware (validates middleware + redirects)

Verify all three in a browser (and check for valid padlock if using HTTPS) before continuing.

### Step 4B: Straightforward Remaining Routes
Add in Traefik Manager (one route + backend service each, entrypoint `websecure` with TLS):
- `excalidraw.home.arpa` → `http://192.168.1.74:3000`
- `stirling.home.arpa` → `http://192.168.1.186:8080`
- `convertx.home.arpa` → `http://192.168.1.18:3000`
- `homebridge.home.arpa` → `http://192.168.1.126:8581`
- `semaphore.home.arpa` → `http://192.168.1.11:3000`

### Step 4C: Services Needing App-Side Tweaks
Add these routes, then immediately complete their matching checklist item in Phase 5:
- `audiobookshelf.home.arpa` → `http://192.168.1.180:13378`
- `jellyfin.home.arpa` → `http://192.168.1.203:8096`
- `qbittorrent.home.arpa` → `http://192.168.1.45:8090`
- `n8n.home.arpa` → `http://192.168.1.241:5678`
- `espconnect.home.arpa` → `https://192.168.1.34:443` + `serversTransport: insecure-transport` *(confirmed HTTPS backend)*

### Step 4D: Optional Route for Traefik Manager Itself
- `traefik.home.arpa` → `http://192.168.1.76:5000` *(attach `lan-only` middleware and keep Traefik Manager login enabled; `http://192.168.1.76:5000` stays available as emergency access).*

### Reference Dynamic YAML (For Sanity-Checking Traefik Manager Output)
You do **not** need to hand-edit YAML since Traefik Manager handles it, but this illustrates the expected structure for two tricky routes (`pihole` and `espconnect`):

```yaml
tls:
  # mkcert local CA wildcard cert for *.home.arpa and home.arpa
  certificates:
    - certFile: /etc/traefik/certs/home.arpa.crt
      keyFile: /etc/traefik/certs/home.arpa.key
  stores:
    default:
      defaultCertificate:
        certFile: /etc/traefik/certs/home.arpa.crt
        keyFile: /etc/traefik/certs/home.arpa.key

http:
  routers:
    pihole:
      rule: "Host(`pihole.home.arpa`)"
      entryPoints: ["websecure"]
      middlewares: ["pihole-admin-redirect"]
      service: pihole-svc
      tls: {}   # uses defaultCertificate store above
    espconnect:
      rule: "Host(`espconnect.home.arpa`)"
      entryPoints: ["websecure"]
      service: espconnect-svc
      tls: {}

  middlewares:
    pihole-admin-redirect:
      redirectRegex:
        regex: "^https?://([^/]+)/?$"
        replacement: "https://${1}/admin/"
        permanent: false

  services:
    pihole-svc:
      loadBalancer:
        servers:
          - url: "http://192.168.1.248:80"
    espconnect-svc:
      loadBalancer:
        serversTransport: insecure-transport
        servers:
          - url: "https://192.168.1.34:443"

  serversTransports:
    insecure-transport:
      insecureSkipVerify: true
```

---

## 8. Phase 5 — Per-App Post-Configuration Checklist

These are the exact app-side adjustments needed so nothing misbehaves behind Traefik:

- [ ] **Pi-hole (CT 101):** Confirm `https://pihole.home.arpa/` redirects cleanly to `/admin/` and login/API calls work (on Pi-hole v6, check `webserver.domain` if redirects loop or API warns).
- [ ] **ESPConnect (CT 111):** Backend confirmed as `https://192.168.1.34:443` (`insecure-transport`). Test flashing / **Web Serial** device picker in Chromium/Chrome over `https://espconnect.home.arpa` (trusted via `mkcert`).
- [ ] **qBittorrent (CT 109):** In **Options → Web UI → Security**:
  - If login returns `Unauthorized`, disable *Enable Host header validation* (or add `qbittorrent.home.arpa` / configure reverse proxy support with `192.168.1.76` trusted).
  - Verify CSRF protection still works cleanly with the new hostname.
- [ ] **n8n (CT 115):** Update n8n environment config (and restart service):
  - `N8N_HOST=n8n.home.arpa`
  - `N8N_PROTOCOL=https`
  - `WEBHOOK_URL=https://n8n.home.arpa/`
  - `N8N_PROXY_HOPS=1` (prevents `X-Forwarded-For` validation errors; leave `N8N_SECURE_COOKIE` at default `true` once using HTTPS)
- [ ] **Jellyfin (CT 104):** In **Dashboard → Networking**:
  - Add `192.168.1.76` to **Known Proxies**.
  - Test video playback, scrubbing, and admin dashboard live sessions (WebSocket).
- [ ] **Audiobookshelf (CT 103):** Log in via `https://audiobookshelf.home.arpa`, test playback sync, and update the mobile app server URL if desired.
- [ ] **Semaphore (CT 114):** Verify login persists across refresh and live task output streams properly (WebSocket).
- [ ] **FreshRSS (CT 105):** Verify feeds refresh and check `base_url` / API endpoints if using mobile RSS readers.
- [ ] **Homebridge (CT 119):** Verify Config UI X loads and live log view streams (WebSocket). Confirm HomeKit accessories still respond normally on Apple Home.
- [ ] **Stirling-PDF (CT 106) & ConvertX (CT 116):** Upload a large file (e.g., 50+ MB) to confirm no unexpected timeout or request-size failure occurs.

---

## 9. Phase 6 — Verification, Rollback & Maintenance

### Smoke Test Checklist
- [ ] Resolve every hostname from a LAN client (check both desktop and phone on Wi-Fi).
- [ ] Confirm HTTP → HTTPS redirect works (if enabled).
- [ ] Confirm valid TLS padlock with zero certificate warnings.
- [ ] Check Traefik Manager's **Topology / Route Map** to verify all 13 (+ optional `traefik`) routes are healthy and green.
- [ ] Test at least one WebSocket-heavy app (`metube`, `homebridge`, or `semaphore`) to confirm live updates work.
- [ ] Check disk free space on CT 100 (`df -h /`) after a week of normal use to make sure logs aren't filling the `2G` rootfs.

### Rollback Plan
- Every container's original `http://192.168.1.x:<port>` URL stays active throughout this rollout — if any single route breaks, use its direct IP:port URL immediately while debugging.
- In Traefik Manager, disable just the problematic route toggle (or restore the Phase 3 backup snapshot) — no other containers are affected.

### Ongoing Maintenance
- **Adding a new LXC later:** Give it a DHCP reservation → add one route in Traefik Manager → done (wildcard DNS + wildcard TLS cover it automatically).
- **Certificate renewal:** `mkcert` certificates last ~2+ years; set a reminder to re-run the `mkcert` command and overwrite `/etc/traefik/certs/home.arpa.{crt,key}` on CT 100 before expiry (clients do **not** need a new `rootCA.pem` as long as you keep the same local CA).
- **Backups:** Keep Traefik Manager config backups enabled (and consider pushing/syncing them to your existing backup storage described in [Kevin-Homelab.md](../includes/Kevin-Homelab.md)).

---

## 10. Optional Future Additions (Out of Scope for Initial Rollout)

Once the 13 LXC routes above are stable, you can easily add:
- **Proxmox VE Web UI (`pve.home.arpa`):** Route to `https://<pve-ip>:8006` using `insecure-transport` (supports noVNC console WebSockets).
- **Home Assistant OS VM (`haos-mini`, VM 107 from [proxmox-pve-mini.md](../proxmox-pve-mini.md)):** Once you confirm its LAN IP, add `http://<ha-ip>:8123` and add `use_x_forwarded_for: true` + `trusted_proxies: [192.168.1.76]` in HA's `configuration.yaml`.
- **Dashboard / Start Page:** Add a lightweight homepage (e.g., Homepage, Glance, or Dashy) linking all `https://<app>.home.arpa` URLs in one place.
