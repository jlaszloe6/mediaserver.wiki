## Cron Container

All scheduled scripts and cron jobs run inside the `cron` Docker container (Alpine-based). There is **zero host footprint** — no host crontab entries needed. Logs are stored in the `cron-logs` Docker volume.

| Schedule | Command | Description |
|----------|---------|-------------|
| `0 * * * *` | `trakt-sync.sh` | Trakt force-refresh + cleanup + reverse-sync |
| `*/30 * * * *` | `plex-cleanup.sh` | Detect items deleted from Plex and remove from Sonarr/Radarr |
| `*/30 * * * *` | `queue-cleanup.sh` | Auto-fix stuck imports, reject suspicious files, email alerts |
| `*/15 * * * *` | `guest-quota.sh` | Enforce guest quota (`GUEST_QUOTA_GB`, default: 100 GB) |
| `*/15 * * * *` | `guest-notify.sh` | Email guests when new content is imported |
| `30 2 * * *` | `backup.sh` | Config backup to NAS |
| `0 3 * * *` | `docker exec prunarr prunarr movies remove ...` | Delete movies watched 30+ days ago |
| `15 3 * * *` | `docker exec prunarr prunarr series remove ...` | Delete TV series watched 30+ days ago |
| `0 4 * * *` | `docker exec prunarr-guest prunarr movies remove ...` | Guest movie cleanup |
| `15 4 * * *` | `docker exec prunarr-guest prunarr series remove ...` | Guest TV cleanup |

> `transmission-cleanup.sh` is not a standalone cron entry — it runs automatically at the end of `trakt-sync.sh` and `plex-cleanup.sh`.

> The cron container requires Docker socket access (`/var/run/docker.sock`) to run `docker exec` commands against Prunarr and Prunarr-Guest.

### Starting the Cron Container

```bash
docker compose up -d cron
```

The cron container starts automatically with the rest of the stack (`restart: unless-stopped`). All schedules are baked into the container image — no manual crontab editing required.

### Viewing Cron Logs

```bash
docker logs cron --tail 50
# Or inspect the cron-logs volume directly
docker exec cron ls /logs/
```

## Transmission Speed Limits

Speed limits are configured via `.env` and passed to Transmission at container start:

| Variable | Default | Description |
|----------|---------|-------------|
| `TRANSMISSION_DOWNLOAD_LIMIT_ENABLED` | `false` | Enable download speed limit |
| `TRANSMISSION_DOWNLOAD_LIMIT` | `0` | Download limit in KB/s |
| `TRANSMISSION_UPLOAD_LIMIT_ENABLED` | `true` | Enable upload speed limit |
| `TRANSMISSION_UPLOAD_LIMIT` | `50` | Upload limit in KB/s |

Upload is capped at 50 KB/s by default to protect bandwidth. Download is unlimited. After changing these values in `.env`, recreate the container:

```bash
docker compose up -d --force-recreate transmission
```

## Transmission Orphan Cleanup

When media is deleted from Sonarr/Radarr (by any cleanup flow), the torrent stays in Transmission because files persist via hardlinks. The `transmission-cleanup.sh` script detects these orphaned torrents and removes them — but **only after the seeding obligation is met**.

It runs automatically at the end of `trakt-sync.sh` and `plex-cleanup.sh`, so no separate cron entry is needed.

### How It Detects Orphans

1. Cross-references torrent hashes against Sonarr/Radarr download history
2. If the hash maps to a movie/series no longer in the library → orphan
3. Falls back to filesystem check (hardlink count) for torrents no longer in history

### When Torrents Are Removed

| Condition | Removed? |
|-----------|----------|
| `isFinished=true` (Transmission says done) | Yes |
| Upload ratio >= seed ratio limit | Yes |
| Stopped but ratio not met | **No** — respects private tracker hit-and-run obligations |
| Still actively seeding | **No** |
| Hash not found in any history | **No** — manual torrents are left alone |

### Manual Run

```bash
./scripts/transmission-cleanup.sh --dry-run   # preview
./scripts/transmission-cleanup.sh              # execute
```

