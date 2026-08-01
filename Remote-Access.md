HTTPS access to Jellyfin, Seerr, the Status Page, Navidrome, and Audiobookshelf from outside your LAN using [DuckDNS](https://www.duckdns.org) dynamic DNS and [Caddy](https://caddyserver.com) reverse proxy with automatic Let's Encrypt certificates.

## How It Works

```
Internet ──► Router (port 443) ──► Caddy (HTTPS termination)
                                        ├──► Jellyfin        (jellyfin:8096)
                                        ├──► Seerr           (seerr:5055)
                                        ├──► Status Page     (statuspage:8080)
                                        ├──► Navidrome       (navidrome:4533)
                                        └──► Audiobookshelf  (audiobookshelf:13378)
```

- **DuckDNS** keeps your domains pointing to your public IP (updated every 5 minutes)
- **Caddy** handles HTTPS with auto-renewed Let's Encrypt certificates via DNS-01 challenge
- Both run as Docker containers on the `mediaserver` bridge network
- Caddy reverse-proxies to service names on the bridge network (not localhost)

## DuckDNS Domains

Register five subdomains at [duckdns.org](https://www.duckdns.org) and configure them in `.env`. Example:

| Domain | Backend |
|--------|---------|
| `my-mediaserver.duckdns.org` | Jellyfin |
| `my-seerr.duckdns.org` | Seerr |
| `my-status.duckdns.org` | Status Page |
| `my-music.duckdns.org` | Navidrome |
| `my-books.duckdns.org` | Audiobookshelf |

## Setup

### 1. Register DuckDNS Subdomains

1. Go to [duckdns.org](https://www.duckdns.org) and sign in
2. Register five subdomains
3. Copy your DuckDNS token

### 2. Configure Environment

Add to your `.env`:
```bash
DUCKDNS_TOKEN=your_duckdns_token
DUCKDNS_SUBDOMAINS=my-mediaserver,my-seerr,my-status,my-music,my-books
CADDY_DOMAIN_JELLYFIN=my-mediaserver.duckdns.org
CADDY_DOMAIN_SEERR=my-seerr.duckdns.org
CADDY_DOMAIN_STATUS=my-status.duckdns.org
CADDY_DOMAIN_NAVIDROME=my-music.duckdns.org
CADDY_DOMAIN_AUDIOBOOKSHELF=my-books.duckdns.org
```

### 3. Caddyfile

The `caddy/Caddyfile` uses environment variables for domain names -- no editing required. Caddy reverse-proxies to Docker service names on the bridge network:

```caddyfile
(base_headers) {
    header {
        Strict-Transport-Security "max-age=31536000; includeSubDomains"
        X-Content-Type-Options "nosniff"
        X-Frame-Options "DENY"
        Referrer-Policy "strict-origin-when-cross-origin"
        Permissions-Policy "camera=(), microphone=(), geolocation=(), payment=()"
        -Server
    }
}

(strict_csp) {
    header {
        Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline' https://challenges.cloudflare.com; style-src 'self' 'unsafe-inline'; img-src 'self' data:; frame-src https://challenges.cloudflare.com; connect-src 'self'; font-src 'self'"
    }
}

(seerr_csp) {
    header {
        Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline' https://challenges.cloudflare.com; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; frame-src https://challenges.cloudflare.com; connect-src 'self' https://api.themoviedb.org; font-src 'self'"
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
    import base_headers
    import strict_csp
    import geoip_hungary
    reverse_proxy jellyfin:8096 { header_up X-Real-IP {remote_host} }
}

{$CADDY_DOMAIN_SEERR} {
    tls { dns duckdns {env.DUCKDNS_TOKEN} }
    import base_headers
    import seerr_csp
    import geoip_hungary
    reverse_proxy seerr:5055 { header_up X-Real-IP {remote_host} }
}

{$CADDY_DOMAIN_STATUS} {
    tls { dns duckdns {env.DUCKDNS_TOKEN} }
    import base_headers
    import strict_csp
    import geoip_hungary
    reverse_proxy statuspage:8080 { header_up X-Real-IP {remote_host} }
}

{$CADDY_DOMAIN_NAVIDROME} {
    tls { dns duckdns {env.DUCKDNS_TOKEN} }
    import base_headers
    import strict_csp
    import geoip_hungary
    reverse_proxy navidrome:4533 { header_up X-Real-IP {remote_host} }
}

{$CADDY_DOMAIN_AUDIOBOOKSHELF} {
    tls { dns duckdns {env.DUCKDNS_TOKEN} }
    import base_headers
    import strict_csp
    import geoip_hungary
    reverse_proxy audiobookshelf:13378 { header_up X-Real-IP {remote_host} }
}
```

Note: Seerr gets its own CSP (`seerr_csp`) that additionally allows `img-src https:` and `connect-src https://api.themoviedb.org`, since it loads poster art and metadata directly from TMDB.

### 4. Firewall

```bash
sudo ufw allow 443/tcp comment 'Caddy HTTPS'
```

### 5. Router Port Forwarding

Forward port 443/TCP to your server's LAN IP. No other ports need forwarding for *this* -- remote access to Jellyfin/Seerr/Status Page/Navidrome/Audiobookshelf. Separately, Transmission's peer port (51413, TCP+UDP) also needs forwarding for torrent connectivity -- see [[Requirements]] for that, and [[Security Model]] for why it's exposed differently (no GeoIP/TLS) than the services above.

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

From a phone on mobile data, open your Jellyfin, Seerr, Navidrome, and Audiobookshelf DuckDNS URLs.

## LAN Access

LAN clients access Jellyfin directly via `http://$SERVER_IP:8096`. No DNS override is needed -- Jellyfin is published on the host at port 8096. Remote access uses the DuckDNS domain through Caddy.

## Android TV and Mobile Apps

Jellyfin apps (Android TV, iOS, Android) can connect via the DuckDNS HTTPS URL directly. No VPN is needed. Enter the server URL (e.g. `https://my-mediaserver.duckdns.org`) during app setup.

For LAN-only access, use `http://<server-ip>:8096`.

## Notes

- The custom Caddy image (`caddy/Dockerfile`) includes [caddy-dns/duckdns](https://github.com/caddy-dns/duckdns) for DNS-01 challenges and [caddy-maxmind-geolocation](https://github.com/porech/caddy-maxmind-geolocation) for GeoIP country filtering
- GeoIP filter allows only Hungarian IPs (plus private/LAN ranges). Requires `MAXMIND_ACCOUNT_ID` and `MAXMIND_LICENSE_KEY` in `.env`. The GeoLite2 database is downloaded on first start and refreshed weekly by `geodb-update.sh`
- Certificates auto-renew -- no maintenance required
