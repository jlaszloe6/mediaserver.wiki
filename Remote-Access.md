HTTPS access to Jellyfin, Seerr, and the Status Page from outside your LAN using [DuckDNS](https://www.duckdns.org) dynamic DNS and [Caddy](https://caddyserver.com) reverse proxy with automatic Let's Encrypt certificates.

## How It Works

```
Internet ──► Router (port 443) ──► Caddy (HTTPS termination)
                                        ├──► Jellyfin      (jellyfin:8096)
                                        ├──► Seerr         (seerr:5055)
                                        └──► Status Page   (statuspage:8080)
```

- **DuckDNS** keeps your domains pointing to your public IP (updated every 5 minutes)
- **Caddy** handles HTTPS with auto-renewed Let's Encrypt certificates via DNS-01 challenge
- Both run as Docker containers on the `mediaserver` bridge network
- Caddy reverse-proxies to service names on the bridge network (not localhost)

## DuckDNS Domains

Register three subdomains at [duckdns.org](https://www.duckdns.org) and configure them in `.env`. Example:

| Domain | Backend |
|--------|---------|
| `my-mediaserver.duckdns.org` | Jellyfin |
| `my-seerr.duckdns.org` | Seerr |
| `my-status.duckdns.org` | Status Page |

## Setup

### 1. Register DuckDNS Subdomains

1. Go to [duckdns.org](https://www.duckdns.org) and sign in
2. Register three subdomains
3. Copy your DuckDNS token

### 2. Configure Environment

Add to your `.env`:
```bash
DUCKDNS_TOKEN=your_duckdns_token
DUCKDNS_SUBDOMAINS=my-mediaserver,my-seerr,my-status
CADDY_DOMAIN_JELLYFIN=my-mediaserver.duckdns.org
CADDY_DOMAIN_SEERR=my-seerr.duckdns.org
CADDY_DOMAIN_STATUS=my-status.duckdns.org
```

### 3. Caddyfile

The `caddy/Caddyfile` uses environment variables for domain names -- no editing required. Caddy reverse-proxies to Docker service names on the bridge network:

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

{$CADDY_DOMAIN_JELLYFIN} {
    tls { dns duckdns {env.DUCKDNS_TOKEN} }
    import security_headers
    import geoip_hungary
    reverse_proxy jellyfin:8096 { header_up X-Real-IP {remote_host} }
}

{$CADDY_DOMAIN_SEERR} {
    tls { dns duckdns {env.DUCKDNS_TOKEN} }
    import security_headers
    import geoip_hungary
    reverse_proxy seerr:5055 { header_up X-Real-IP {remote_host} }
}

{$CADDY_DOMAIN_STATUS} {
    tls { dns duckdns {env.DUCKDNS_TOKEN} }
    import security_headers
    import geoip_hungary
    reverse_proxy statuspage:8080 { header_up X-Real-IP {remote_host} }
}
```

### 4. Firewall

```bash
sudo ufw allow 443/tcp comment 'Caddy HTTPS'
```

### 5. Router Port Forwarding

Forward port 443/TCP to your server's LAN IP. No other ports need to be forwarded for remote access.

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

From a phone on mobile data, open your Jellyfin and Seerr DuckDNS URLs.

## LAN Access (Same Domain)

A **dnsmasq** container resolves the DuckDNS domains to the server's LAN IP automatically, solving the hairpin NAT problem. Point your devices' DNS to the server IP (`$SERVER_IP`) -- either per-device or via your router's DHCP DNS setting.

If dnsmasq is not used, alternatives:

1. **Router DNS override** -- point the domains to your server's LAN IP
2. **Hairpin NAT** -- if your router supports it
3. **`/etc/hosts`** -- add entries on each local device

## Android TV and Mobile Apps

Jellyfin apps (Android TV, iOS, Android) can connect via the DuckDNS HTTPS URL directly. No VPN is needed. Enter the server URL (e.g. `https://my-mediaserver.duckdns.org`) during app setup.

For LAN-only access, use `http://<server-ip>:8096`.

## Notes

- The custom Caddy image (`caddy/Dockerfile`) includes [caddy-dns/duckdns](https://github.com/caddy-dns/duckdns) for DNS-01 challenges and [caddy-maxmind-geolocation](https://github.com/porech/caddy-maxmind-geolocation) for GeoIP country filtering
- GeoIP filter allows only Hungarian IPs (plus private/LAN ranges). Requires `MAXMIND_ACCOUNT_ID` and `MAXMIND_LICENSE_KEY` in `.env`. The GeoLite2 database is downloaded on first start and refreshed weekly by `geodb-update.sh`
- Certificates auto-renew -- no maintenance required
