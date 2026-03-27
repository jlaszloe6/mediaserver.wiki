The security model for this system. Honest about what is hardened and what assumes trust.

## Trust Model

This is a **homelab system for a single owner on a trusted network**. There are no guest users.

- **Owner**: full trust -- admin access to all services and the status page
- **Internet**: untrusted -- all external access goes through Caddy with GeoIP filtering and TLS

## Internet Exposure

Three services are reachable from the internet, all behind Caddy reverse proxy on the `mediaserver` bridge network:

| Domain | Backend | Purpose |
|--------|---------|---------|
| `$CADDY_DOMAIN_JELLYFIN` | `jellyfin:8096` | Jellyfin streaming |
| `$CADDY_DOMAIN_SEERR` | `seerr:5055` | Media request UI |
| `$CADDY_DOMAIN_STATUS` | `statuspage:8080` | Status page dashboard |

**Protections applied to all three:**
- TLS via Let's Encrypt (DNS-01 challenge, auto-renewal)
- GeoIP filter: only Hungarian IPs allowed (MaxMind GeoLite2-Country database, updated weekly by `geodb-update.sh`)
- LAN IPs (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16, 127.0.0.0/8) pass through without GeoIP check
- Security headers: HSTS (1 year), X-Content-Type-Options, Referrer-Policy, Server header removed

**Not exposed:**
- Sonarr, Radarr, Prowlarr, Transmission -- only reachable within the Docker bridge network

## Network Isolation

All services run on a custom Docker bridge network (`mediaserver`), with dnsmasq as the only host-network container.

**No Docker socket is mounted anywhere.** The cron container runs cleanup scripts via HTTP API calls to Sonarr/Radarr/Transmission, not via `docker exec`. This eliminates root-equivalent access from containers.

**Published ports** are minimal:

| Port | Service | Accessible from |
|------|---------|----------------|
| 443/tcp | Caddy | WAN (HTTPS) |
| 8096/tcp | Jellyfin | LAN only |
| 51413/tcp | Transmission | WAN (torrent peers) |
| 53 | dnsmasq | LAN only |

## Firewall (UFW)

```bash
sudo ufw default deny incoming
sudo ufw allow 443/tcp comment 'Caddy HTTPS'
sudo ufw allow from $LAN_SUBNET to any port 22 comment 'SSH from LAN'
sudo ufw allow from $LAN_SUBNET to any port 53 comment 'DNS from LAN'
sudo ufw deny all
```

All other incoming traffic is blocked. SSH is restricted to the LAN subnet.

## fail2ban

fail2ban is enabled to protect SSH against brute-force attacks. X11Forwarding is disabled in the SSH config.

## Authentication

### Status Page
- **Magic link**: email -> 15-minute token (SHA-256 hashed in DB, single-use) -> 30-day session
- **Access control**: `ALLOWED_EMAILS` allowlist (owner only)
- **CSRF**: per-session token on all POST forms
- **Turnstile**: Cloudflare captcha on login form (optional, degrades gracefully if not configured)
- **Rate limiting**: 3 attempts per 10 minutes per email (in-memory, resets on restart)
- **Session cookies**: `Secure`, `HttpOnly`, `SameSite=Lax`

### Jellyfin
- Local account auth (configured during setup wizard)
- No external auth provider needed

### Seerr
- Local auth (not Jellyfin auth)
- Configured during first-run wizard

### Other Services
- Sonarr, Radarr, Prowlarr: API key auth (keys in `.env`, never exposed to internet)
- Transmission: RPC with session ID (bridge network only)

## Runtime Isolation

The stack runs as a dedicated `mediaserver` system user (no login shell, in docker group):

- **Runtime**: `/opt/mediaserver` (owned by `mediaserver`, group-writable with setgid)
- **Containers**: PUID/PGID set via `.env` to match the `mediaserver` user's UID/GID
- **GitHub Actions runner**: systemd service running as `mediaserver`
- **Admin access**: developer user is in the `mediaserver` group for interactive management
- **SSH deploy keys**: stored in `/opt/mediaserver/.ssh/`, included in daily backup
- **`.ssh/`** added to `.gitignore` to prevent accidental commits

## Secrets Management

All secrets live in `.env` (gitignored, never committed, permissions `640`):

| Category | Variables |
|----------|-----------|
| API keys | `SONARR_API_KEY`, `RADARR_API_KEY`, `PROWLARR_API_KEY` |
| SMTP | `SMTP_SERVER`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_FROM` |
| Turnstile | `TURNSTILE_SITE_KEY`, `TURNSTILE_SECRET_KEY` |
| DNS | `DUCKDNS_TOKEN`, `MAXMIND_ACCOUNT_ID`, `MAXMIND_LICENSE_KEY` |
| Status page | `STATUSPAGE_SECRET_KEY` |

The `.env` file has `640` permissions -- readable by the `mediaserver` user and group only.

Scripts load secrets via `source .env` (not grep+cut). Docker services receive them via `${VAR}` interpolation in docker-compose.yml.

## Known Limitations

- **Rate limiting is in-memory**: resets on app restart. Acceptable for a single-user homelab.
- **No IP-based blocking**: rate limiting tracks by email only. An attacker could enumerate emails (but responses are constant -- "if registered, link sent").
- **GeoIP is not foolproof**: VPN users from other countries can appear as Hungarian. This is a convenience filter, not a security boundary.
- **PAM SSH agent auth**: passwordless sudo for SSH key-authenticated sessions via `pam_ssh_agent_auth`. Password-based or TTY logins still require sudo password.

## Related pages
- [Status Page](Status-Page) -- authentication and dashboard details
- [Remote Access](Remote-Access) -- Caddy, DuckDNS, and DNS override
- [Maintenance](Maintenance) -- cron jobs and automated scripts
