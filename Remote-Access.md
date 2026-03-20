# Remote Access

HTTPS access to Plex and Seerr from outside your LAN using [DuckDNS](https://www.duckdns.org) dynamic DNS and [Caddy](https://caddyserver.com) reverse proxy with automatic Let's Encrypt certificates.

## How It Works

```
Internet ──► Router (ports 80/443) ──► Caddy (HTTPS termination)
                                            ├──► Plex         (localhost:32400)
                                            ├──► Seerr        (localhost:5055)
                                            └──► Status Page  (localhost:8080)
```

- **DuckDNS** keeps your domain pointing to your public IP (updated every 5 minutes)
- **Caddy** handles HTTPS with auto-renewed Let's Encrypt certificates via DNS-01 challenge
- Both run as Docker containers in the compose stack

## Setup

### 1. Register DuckDNS Subdomains

1. Go to [duckdns.org](https://www.duckdns.org) and sign in
2. Register two subdomains (e.g., `myplex` and `myseerr`)
3. Copy your DuckDNS token

### 2. Configure Environment

Add to your `.env`:
```bash
DUCKDNS_TOKEN=your_duckdns_token
DUCKDNS_SUBDOMAINS=myplex,myseerr
CADDY_DOMAIN_PLEX=myplex.duckdns.org
CADDY_DOMAIN_SEERR=myseerr.duckdns.org
CADDY_DOMAIN_STATUS=mystatus.duckdns.org
```

### 3. Caddyfile

The `caddy/Caddyfile` uses environment variables for domain names — no editing required. The domains come from the `.env` variables above.

```caddyfile
{$CADDY_DOMAIN_PLEX} {
    tls {
        dns duckdns {env.DUCKDNS_TOKEN}
    }
    header {
        Strict-Transport-Security "max-age=31536000;"
        X-Content-Type-Options "nosniff"
        Referrer-Policy "no-referrer-when-downgrade"
        -Server
    }
    reverse_proxy localhost:32400 {
        header_up X-Real-IP {remote_host}
    }
}

{$CADDY_DOMAIN_SEERR} {
    tls {
        dns duckdns {env.DUCKDNS_TOKEN}
    }
    header {
        Strict-Transport-Security "max-age=31536000;"
        X-Content-Type-Options "nosniff"
        Referrer-Policy "no-referrer-when-downgrade"
        -Server
    }
    reverse_proxy localhost:5055 {
        header_up X-Real-IP {remote_host}
    }
}
```

### 4. Firewall

```bash
sudo ufw allow 80/tcp comment 'Caddy HTTP redirect'
sudo ufw allow 443/tcp comment 'Caddy HTTPS'
```

### 5. Router Port Forwarding

Forward these ports to your server's LAN IP:

| Port | Protocol | Purpose | Required? |
|------|----------|---------|-----------|
| 32400 | TCP | Plex direct access (apps, smart TVs) | Yes — Plex apps don't use the reverse proxy |
| 443 | TCP | Caddy HTTPS (web browser access) | Yes |
| 80 | TCP | Caddy HTTP → HTTPS redirect | Recommended |

**Why is port 32400 still needed?** Without Plex Pass, you can't set `customConnections` to point Plex apps at the reverse proxy. Plex apps (Roku, Apple TV, phones, smart TVs) connect directly on port 32400. The Caddy HTTPS URL (`https://myplex.duckdns.org`) only works in **web browsers**.

### 6. Deploy

```bash
docker compose up -d --build caddy duckdns
```

### 7. Verify

```bash
# Check DuckDNS IP update
docker logs duckdns

# Check TLS certificate status
docker logs caddy
```

From a phone on mobile data, open `https://myplex.duckdns.org` and `https://myseerr.duckdns.org`.

## LAN Access (Same Domain)

For the DuckDNS domains to work on your local network, you need one of:

1. **Router DNS override** (best) — point the domains to your server's LAN IP
2. **Hairpin NAT** — if your router supports it, no extra config needed
3. **`/etc/hosts`** — add entries on each local device

## Notes

- The custom Caddy image (`caddy/Dockerfile`) includes the [caddy-dns/duckdns](https://github.com/caddy-dns/duckdns) plugin for DNS-01 challenges
- Caddy uses `network_mode: host` to reach Plex and Seerr on localhost
- The build step requires `network: host` in compose due to IPv6 connectivity issues in the default bridge network
- Without Plex Pass, the reverse proxy is useful for **web browser access**. Plex apps (Roku, Apple TV, etc.) still connect via port 32400 directly
- Certificates auto-renew — no maintenance required
