A lightweight dashboard showing the real-time state of all media server services. Accessible remotely via magic link authentication — no passwords to remember.

## Access

| URL | Purpose |
|-----|---------|
| `https://mystatus.duckdns.org` | Remote access (HTTPS) |
| `http://localhost:8080` | Local access |

## Authentication

The status page uses **magic link** authentication:

1. Visit the login page and enter your email
2. Check your inbox for a login link (valid for 15 minutes, single-use)
3. Click the link — you're logged in for 30 days

Only emails in the `STATUSPAGE_ALLOWED_EMAILS` allowlist can log in. Login attempts are rate-limited.

## Dashboard Sections

### Service Health
Green/red badges for each service: Plex, Sonarr, Radarr, Transmission, Prowlarr, Tautulli, Seerr, Uptime Kuma. Each is pinged with a 3-second timeout.

### Library Overview
Total movies, series, and episode counts pulled from Sonarr and Radarr. Shows the delta (added/removed) since your last login.

### Active Downloads
Table of current Transmission torrents with name, progress bar, download/upload speeds, ETA, status, and **H&R column** (hit-and-run obligation indicator). Seeding torrents show **ratio** instead of a meaningless ETA.

### Recent Activity (24h)
Reverse-chronological timeline of Sonarr and Radarr history events with readable labels: Searching, Downloaded, Failed, Deleted, Renamed. Timestamps converted to local time (Europe/Budapest).

### Since Last Login
Diff of what was added or removed from the library since the last time you logged in. Each user gets their own snapshot history.

### Trakt Sync Status
Last 30 lines from the hourly `trakt-sync.sh` log file.