## Prunarr

Prunarr is a CLI tool that runs inside a sleeping Docker container. It connects to Tautulli to check watch history and removes media from Sonarr/Radarr that was watched more than 30 days ago.

The container uses `entrypoint: ["sh", "-c", "while true; do sleep 86400; done"]` to stay alive so `docker exec` works from cron.

### Manual Run

```bash
# Dry run (see what would be deleted)
docker exec prunarr prunarr movies remove --watched --days-watched 30

# Force delete
docker exec prunarr prunarr movies remove --watched --days-watched 30 --force
```

## Plex Library Scanning

Media files are on network storage, so filesystem events (inotify) don't work. However, Sonarr/Radarr (all 4 instances) have **Plex notifications** configured — they trigger a library scan immediately after importing a download.

As a fallback, Plex also scans periodically:

| Setting | Value | Description |
|---------|-------|-------------|
| `ScheduledLibraryUpdatesEnabled` | `1` | Periodic scan enabled |
| `ScheduledLibraryUpdateInterval` | `900` | Scan every 15 minutes |
| `FSEventLibraryPartialScanEnabled` | `1` | Only scan changed folders |
| `ScannerLowPriority` | `1` | Don't impact playback performance |

New content typically appears in Plex within seconds of import (via notification). The 15-minute periodic scan is a safety net.

## Boot Order

Everything starts automatically on reboot:

| Component | Mechanism |
|-----------|-----------|
| Storage mount (`$MEDIA_ROOT`) | `/etc/fstab` with `auto,_netdev` (if NFS) |
| Docker service | `systemctl enable docker` |
| All containers (including cron) | `restart: unless-stopped` in compose |
| GitHub Actions runner | `systemctl enable` (runs as `mediaserver` user) |

If using network storage, a systemd drop-in ensures Docker waits for the mount before starting containers.

Verify everything recovered with `./scripts/reboot-test.sh` (checks NFS, containers, endpoints, DBs, cron, TLS, backups).

## Dry-Run Mode

All scripts support `--dry-run` to preview what would happen without making changes. Run them inside the cron container:

```bash
docker exec cron /scripts/trakt-sync.sh --dry-run
docker exec cron /scripts/plex-cleanup.sh --dry-run
docker exec cron /scripts/queue-cleanup.sh --dry-run
docker exec cron /scripts/transmission-cleanup.sh --dry-run
```

## Healthchecks

The following services have Docker healthchecks: Plex, Transmission, Sonarr, Radarr, Prowlarr, Tautulli, Uptime Kuma, Status Page, wg-easy, Sonarr-Guest, Radarr-Guest, and dnsmasq. Check their status with:

```bash
docker ps --format 'table {{.Names}}\t{{.Status}}'
```

Healthy containers show `(healthy)` in the status column. If a container shows `(unhealthy)`, check its logs.

## Updating Services

All Docker images are pinned to specific sha256 digests to prevent unexpected upgrades. To update:

```bash
# 1. Pull latest images
docker compose pull

# 2. Review what changed (optional)
docker images --digests

# 3. Deploy
docker compose up -d
```

After updating, update the sha256 digests in `docker-compose.yml` to pin the new versions.

## Checking Logs

```bash
docker logs sonarr --tail 50
docker logs radarr --tail 50
docker logs transmission --tail 50
docker logs seerr --tail 50
```

## Security

### Network Exposure

Admin UIs (Sonarr, Radarr, Prowlarr, Transmission, FlareSolverr) are bound to `127.0.0.1` — they are not accessible from other devices on your LAN. Access them from the server itself or via SSH tunnel.

### .env File

The `.env` file contains API keys and secrets. It should be readable only by the owner:

```bash
chmod 600 .env
```

### Caddy Security Headers

The reverse proxy adds security headers to all responses:
- `Strict-Transport-Security` — forces HTTPS
- `X-Content-Type-Options: nosniff` — prevents MIME sniffing
- `Referrer-Policy` — limits referrer information
- `Server` header removed
