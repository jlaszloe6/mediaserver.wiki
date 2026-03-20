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
2. Register three subdomains (e.g., `myplex`, `myseerr`, and `mystatus`)
3. Copy your DuckDNS token

### 2. Configure Environment

Add to your `.env`:
```bash
DUCKDNS_TOKEN=your_duckdns_token
DUCKDNS_SUBDOMAINS=myplex,myseerr,mystatus
CADDY_DOMAIN_PLEX=myplex.duckdns.org
CADDY_DOMAIN_SEERR=myseerr.duckdns.org
CADDY_DOMAIN_STATUS=mystatus.duckdns.org
```

### 3. Caddyfile

The `caddy/Caddyfile` uses environment variables for domain names — no editing required. The domains come from the `.env` variables above.

```caddyfile
(security_headers) {
    header {
        Strict-Transport-Security "max-age=31536000;"
        X-Content-Type-Options "nosniff"
        Referrer-Policy "no-referrer-when-downgrade"
        -Server
    }
}

(geoip_hungary) {
    @blocked {
        not remote_ip 10.0.0.0/8 172.16.0.0/12 192.168.0.0/16 127.0.0.0/8
        not maxmind_geolocation {
            db_path "/data/geolite2/GeoLite2-Country.mmdb"
            allow_countries HU
        }
    }
    respond @blocked 403
}

{$CADDY_DOMAIN_PLEX} {
    tls { dns duckdns {env.DUCKDNS_TOKEN} }
    import security_headers
    import geoip_hungary
    reverse_proxy localhost:32400 { header_up X-Real-IP {remote_host} }
}

{$CADDY_DOMAIN_SEERR} {
    tls { dns duckdns {env.DUCKDNS_TOKEN} }
    import security_headers
    import geoip_hungary
    reverse_proxy localhost:5055 { header_up X-Real-IP {remote_host} }
}

{$CADDY_DOMAIN_STATUS} {
    tls { dns duckdns {env.DUCKDNS_TOKEN} }
    import security_headers
    import geoip_hungary
    reverse_proxy localhost:8080 { header_up X-Real-IP {remote_host} }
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
| 443 | TCP | Caddy HTTPS (web browser access) | Yes |
| 80 | TCP | Caddy HTTP → HTTPS redirect | Recommended |
| 51820 | UDP | WireGuard VPN | Yes — see [[VPN]] |

**Plex apps** (phones, smart TVs) can't use the Caddy reverse proxy without Plex Pass. Instead, a [[VPN|WireGuard VPN]] tunnel gives devices full LAN access so Plex discovery works natively. Port 32400 no longer needs to be forwarded.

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

A **dnsmasq** container resolves the DuckDNS domains to the server's LAN IP automatically. Point your devices' DNS to the server IP (`$SERVER_IP`) — either per-device or via your router's DHCP DNS setting.

If dnsmasq is not used, alternatives:

1. **Router DNS override** — point the domains to your server's LAN IP
2. **Hairpin NAT** — if your router supports it
3. **`/etc/hosts`** — add entries on each local device

## Notes

- The custom Caddy image (`caddy/Dockerfile`) includes [caddy-dns/duckdns](https://github.com/caddy-dns/duckdns) for DNS-01 challenges and [caddy-maxmind-geolocation](https://github.com/porech/caddy-maxmind-geolocation) for GeoIP country filtering
- GeoIP filter allows only Hungarian IPs (plus private/LAN ranges). Requires `MAXMIND_ACCOUNT_ID` and `MAXMIND_LICENSE_KEY` in `.env`. GeoLite2 database is downloaded on first start and refreshed weekly by cron
- Caddy uses `network_mode: host` to reach Plex and Seerr on localhost
- The build step requires `network: host` in compose due to IPv6 connectivity issues in the default bridge network
- Without Plex Pass, the reverse proxy is useful for **web browser access**. Plex apps connect via [[VPN|WireGuard VPN]] instead
- Certificates auto-renew — no maintenance required
