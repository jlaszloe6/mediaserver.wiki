# Status Page

A lightweight dashboard showing the real-time state of all media server services. Accessible remotely via magic link authentication — no passwords to remember.

## Access

| URL | Purpose |
|-----|---------|
| `https://freya-status.duckdns.org` | Remote access (HTTPS) |
| `http://localhost:8080` | Local access |

## Authentication

The status page uses **magic link** authentication:

1. Visit the login page and enter your email
2. Check your inbox for a login link (valid for 15 minutes, single-use)
3. Click the link — you're logged in for 30 days

Only emails in the `STATUSPAGE_ALLOWED_EMAILS` allowlist can log in. Login attempts are rate-limited (3 per 10 minutes per email).

## Dashboard Sections

### Service Health
Green/red badges for each service: Plex, Sonarr, Radarr, Transmission, Prowlarr, Tautulli, Seerr, Uptime Kuma. Each is pinged with a 3-second timeout.

### Library Overview
Total movies, series, and episode counts pulled from Sonarr and Radarr. Shows the delta (added/removed) since your last login.

### Active Downloads
Table of current Transmission torrents with name, progress bar, download/upload speeds, ETA, and status.

### Recent Activity (24h)
Reverse-chronological timeline of Sonarr and Radarr history events (grabbed, downloaded, imported, deleted).

### Since Last Login
Diff of what was added or removed from the library since the last time you logged in. Each user gets their own snapshot history.

### Trakt Sync Status
Last 30 lines from the hourly `trakt-sync.sh` log file.

## How It Works

- **Flask + SQLite** single-container app running on the host network
- All API calls happen in parallel (ThreadPoolExecutor, 3s timeout each)
- Library snapshots are saved per user on each login (last 10 kept)
- Session cookies: httponly, secure, samesite
- CSRF protection on all forms
- Login tokens are SHA-256 hashed in the database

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
    - BASE_URL=https://freya-status.duckdns.org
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
    - TRAKT_LOG=/logs/trakt-sync.log
  volumes:
    - ./config/statuspage:/app/data
    - /tmp/trakt-sync.log:/logs/trakt-sync.log:ro
  restart: unless-stopped
```

Host network is required to reach all services on localhost (Plex, Sonarr, Radarr, Tautulli, etc. — some run on host network, and bridge-to-host is blocked by firewall).

## Caddy Reverse Proxy

The status page is added to the Caddyfile alongside the existing Plex and Seerr entries:

```caddyfile
freya-status.duckdns.org {
    tls {
        dns duckdns {env.DUCKDNS_TOKEN}
    }
    reverse_proxy localhost:8080
}
```

Add `freya-status` to `DUCKDNS_SUBDOMAINS` in `.env` and restart DuckDNS.

## Data Storage

SQLite database at `./config/statuspage/statuspage.db` with three tables:
- **users** — email, last login timestamp
- **login_tokens** — hashed tokens with expiry and used flag
- **snapshots** — per-user library state (last 10 per user)
