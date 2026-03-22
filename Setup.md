## Before You Start

You'll need to create a few free accounts and gather some credentials before setup.

### Accounts

| Service | Sign up | What you need |
|---------|---------|---------------|
| [Plex](https://plex.tv) | Required | Account + [Plex token](https://support.plex.tv/articles/204059436-finding-an-authentication-token-x-plex-token/) |
| [Trakt.tv](https://trakt.tv) | Required | Account (one per user) |
| [DuckDNS](https://www.duckdns.org) | Optional | Token + subdomains (only needed for remote access) |
| [Brevo](https://www.brevo.com) | Optional | SMTP credentials (only needed for email notifications and guest onboarding) |
| [Cloudflare](https://dash.cloudflare.com) | Optional | Turnstile site key + secret (captcha for login and onboarding) |
| [MaxMind](https://www.maxmind.com/en/geolite2/signup) | Optional | GeoLite2 account (GeoIP country filtering in Caddy) |

### Brevo SMTP (for email notifications)

1. Create a free account at [brevo.com](https://www.brevo.com)
2. Go to **Senders, Domains & Dedicated IPs** → add and verify a sender email address
3. Go to **Settings → SMTP & API → SMTP** → copy your SMTP login and master password

### DuckDNS (for remote access)

1. Sign in at [duckdns.org](https://www.duckdns.org) with Google/GitHub/etc.
2. Register your subdomains (e.g. `myserver-plex`, `myserver-seerr`, `myserver-status`)
3. Copy your token from the top of the page

### Hardware & Software

See [[Requirements]] for detailed specs. Minimum:
- Docker and Docker Compose installed
- 4 GB RAM, 2 CPU cores
- A storage mount for media (local disk or NFS). The path is configured via `MEDIA_ROOT` in `.env` (default: `/mnt/mediaserver`). It must contain this structure:
  ```
  $MEDIA_ROOT/
  ├── media/
  │   ├── tv/
  │   └── movies/
  ├── torrents/
  │   └── complete/
  └── watch/
  ```

## Server Provisioning

On a fresh Ubuntu 24.04 install, run the server setup script to configure the system (mediaserver user, NFS, firewall, sysctl, PAM, systemd):

```bash
sudo SERVER_IP=192.168.1.x NAS_IP=192.168.1.x NAS_EXPORT=/volume1/... ADMIN_USER=yourusername ./scripts/server-setup.sh
```

This creates a dedicated `mediaserver` system user that owns the runtime at `/opt/mediaserver`. See [[Backup]] for restoring from a previous backup.

## Quick Start

1. Clone the repo to the runtime directory:
   ```bash
   sudo -u mediaserver git clone git@github.com:jlaszloe6/mediaserver.git /opt/mediaserver
   cd /opt/mediaserver
   ```

2. Create a `.env` file:
   ```bash
   cp .env.example .env
   ```
   Fill in `PLEX_TOKEN` (see [Finding your Plex token](https://support.plex.tv/articles/204059436-finding-an-authentication-token-x-plex-token/)), DuckDNS credentials, Trakt client IDs (if using Trakt — see [[Trakt Integration]]), and set `PUID`/`PGID` to the mediaserver user's UID/GID (`id mediaserver`). The remaining API keys are auto-populated by the init script.

3. Start the stack:
   ```bash
   sudo -u mediaserver docker compose up -d
   ```

4. **Plex** (http://localhost:32400/web) — Sign in and add libraries (`/tv` and `/movies`). This must be done manually via the browser.

5. Run the automated setup script:
   ```bash
   ./scripts/init-setup.sh
   ```
   This configures:
   - **Quality profiles** — Custom formats (Hungarian+Original +150, English SRT Subs +100, Hungarian Only -50, 4K -200) and "HD-1080p Max" profile
   - **Prowlarr** — Indexers (1337x, EZTV, YTS, TPB, LimeTorrents, Knaben), FlareSolverr proxy, Sonarr/Radarr application sync
   - **Sonarr** — Root folder `/data/media/tv`, Transmission download client, Plex notification
   - **Radarr** — Root folder `/data/media/movies`, Transmission download client, Plex notification
   - **Transmission** — Seed ratio limit (2.0) and idle limit (30 min), speed limits from `TRANSMISSION_*` env vars (upload 50 KB/s by default, download unlimited)
   - **Tautulli** — Plex server connection

6. Set up Trakt watchlist integration (interactive):
   ```bash
   ./scripts/init-setup.sh --trakt
   ```
   This walks you through the Trakt device code authorization flow for each user and creates import lists in Sonarr and Radarr.

7. **Seerr** (http://localhost:5055) — Complete the first-run setup wizard (sign in with Plex, connect Sonarr/Radarr). This must be done manually.

8. The cron container starts automatically with the stack (`restart: unless-stopped`). It runs all scheduled scripts — no host crontab needed. See [[Maintenance]] for details.

9. **Uptime Kuma** (http://localhost:3001) — Set up admin credentials on first launch, then configure SMTP for email alerts in the Uptime Kuma web UI. See [[Monitoring]].

10. **Status Page** (http://localhost:8080) — Configure `STATUSPAGE_SECRET_KEY` and `STATUSPAGE_ALLOWED_EMAILS` in `.env`. See [[Status Page]].

The init script is idempotent — you can re-run it safely. Use `--dry-run` to preview changes without applying them.

## Guest Pipeline

After the main stack is running, you can optionally set up a guest pipeline with separate Sonarr/Radarr instances and isolated media directories. See [[Guest System]] for full details.

Quick version:

```bash
# Create guest media directories
mkdir -p $MEDIA_ROOT/media/guest-tv $MEDIA_ROOT/media/guest-movies

# Start guest services
docker compose up -d sonarr-guest radarr-guest prunarr-guest

# Configure guest instances (root folders, download client, Prowlarr sync)
./scripts/init-setup.sh --guest
```

Then create **Guest TV** and **Guest Movies** libraries in Plex. Guest cron jobs run inside the `cron` container automatically. Guests self-onboard at `/onboard` (see [[Guest System]]).

## Networking

Services that need direct access to Plex use **host networking**:
- Plex, Tautulli, Seerr, Prunarr, Caddy

All other services use Docker's default bridge network and communicate via container names (e.g., `transmission:9091`, `prowlarr:9696`).

Admin ports (Sonarr, Radarr, Prowlarr, Transmission, FlareSolverr) are bound to `127.0.0.1` and not accessible from the LAN. Use SSH tunneling to access them remotely.

## Volume Mappings

| Service | Host Path | Container Path |
|---------|-----------|----------------|
| Sonarr/Radarr | `$MEDIA_ROOT` | `/data` |
| Transmission | `$MEDIA_ROOT/torrents` | `/downloads` |
| Plex | `$MEDIA_ROOT/media/tv` | `/tv` |
| Plex | `$MEDIA_ROOT/media/movies` | `/movies` |
