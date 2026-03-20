# Maintenance

## Cron Jobs

Five cron jobs run on the host:

| Command | Description |
|---------|-------------|
| `docker exec prunarr prunarr movies remove --watched --days-watched 30 --force` | Delete movies watched 30+ days ago (daily) |
| `docker exec prunarr prunarr series remove --watched --days-watched 30 --force` | Delete TV series watched 30+ days ago (daily) |
| `scripts/trakt-sync.sh` | Trakt force-refresh + cleanup + reverse-sync (hourly) |
| `scripts/plex-cleanup.sh` | Detect items deleted from Plex and remove from Sonarr/Radarr (periodic) |
| `scripts/queue-cleanup.sh` | Auto-fix stuck imports, reject suspicious files, email alerts (periodic) |

### Install Cron Jobs

```bash
crontab -e
```

Add entries for each script with appropriate schedules (daily for Prunarr, hourly for Trakt sync, periodic for cleanup scripts). Redirect output to log files for debugging. Example format:

```
# Prunarr - clean up watched media (30 days after watched)
<schedule> docker exec prunarr prunarr movies remove --watched --days-watched 30 --force >> /path/to/prunarr-movies.log 2>&1
<schedule> docker exec prunarr prunarr series remove --watched --days-watched 30 --force >> /path/to/prunarr-series.log 2>&1

# Trakt watchlist sync
<schedule> /path/to/mediaserver/scripts/trakt-sync.sh >> /path/to/trakt-sync.log 2>&1

# Plex deletion cleanup
<schedule> /path/to/mediaserver/scripts/plex-cleanup.sh >> /path/to/plex-cleanup.log 2>&1

# Queue cleanup
<schedule> /path/to/mediaserver/scripts/queue-cleanup.sh >> /path/to/queue-cleanup.log 2>&1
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

Media files are on network storage, so filesystem events (inotify) don't work. Sonarr/Radarr also can't notify Plex directly because they run on the bridge network.

Instead, Plex is configured to scan its libraries periodically:

| Setting | Value | Description |
|---------|-------|-------------|
| `ScheduledLibraryUpdatesEnabled` | `1` | Periodic scan enabled |
| `ScheduledLibraryUpdateInterval` | `900` | Scan every 15 minutes |
| `FSEventLibraryPartialScanEnabled` | `1` | Only scan changed folders |
| `ScannerLowPriority` | `1` | Don't impact playback performance |

After a download completes, it may take up to 15 minutes for the new content to appear in Plex.

## Boot Order

Everything starts automatically on reboot:

| Component | Mechanism |
|-----------|-----------|
| Storage mount (`$MEDIA_ROOT`) | `/etc/fstab` with `auto,_netdev` (if NFS) |
| Docker service | `systemctl enable docker` |
| All containers | `restart: unless-stopped` in compose |
| Cron jobs | `cron` service enabled by default |

If using network storage, a systemd drop-in ensures Docker waits for the mount before starting containers.

## Dry-Run Mode

All four scripts support `--dry-run` to preview what would happen without making changes:

```bash
./scripts/trakt-sync.sh --dry-run
./scripts/plex-cleanup.sh --dry-run
./scripts/queue-cleanup.sh --dry-run
./scripts/transmission-cleanup.sh --dry-run
```

## Healthchecks

Six services have Docker healthchecks configured. Check their status with:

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
