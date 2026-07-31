## Before You Start

You need a few free accounts and some credentials before setup.

### Accounts

| Service | Sign up | What you need |
|---------|---------|---------------|
| [DuckDNS](https://www.duckdns.org) | Required | Token + 3 subdomains |
| [MaxMind](https://www.maxmind.com/en/geolite2/signup) | Required | Account ID + license key (GeoIP filtering) |
| [Brevo](https://www.brevo.com) | Optional | SMTP credentials (email notifications) |
| [Cloudflare](https://dash.cloudflare.com) | Optional | Turnstile site key + secret (captcha for status page login) |

### Brevo SMTP (for email notifications)

1. Create a free account at [brevo.com](https://www.brevo.com)
2. Go to **Senders, Domains & Dedicated IPs** and add/verify a sender email address
3. Go to **Settings -> SMTP & API -> SMTP** and copy your SMTP login and master password

### DuckDNS (for remote access)

1. Sign in at [duckdns.org](https://www.duckdns.org)
2. Register three subdomains (e.g. `my-mediaserver`, `my-seerr`, `my-status`)
3. Copy your token from the top of the page

### Hardware and Software

See [[Requirements]] for detailed specs. Minimum:
- Docker and Docker Compose installed
- 4 GB RAM, 2 CPU cores
- A storage mount for media (local disk or NFS). The path is configured via `MEDIA_ROOT` in `.env` (default: `/mnt/mediaserver`). It must contain this structure:
  ```
  $MEDIA_ROOT/
  ├── media/
  │   ├── tv/
  │   ├── movies/
  │   ├── tv-guests/
  │   ├── movies-guests/
  │   ├── music/
  │   ├── audiobooks/
  │   └── ebooks/
  ├── torrents/
  │   └── complete/
  ├── watch/
  └── watch-ebooks/
  ```
  The `tv-guests/` and `movies-guests/` directories are for guest library isolation (created by `init-setup.sh`). `watch/` is Transmission's own native watch-dir for general downloads; `watch-ebooks/` is a separate folder specifically for the automated ebook pipeline (see [[Architecture]]) -- the two must stay separate or they race each other.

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
   Fill in DuckDNS credentials, MaxMind account details, and set `PUID`/`PGID` to the mediaserver user's UID/GID (`id mediaserver`). The remaining API keys are auto-populated by the init script.

3. Start the stack:
   ```bash
   sudo -u mediaserver docker compose up -d
   ```

4. **Jellyfin** (http://localhost:8096) -- Complete the setup wizard: create an admin account, add libraries (`/tv` for TV Shows and `/movies` for Movies), configure language and metadata settings. This must be done manually via the browser. Guest libraries (Guest Movies, Guest TV Shows) are created automatically by `init-setup.sh`.

5. Run the automated setup script:
   ```bash
   ./scripts/init-setup.sh
   ```
   This configures:
   - **Quality profiles** -- Custom formats (Hungarian+Original +150, English SRT Subs +100, Hungarian Only -50, 4K -200) and "HD-1080p Max" profile
   - **Prowlarr** -- Indexers (EZTV, YTS, TPB, LimeTorrents, Knaben), Sonarr/Radarr application sync
   - **Sonarr** -- Root folders `/data/media/tv` + `/data/media/tv-guests`, Transmission download client, Jellyfin notification
   - **Radarr** -- Root folders `/data/media/movies` + `/data/media/movies-guests`, Transmission download client, Jellyfin notification
   - **Transmission** -- Seed ratio limit (2.0) and idle limit (30 min), speed limits from `TRANSMISSION_*` env vars (upload 50 KB/s by default, download unlimited)
   - **Jellyfin** -- Guest libraries (Guest Movies, Guest TV Shows) with media paths
   - **Seerr** -- Enables sync on all Radarr/Sonarr server configs

6. **Seerr** (http://localhost:5055) -- Complete the first-run setup wizard. Connect Jellyfin as the media server and Sonarr/Radarr using their API keys and bridge network service names (`http://sonarr:8989`, `http://radarr:7878`). Copy the Seerr API key from `config/overseerr/settings.json` -> `main.apiKey` into `.env` as `SEERR_API_KEY`. This must be done manually.

7. The cron container starts automatically with the stack (`restart: unless-stopped`). It runs all scheduled scripts -- no host crontab needed. See [[Maintenance]] for details.

8. **Status Page** -- Configure `STATUSPAGE_SECRET_KEY` and `STATUSPAGE_ALLOWED_EMAILS` in `.env`. See [[Status Page]].

The init script is idempotent -- you can re-run it safely. Use `--dry-run` to preview changes without applying them.

## Music, Audiobooks & Ebooks Setup

These are separate, lighter-weight pipelines from the movie/TV/init-setup.sh flow above -- see [[Architecture]] for the full flow diagrams.

1. `mkdir -p config/navidrome config/audiobookshelf/{config,metadata} && chown -R "$PUID:$PGID" config/navidrome config/audiobookshelf` -- **required**. Unlike the linuxserver images in this stack, Navidrome and Audiobookshelf run directly as the configured UID/GID with no ownership-fixing entrypoint; left to Docker's auto-create, these folders come up `root:root` and both containers crash-loop.
2. **Lidarr** (`:8686`) -- add `/data/media/music` as a root folder, wire up Transmission + Prowlarr the same way as Sonarr/Radarr.
3. **Navidrome** (`:4533`) -- auto-scans on startup, no manual setup needed beyond the folder ownership above.
4. **Audiobookshelf** (`:13378`) -- add an `/audiobooks` library and a separate `/ebooks` library (keep them separate: a single shared library gets double-scanned into duplicate items if you ever add a second folder pointing inside the first). Create an **active** API key (Settings -> Users -> API Keys -- the API defaults new keys to inactive) for `audiobook-import.sh` and `ebook-pipeline.sh`; the same key works for both.
5. Audiobooks have no Sonarr/Radarr-equivalent acquisition app (Readarr is discontinued) -- grab manually into Transmission, then run `./scripts/audiobook-import.sh`.
6. Ebooks are fully automated -- just drop a `.torrent` file into `$MEDIA_ROOT/watch-ebooks`. No manual acquisition step needed.

## Networking

All 15 services run on a custom Docker bridge network named `mediaserver`. Inter-container communication uses Docker service names (e.g., `sonarr:8989`, `transmission:9091`). There are no host-networked containers.

Only three ports are published to the host: Caddy 443 (HTTPS), Jellyfin 8096 (LAN), and Transmission 51413 (peers).

Admin UIs (Sonarr, Radarr, Prowlarr, Transmission) are not exposed outside the Docker network. Access them via SSH tunnel or `docker exec`.

## Volume Mappings

| Service | Host Path | Container Path |
|---------|-----------|----------------|
| Sonarr/Radarr | `$MEDIA_ROOT` | `/data` |
| Transmission | `$MEDIA_ROOT/torrents` | `/downloads` |
| Jellyfin | `$MEDIA_ROOT/media/tv` | `/tv` |
| Jellyfin | `$MEDIA_ROOT/media/movies` | `/movies` |
| Jellyfin | `$MEDIA_ROOT/media/tv-guests` | `/tv-guests` |
| Jellyfin | `$MEDIA_ROOT/media/movies-guests` | `/movies-guests` |
| Navidrome | `$MEDIA_ROOT/media/music` | `/music` |
| Audiobookshelf | `$MEDIA_ROOT/media/audiobooks`, `$MEDIA_ROOT/media/ebooks` | `/audiobooks`, `/ebooks` |
| Ebook Pipeline | `$MEDIA_ROOT` (whole root) | `/mnt/mediaserver` |
