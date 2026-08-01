## Before You Start

You need a few free accounts and some credentials before setup.

### Accounts

| Service | Sign up | What you need |
|---------|---------|---------------|
| [DuckDNS](https://www.duckdns.org) | Required | Token + 5 subdomains |
| [MaxMind](https://www.maxmind.com/en/geolite2/signup) | Required | Account ID + license key (GeoIP filtering) |
| [Brevo](https://www.brevo.com) | Optional | SMTP credentials (email notifications) |
| [Cloudflare](https://dash.cloudflare.com) | Required for production* | Turnstile site key + secret (captcha for status page login) |

\* The status page fails closed without it: if `TURNSTILE_SECRET_KEY` isn't set, login is refused rather than silently skipping the captcha. Only skip this account if you explicitly set `REQUIRE_TURNSTILE=false` (e.g. local dev) -- see [Security Model](Security-Model).

### Brevo SMTP (for email notifications)

1. Create a free account at [brevo.com](https://www.brevo.com)
2. Go to **Senders, Domains & Dedicated IPs** and add/verify a sender email address
3. Go to **Settings -> SMTP & API -> SMTP** and copy your SMTP login and master password

### DuckDNS (for remote access)

1. Sign in at [duckdns.org](https://www.duckdns.org)
2. Register five subdomains, one per proxied service (e.g. `my-jellyfin`, `my-seerr`, `my-status`, `my-navidrome`, `my-audiobookshelf`) -- these map to `CADDY_DOMAIN_JELLYFIN`/`_SEERR`/`_STATUS`/`_NAVIDROME`/`_AUDIOBOOKSHELF` in `.env`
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
   Fill in DuckDNS credentials, MaxMind account details, and set `PUID`/`PGID` to the mediaserver user's UID/GID (`id mediaserver`).

   > [!NOTE]
   > **Only Prowlarr, Sonarr, and Radarr API keys are auto-*read*** -- `init-setup.sh` reads them directly out of each service's own `config.xml` on first boot and uses them for the rest of its own run. It can't write them back into this file itself, though: it runs inside the cron container, where `.env` is mounted read-only (deliberately, to limit what a compromised container could rewrite). If they're missing from `.env`, the script prints the actual values it found in a warning -- copy them in by hand, or run `scripts/env-set.sh` from the host. Every other key (`JELLYFIN_API_KEY`, `SEERR_API_KEY`, plus Bazarr/Lidarr/Audiobookshelf if you use them) has no equivalent auto-extraction at all and must be created and copied into `.env` by hand, at the points called out below.

3. Start the stack:
   ```bash
   sudo -u mediaserver docker compose up -d
   ```

4. **Jellyfin** (`http://<SERVER_IP>:8096` -- **not** `localhost`: Docker publishes this port bound to `$SERVER_IP` specifically, not `127.0.0.1`, so `localhost` won't resolve to it even from a browser on the server itself) -- Complete the setup wizard: create an admin account, add libraries (`/tv` for TV Shows and `/movies` for Movies), configure language and metadata settings. This must be done manually via the browser. Then go to **Dashboard -> API Keys -> +** to create a key, and set it as `JELLYFIN_API_KEY` with `./scripts/env-set.sh JELLYFIN_API_KEY=...` -- **not** a text editor. Most editors replace the file's inode on save, which the already-running `cron` container's bind mount won't pick up; `env-set.sh` edits `.env` in place specifically to avoid that (see [issue #85](https://github.com/jlaszloe6/mediaserver/issues/85)). `init-setup.sh` needs this in the next step to create the guest libraries (Guest Movies, Guest TV Shows).

5. **Seerr** (`http://<SERVER_IP>:5055` -- same reasoning, not `localhost`) -- Complete the first-run setup wizard *before* running `init-setup.sh`, so the sync step below has a configured instance to talk to. Connect Jellyfin as the media server and Sonarr/Radarr using their API keys and bridge network service names (`http://sonarr:8989`, `http://radarr:7878`). Set the Seerr API key from `config/overseerr/settings.json` -> `main.apiKey` the same way: `./scripts/env-set.sh SEERR_API_KEY=...`.

6. Run the automated setup script:
   ```bash
   docker exec cron /scripts/init-setup.sh
   ```
   It calls other containers by Docker service name (`sonarr:8989`, etc.), so it must run inside a container already on the `mediaserver` bridge network -- it will not resolve those hostnames if run directly on the host. This configures:
   - **Quality profiles** -- Custom formats (Hungarian+Original +150, English SRT Subs +100, Hungarian Only -50, 4K -200) and "HD-1080p Max" profile
   - **Prowlarr** -- Indexers (YTS, TPB, LimeTorrents, Knaben), Sonarr/Radarr application sync -- EZTV is no longer provisioned here (previously was); it and 1337x (added manually at some point) are both disabled in the live config, since both sit behind Cloudflare's bot challenge and need FlareSolverr, which this stack doesn't run -- see [[Troubleshooting]]
   - **Sonarr** -- Root folders `/data/media/tv` + `/data/media/tv-guests`, Transmission download client, Jellyfin notification
   - **Radarr** -- Root folders `/data/media/movies` + `/data/media/movies-guests`, Transmission download client, Jellyfin notification
   - **Transmission** -- Seed ratio limit (2.0), idle seeding limit disabled (per-indexer H&R seed times are used instead -- see [[Maintenance]]), speed limits from `TRANSMISSION_*` env vars (upload 50 KB/s by default, download unlimited)
   - **Jellyfin** -- Guest libraries (Guest Movies, Guest TV Shows) with media paths (requires `JELLYFIN_API_KEY` from step 4 -- skipped with a warning if it's not set yet)
   - **Seerr** -- Enables sync on all Radarr/Sonarr server configs (requires the Seerr instance from step 5 to already exist)

7. The cron container starts automatically with the stack (`restart: unless-stopped`). It runs all scheduled scripts -- no host crontab needed. See [[Maintenance]] for details.

8. **Status Page** -- Configure `STATUSPAGE_SECRET_KEY` and `STATUSPAGE_ALLOWED_EMAILS` in `.env`. See [[Status Page]].

The init script is idempotent -- you can re-run it safely (e.g. after filling in a key you skipped). Use `--dry-run` to preview changes without applying them.

`init-setup.sh` itself re-reads `.env` fresh on every run, so it already sees `JELLYFIN_API_KEY`/`SEERR_API_KEY` as soon as you add them -- no extra step needed for it. The status page container is different: it gets those same keys baked in at container start via `docker-compose`'s `environment:` block, so it needs an explicit recreate to pick up ones added to `.env` after it was already running:
```bash
docker compose up -d --force-recreate statuspage
```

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

Seven ports are published to the host: Caddy 443 (HTTPS, internet-facing), Jellyfin 8096, Lidarr 8686, Navidrome 4533, Audiobookshelf 13378, and Seerr 5055 (all LAN-only, bound to `$SERVER_IP`), and Transmission 51413 (TCP+UDP, internet-facing peer traffic).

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
| Ebook Pipeline | `$MEDIA_ROOT/watch-ebooks`, `$MEDIA_ROOT/torrents/complete/ebooks-incoming`, `$MEDIA_ROOT/media/ebooks` | `/mnt/mediaserver/watch-ebooks`, `/mnt/mediaserver/torrents/complete/ebooks-incoming`, `/mnt/mediaserver/media/ebooks` |
