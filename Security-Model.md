The security model for this system. Honest about what's hardened and what assumes trust.

## Trust Model

This is a **homelab system for trusted users on a trusted network**. It is not designed to withstand adversarial attacks from its own users.

- **Owner**: full trust — admin access to all services and the status page
- **Guests**: semi-trusted — they requested access and were manually approved by an admin. They can add/watch/delete content within their quota, but cannot see or affect the owner's library
- **Internet**: untrusted — all external access goes through Caddy with GeoIP filtering and TLS

## Internet Exposure

Three services are reachable from the internet, all behind Caddy reverse proxy:

| Domain | Backend | Purpose |
|--------|---------|---------|
| `$CADDY_DOMAIN_PLEX` | localhost:32400 | Plex streaming |
| `$CADDY_DOMAIN_SEERR` | localhost:5055 | Media request UI |
| `$CADDY_DOMAIN_STATUS` | localhost:8080 | Status page + onboarding |

**Protections applied to all three:**
- TLS via Let's Encrypt (DNS-01 challenge, auto-renewal)
- GeoIP filter: only Hungarian IPs allowed (MaxMind GeoLite2-Country database, updated weekly)
- LAN IPs (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16, 127.0.0.0/8) pass through without GeoIP check
- Security headers: HSTS (1 year), X-Content-Type-Options, Referrer-Policy, Server header removed

**Not exposed:**
- Sonarr, Radarr, Prowlarr, Transmission, Tautulli, Uptime Kuma — only reachable from localhost or via VPN
- wg-easy web UI (port 51821) — localhost only
- WireGuard VPN itself (port 51820/UDP) — exposed for VPN clients, but this is by design

## Authentication

### Status Page
- **Magic link**: email → 15-minute token (SHA-256 hashed in DB, single-use) → 30-day session
- **Access control**: `ALLOWED_EMAILS` allowlist (owners) + `guests` table with `active=1` (guests)
- **Admin**: subset of `ALLOWED_EMAILS` defined in `ADMIN_EMAILS`
- **CSRF**: per-session token on all POST forms
- **Turnstile**: Cloudflare captcha on login and onboarding forms (optional, degrades gracefully if not configured)
- **Rate limiting**: 3 attempts per 10 minutes per email (in-memory, resets on restart)
- **Session cookies**: `Secure`, `HttpOnly`, `SameSite=Lax`

### Plex
- Plex's own account system (plex.tv OAuth)
- Library sharing controlled via plex.tv API (section-level access)

### Other Services
- Sonarr, Radarr, Prowlarr: API key auth (keys in `.env`, never exposed to internet)
- Transmission: RPC with session ID (localhost only)
- wg-easy: password auth (bcrypt hash in `WG_PASSWORD_HASH`)

## Guest Isolation

Guests are isolated through separation, not sandboxing:

- **Separate Sonarr/Radarr instances** (guest pipeline on different ports)
- **Separate Plex libraries** (Guest TV, Guest Movies — guests never see owner content)
- **Separate Trakt import lists** (per-guest OAuth tokens stored in guest Sonarr/Radarr)
- **Shared quota** enforced by `guest-quota.sh` (pauses guest torrents when over limit)
- **Per-guest VPN client** (auto-created, auto-deleted on removal)

**What a malicious guest could do:**
- Fill the guest quota with large downloads (mitigated by quota enforcement)
- Use their VPN client to access services on the LAN (mitigated by split tunnel — only server IP and VPN subnet)
- Request excessive content through Seerr (mitigated by manual approval if configured in Seerr)

**What they cannot do:**
- See or modify the owner's library
- Access admin routes (status page checks `ADMIN_EMAILS`)
- Create additional guest accounts (requires admin approval)
- Access services not routed through VPN DNAT rules

## Runtime Isolation

The stack runs as a dedicated `mediaserver` system user (no login shell, in docker group):

- **Runtime**: `/opt/mediaserver` (owned by `mediaserver`, group-writable with setgid)
- **Containers**: PUID/PGID set via `.env` to match the `mediaserver` user's UID/GID
- **GitHub Actions runner**: systemd service running as `mediaserver`
- **Admin access**: developer user is in the `mediaserver` group for interactive management
- **SSH deploy keys**: stored in `/opt/mediaserver/.ssh/`, included in daily backup
- **`.ssh/`** added to `.gitignore` to prevent accidental commits

## Secrets Management

All secrets live in `.env` (gitignored, never committed):

| Category | Variables |
|----------|-----------|
| API keys | `SONARR_API_KEY`, `RADARR_API_KEY`, `PROWLARR_API_KEY`, `TAUTULLI_API_KEY`, `PLEX_TOKEN` |
| Guest keys | `SONARR_GUEST_API_KEY`, `RADARR_GUEST_API_KEY` |
| Trakt | `SONARR_TRAKT_CLIENT_ID`, `RADARR_TRAKT_CLIENT_ID` |
| SMTP | `SMTP_SERVER`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_FROM` |
| Turnstile | `TURNSTILE_SITE_KEY`, `TURNSTILE_SECRET_KEY` |
| VPN | `WG_PASSWORD`, `WG_PASSWORD_HASH` |
| DNS | `DUCKDNS_TOKEN`, `MAXMIND_ACCOUNT_ID`, `MAXMIND_LICENSE_KEY` |
| Status page | `STATUSPAGE_SECRET_KEY` |

Scripts load secrets via `source .env` (not grep+cut). Docker services receive them via `${VAR}` interpolation in docker-compose.yml.

## Known Limitations

- **Rate limiting is in-memory**: resets on app restart. Acceptable for homelab, not suitable for high-traffic deployment.
- **No IP-based blocking**: rate limiting tracks by email only. An attacker could enumerate emails (but responses are constant — "if registered, link sent").
- **Docker socket exposure**: the cron container has `/var/run/docker.sock` mounted (needed for `docker exec` into Prunarr). This gives it root-equivalent access to the host. Acceptable because the cron container runs trusted code only.
- **PAM SSH agent auth**: passwordless sudo for SSH key-authenticated sessions via `pam_ssh_agent_auth`. Password-based or TTY logins still require sudo password.
- **GeoIP is not foolproof**: VPN users from other countries can appear as Hungarian. This is a convenience filter, not a security boundary.
- **Guest tokens are URL-based**: anyone with the onboarding URL can complete setup. Tokens expire after 7 days and are single-use per guest email.

## Related pages
- [Status Page](Status-Page) — authentication and dashboard details
- [Guest System](Guest-System) — onboarding flow and guest management
- [VPN](VPN) — WireGuard setup and split tunnel configuration
- [Remote Access](Remote-Access) — Caddy, DuckDNS, and DNS override
