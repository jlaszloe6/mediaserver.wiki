# Maintenance

## Cron Jobs

Five cron jobs run on the host:

| Schedule | Command | Description |
|----------|---------|-------------|
| `0 3 * * *` | `docker exec prunarr prunarr movies remove --watched --days-watched 30 --force` | Delete movies watched 30+ days ago |
| `15 3 * * *` | `docker exec prunarr prunarr series remove --watched --days-watched 30 --force` | Delete TV series watched 30+ days ago |
| `0 * * * *` | `scripts/trakt-sync.sh` | Hourly Trakt force-refresh + cleanup + reverse-sync to Trakt |
| `*/30 * * * *` | `scripts/plex-cleanup.sh` | Detect items deleted from Plex and remove from Sonarr/Radarr |
| `*/30 * * * *` | `scripts/queue-cleanup.sh` | Auto-fix stuck imports, reject suspicious files, email alerts |

### Install Cron Jobs

```bash
crontab -e
```

Add:
```
# Prunarr - clean up watched media (30 days after watched)
0 3 * * * docker exec prunarr prunarr movies remove --watched --days-watched 30 --force >> /tmp/prunarr-movies.log 2>&1
15 3 * * * docker exec prunarr prunarr series remove --watched --days-watched 30 --force >> /tmp/prunarr-series.log 2>&1

# Trakt watchlist sync - force-refresh + cleanup + reverse-sync to Trakt
0 * * * * $HOME/mediaserver/scripts/trakt-sync.sh >> /tmp/trakt-sync.log 2>&1

# Plex deletion cleanup - detect items deleted from Plex and remove from Sonarr/Radarr
*/30 * * * * $HOME/mediaserver/scripts/plex-cleanup.sh >> /tmp/plex-cleanup.log 2>&1

# Queue cleanup - auto-fix stuck imports, reject suspicious files, email alerts
*/30 * * * * $HOME/mediaserver/scripts/queue-cleanup.sh >> /tmp/queue-cleanup.log 2>&1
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

If using network storage, a systemd drop-in ensures Docker waits for the mount before starting containers. See the repo for details.

## Dry-Run Mode

All three scripts support `--dry-run` to preview what would happen without making changes:

```bash
./scripts/trakt-sync.sh --dry-run
./scripts/plex-cleanup.sh --dry-run
./scripts/queue-cleanup.sh --dry-run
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