### Send Guide Button
The header contains a **Send Guide** button that emails the logged-in user a Quick Actions guide covering:
- How to add/remove movies and TV shows (Trakt watchlist, Seerr, Plex deletion)
- Watching tips (Plex apps, web, quality settings, subtitles)
- Remote access (VPN required, WireGuard setup reminder)
- Status page (magic link login, what's available)
- Auto-cleanup behavior (30-day rule, re-adding to watchlist)

This is useful for onboarding new users — they get a self-contained reference in their inbox.

### Guest View

Guest users see a filtered dashboard with:
- Guest library stats (Guest TV + Guest Movies only)
- Quota bar showing current usage vs. the configured `GUEST_QUOTA_GB` limit (default: 100 GB)
- Filtered active downloads (only guest-category torrents)

### Self-Service Onboarding (`/onboard`)

The `/onboard` endpoint provides self-service guest onboarding:
1. Guest visits the URL and fills in their name and email
2. Admin receives a notification and approves the request
3. Guest completes Trakt device authorization themselves
4. WireGuard client is auto-created
5. Plex libraries (Guest TV + Guest Movies) are auto-shared via the v1 API

See [[Guest System]] for the full guest pipeline architecture.

### Favicon

The dashboard includes a custom favicon for easy identification in browser tabs.

## How It Works

- **Flask + SQLite** single-container app running on the host network
- **Modular structure**: `app.py` (init) → `config.py`, `db.py`, `auth.py`, `services/*`, `routes/*`
- **Blueprints**: `auth_bp` (login/logout), `dashboard_bp` (main view), `admin_bp` (guest management), `onboard_bp` (self-service onboarding)
- All API calls happen in parallel with timeouts
- Library snapshots are saved per user on each login
- Session cookies: Secure, HttpOnly, SameSite=Lax
- CSRF protection on all forms
- Login tokens are hashed (SHA-256) before storage
- Onboarding tokens expire after `ONBOARD_TOKEN_TTL_DAYS` (default: 7 days), reset on admin approval
- Custom error pages (400, 403, 404, 500) matching the dark theme
- All emails use a shared dark template with logo, sender name "Freya Media Server"
- Favicon logo displayed on every page

## Environment Variables

| Variable | Description |
|----------|-------------|
| `STATUSPAGE_SECRET_KEY` | Flask session secret (generate with `python3 -c "import secrets; print(secrets.token_hex(32))"`) |
| `STATUSPAGE_ALLOWED_EMAILS` | Comma-separated list of allowed email addresses |
| `SONARR_API_KEY` | Sonarr API key |
| `RADARR_API_KEY` | Radarr API key |
| `PLEX_TOKEN` | Plex authentication token |
| `PROWLARR_API_KEY` | Prowlarr API key |
| `TAUTULLI_API_KEY` | Tautulli API key |
| `SMTP_SERVER` | SMTP server hostname |
| `SMTP_PORT` | SMTP port (587 for STARTTLS) |
| `SMTP_USER` | SMTP username |
| `SMTP_PASSWORD` | SMTP password |
| `SMTP_FROM` | Sender email address |
| `SONARR_TRAKT_CLIENT_ID` | Sonarr's Trakt OAuth client ID (for guest onboarding) |
| `RADARR_TRAKT_CLIENT_ID` | Radarr's Trakt OAuth client ID (for guest onboarding) |
| `TURNSTILE_SITE_KEY` | Cloudflare Turnstile site key (captcha on login and onboard) |
| `TURNSTILE_SECRET_KEY` | Cloudflare Turnstile secret key |

## Docker Setup

```yaml
statuspage:
  build:
    context: ./status-page
  container_name: statuspage
  network_mode: host
  environment:
    - SECRET_KEY=${STATUSPAGE_SECRET_KEY}
    - ALLOWED_EMAILS=${STATUSPAGE_ALLOWED_EMAILS}
    - BASE_URL=${STATUSPAGE_BASE_URL}
    - SONARR_API_KEY=${SONARR_API_KEY}
    - RADARR_API_KEY=${RADARR_API_KEY}
    - PLEX_TOKEN=${PLEX_TOKEN}
    - PROWLARR_API_KEY=${PROWLARR_API_KEY}
    - TAUTULLI_API_KEY=${TAUTULLI_API_KEY}
    - SMTP_SERVER=${SMTP_SERVER}
    - SMTP_PORT=${SMTP_PORT}
    - SMTP_USER=${SMTP_USER}
    - SMTP_PASSWORD=${SMTP_PASSWORD}
    - SMTP_FROM=${SMTP_FROM}
    - SONARR_GUEST_API_KEY=${SONARR_GUEST_API_KEY}
    - RADARR_GUEST_API_KEY=${RADARR_GUEST_API_KEY}
    - GUEST_QUOTA_GB=${GUEST_QUOTA_GB}
    - ADMIN_EMAILS=${ADMIN_EMAILS}
    - WG_PASSWORD=${WG_PASSWORD}
    - TURNSTILE_SITE_KEY=${TURNSTILE_SITE_KEY}
    - TURNSTILE_SECRET_KEY=${TURNSTILE_SECRET_KEY}
    - SONARR_TRAKT_CLIENT_ID=${SONARR_TRAKT_CLIENT_ID}
    - RADARR_TRAKT_CLIENT_ID=${RADARR_TRAKT_CLIENT_ID}
    - TRAKT_LOG=/logs/trakt-sync.log
  volumes:
    - ./config/statuspage:/app/data
    - cron-logs:/logs:ro
  restart: unless-stopped
```

Host network is required to reach all services on localhost (Plex, Sonarr, Radarr, Tautulli, etc. — some run on host network, and bridge-to-host is blocked by firewall).

## Caddy Reverse Proxy

The status page is added to the Caddyfile alongside the existing Plex and Seerr entries:

```caddyfile
{$CADDY_DOMAIN_STATUS} {
    tls {
        dns duckdns {env.DUCKDNS_TOKEN}
    }
    header {
        Strict-Transport-Security "max-age=31536000;"
        X-Content-Type-Options "nosniff"
        Referrer-Policy "no-referrer-when-downgrade"
        -Server
    }
    reverse_proxy localhost:8080 {
        header_up X-Real-IP {remote_host}
    }
}
```

Add your status page subdomain to `DUCKDNS_SUBDOMAINS` in `.env` and restart DuckDNS.

## Data Storage

SQLite database persisted at `./config/statuspage/`. Stores user sessions, single-use login tokens, guest accounts, onboarding state, and per-user library snapshots.

## Related pages
- [Architecture](Architecture) — system overview and control plane
- [Guest System](Guest-System) — onboarding flow and guest pipeline
- [Notifications](Notifications) — email notification sources and configuration
- [Security Model](Security-Model) — authentication and trust model
- [Backup](Backup) — status page DB backup strategy
