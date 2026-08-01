A lightweight owner dashboard showing the real-time state of all media server services. Accessible remotely via magic link authentication -- no passwords to remember.

## Access

| URL | Purpose |
|-----|---------|
| `https://$CADDY_DOMAIN_STATUS` | Remote access (HTTPS via Caddy) |
| `http://statuspage:8080` | Internal access from another container on the `mediaserver` bridge network |

The statuspage container publishes no port to the host -- there's no `http://localhost:8080` or `http://<server-ip>:8080` reachable from outside the Docker network. All access goes through Caddy.

## Authentication

The status page uses **magic link** authentication:

1. Visit the login page and enter your email
2. Check your inbox for a login link (valid for 15 minutes, single-use)
3. Click the link -- you are logged in for 30 days

Emails in the `STATUSPAGE_ALLOWED_EMAILS` allowlist and DB-managed guests can log in. Login attempts are rate-limited.

## Dashboard Sections

### Service Health
Green/red badges for each service: Jellyfin, Sonarr, Radarr, Transmission, Prowlarr, Seerr. Each is pinged with a 3-second timeout.

### Library Overview
Total movies, series, and episode counts pulled from Sonarr and Radarr. Shows the delta (added/removed) since your last login.

### Active Downloads
Table of current Transmission torrents with name, progress bar, download/upload speeds, ETA, status, and **H&R column** (hit-and-run obligation indicator). Seeding torrents show **ratio** instead of a meaningless ETA.

### Recent Activity (24h)
Reverse-chronological timeline of Sonarr and Radarr history events with readable labels: Searching, Downloaded, Failed, Deleted, Renamed. Timestamps converted to local time (Europe/Budapest).

### Since Last Login
Diff of what was added or removed from the library since the last time you logged in. Per-user snapshot history.

### Guest Management (admin only)
The admin sees two additional sections at the bottom of the dashboard:

- **Invite Guest**: enter an email to create a Jellyfin account (restricted to guest libraries), import into Seerr (with override rule for guest root folders), and send a welcome email with credentials and user guide
- **Guest List**: table of invited guests with email, Jellyfin username, invite date, and a remove button

Guest removal deletes both the Jellyfin and Seerr accounts (not just status page access), and any already-open status page session for that guest is invalidated on its next request rather than staying valid until it expires. If either deletion fails (service down, bad API key), the guest record is kept rather than dropped -- the dashboard shows which system(s) still need manual cleanup, and removing again retries.

### Send Guide Button
The header contains a **Send Guide** button that emails the logged-in user a Quick Actions guide covering:
- How to add/remove movies and TV shows (Seerr requests, Jellyfin deletion)
- Watching tips (Jellyfin apps, web, quality settings, subtitles)
- Remote access (DuckDNS HTTPS URL)
- Status page (magic link login, what is available)
- Auto-cleanup behavior (30-day rule)

### Favicon
The dashboard includes a custom favicon for easy identification in browser tabs.

## How It Works

- **Flask + SQLite** single-container app on the `mediaserver` bridge network
- **Modular structure**: `app.py` (init) -> `config.py`, `db.py`, `auth.py`, `services/*`, `routes/*`
- **Blueprints**: `auth_bp` (login/logout), `dashboard_bp` (main view), `guests_bp` (invite/remove)
- All API calls happen in parallel with timeouts
- Library snapshots are saved per user on each login
- Session cookies: Secure, HttpOnly, SameSite=Lax
- CSRF protection on all forms
- Login tokens are hashed (SHA-256) before storage
- Custom error pages (400, 403, 404, 500) matching the dark theme
- All emails use a shared dark template with logo, sender name from `SERVER_NAME` env var
- Favicon logo displayed on every page

## Environment Variables

| Variable | Description |
|----------|-------------|
| `STATUSPAGE_SECRET_KEY` | Flask session secret (generate with `python3 -c "import secrets; print(secrets.token_hex(32))"`) |
| `STATUSPAGE_ALLOWED_EMAILS` | Comma-separated list of allowed email addresses |
| `ADMIN_EMAIL` | *Optional.* Admin email for guest management -- if unset, falls back to the first `STATUSPAGE_ALLOWED_EMAILS` entry, so most setups never need to set this explicitly |
| `SERVER_NAME` | Display name used in emails and UI (default "Media Server") |
| `JELLYFIN_API_KEY` | Jellyfin API key (for guest user creation) |
| `JELLYFIN_EXTERNAL_URL` | Public Jellyfin URL used in emails/links |
| `SEERR_API_KEY` | Seerr API key (from `config/overseerr/settings.json` -> `main.apiKey`) |
| `SONARR_API_KEY` | Sonarr API key |
| `RADARR_API_KEY` | Radarr API key |
| `PROWLARR_API_KEY` | Prowlarr API key |
| `SMTP_SERVER` | SMTP server hostname |
| `SMTP_PORT` | SMTP port (587 for STARTTLS) |
| `SMTP_USER` | SMTP username |
| `SMTP_PASSWORD` | SMTP password |
| `SMTP_FROM` | Sender email address |
| `TURNSTILE_SITE_KEY` | Cloudflare Turnstile site key |
| `TURNSTILE_SECRET_KEY` | Cloudflare Turnstile secret key |
| `REQUIRE_TURNSTILE` | Default `true` (fails closed) -- login is refused if Turnstile keys aren't configured. See [Security Model](Security-Model) |

## Docker Setup

```yaml
statuspage:
  build:
    context: ./status-page
  container_name: statuspage
  networks:
    - mediaserver
  # Official python:3.12-slim image has no PUID/PGID support; runs as
  # whatever `user:` is set to.
  user: "${PUID:-1000}:${PGID:-1000}"
  environment:
    - SECRET_KEY=${STATUSPAGE_SECRET_KEY}
    - ALLOWED_EMAILS=${STATUSPAGE_ALLOWED_EMAILS}
    - ADMIN_EMAIL=${ADMIN_EMAIL:-}
    - BASE_URL=${STATUSPAGE_BASE_URL}
    - SONARR_API_KEY=${SONARR_API_KEY}
    - RADARR_API_KEY=${RADARR_API_KEY}
    - JELLYFIN_API_KEY=${JELLYFIN_API_KEY}
    - JELLYFIN_EXTERNAL_URL=${JELLYFIN_EXTERNAL_URL}
    - PROWLARR_API_KEY=${PROWLARR_API_KEY}
    - SEERR_API_KEY=${SEERR_API_KEY}
    - SMTP_SERVER=${SMTP_SERVER}
    - SMTP_PORT=${SMTP_PORT}
    - SMTP_USER=${SMTP_USER}
    - SMTP_PASSWORD=${SMTP_PASSWORD}
    - SMTP_FROM=${SMTP_FROM}
    - TURNSTILE_SITE_KEY=${TURNSTILE_SITE_KEY}
    - TURNSTILE_SECRET_KEY=${TURNSTILE_SECRET_KEY}
    - REQUIRE_TURNSTILE=${REQUIRE_TURNSTILE:-true}
    - SERVER_NAME=${SERVER_NAME:-Media Server}
  volumes:
    - ./config/statuspage:/app/data
  restart: unless-stopped
  read_only: true
  tmpfs:
    - /tmp
```

No port is published -- statuspage is reachable only via Caddy or Docker service name (`statuspage:8080`). `ADMIN_EMAIL` is passed through even though it's optional (see table above) -- leave it unset in `.env` and it defaults to the first `STATUSPAGE_ALLOWED_EMAILS` entry; set it explicitly only if you want an admin different from that.

The status page communicates with Sonarr, Radarr, Prowlarr, Transmission, and Jellyfin via Docker service names on the bridge network.

## Data Storage

SQLite database persisted at `./config/statuspage/`. Stores user sessions, single-use login tokens, per-user library snapshots, and guest records.

## Related pages
- [Architecture](Architecture) -- system overview and control plane
- [Notifications](Notifications) -- email notification sources and configuration
- [Security Model](Security-Model) -- authentication and trust model
- [Backup](Backup) -- status page DB backup strategy
