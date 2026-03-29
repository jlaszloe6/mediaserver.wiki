## Cron Container

All scheduled scripts and cron jobs run inside the `cron` Docker container (Alpine-based). There is **zero host footprint** -- no host crontab entries needed. Logs are stored in the `cron-logs` Docker volume.

| Schedule | Command | Description |
|----------|---------|-------------|
| `*/30 * * * *` | `jellyfin-cleanup.sh` | Detect items deleted from Jellyfin and remove from Sonarr/Radarr |
| `*/30 * * * *` | `queue-cleanup.sh` | Auto-fix stuck imports, reject suspicious files, email alerts |
| `*/30 * * * *` | `pipeline-monitor.sh` | Pipeline health checks with email alerts |
| `* * * * *` | `jellyfin-scan.sh` | Trigger Jellyfin library scan (covers manual additions) |
| `30 2 * * *` | `backup.sh` | Config backup to NAS |
| `0 3 * * *` | `jellyfin-watched-cleanup.sh` | Delete movies and series watched 30+ days ago |
| `0 2 * * 0` | `geodb-update.sh` | Weekly GeoIP database refresh + Caddy reload |

> `transmission-cleanup.sh` is not a standalone cron entry -- it runs automatically at the end of `jellyfin-cleanup.sh`.

### Starting the Cron Container

```bash
docker compose up -d cron
```

The cron container starts automatically with the rest of the stack (`restart: unless-stopped`). All schedules are baked into the container image -- no manual crontab editing required.

### Viewing Cron Logs

```bash
docker logs cron --tail 50
# Or inspect the cron-logs volume directly
docker exec cron ls /logs/
```

## Script Descriptions

### jellyfin-cleanup.sh
Runs every 30 minutes. Detects items deleted via the Jellyfin UI using a state file diff. Triggers rescan in Sonarr/Radarr, confirms files are missing, removes items, and adds import exclusions to prevent re-download.

### jellyfin-watched-cleanup.sh
Runs daily at 3 AM. Queries the Jellyfin watched API for movies and series watched more than 30 days ago and deletes them from Sonarr/Radarr with files.

### queue-cleanup.sh
Runs every 30 minutes. Handles stuck imports (auto-imports when a single matching file exists), rejects suspicious files (.exe, .msi, etc.), blocklists bad releases, and triggers re-searches. Sends email alerts for items requiring manual intervention.

### transmission-cleanup.sh
Runs at the end of `jellyfin-cleanup.sh`. Cross-references torrent hashes against Sonarr/Radarr download history. Removes orphaned torrents after seeding obligations are met (public trackers: immediate; nCore: 72 hours minimum).

### backup.sh
Runs daily at 2:30 AM. Creates a compressed backup of all service configs and SQLite databases to the NAS. See [[Backup]] for details.

### jellyfin-scan.sh
Runs every minute. Triggers a Jellyfin library scan via the API. This is a lightweight call -- Jellyfin skips if nothing changed. Compensates for inotify not working over NFS, ensuring manually added media appears within 60 seconds.

### pipeline-monitor.sh
Runs every 30 minutes. Checks the health of the entire media pipeline and emails the admin if issues are found:

- **Prowlarr indexers disabled** -- detects when indexers (nCore, etc.) are auto-disabled due to failures
- **Stuck queue items** -- downloads at 0% for 2+ hours in Sonarr/Radarr
- **NFS mount health** -- checks media directories are accessible and responsive
- **Transmission connectivity** -- verifies the download client is reachable
- **Jellyfin library empty** -- detects potential NFS mount issues

Uses a state file hash to deduplicate alerts -- same issues won't trigger repeated emails. State clears automatically when all checks pass.

```bash
docker exec cron /scripts/pipeline-monitor.sh   # manual run
```

### geodb-update.sh
Runs weekly on Sunday at 2 AM. Downloads the latest MaxMind GeoLite2-Country database and reloads Caddy to pick up the new data.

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

When media is deleted from Sonarr/Radarr (by any cleanup flow), the torrent stays in Transmission because files persist via hardlinks. The `transmission-cleanup.sh` script detects these orphaned torrents and removes them -- but **only after the seeding obligation is met**.

### How It Detects Orphans

1. Cross-references torrent hashes against Sonarr/Radarr download history
2. If the hash maps to a movie/series no longer in the library -> orphan
3. Falls back to filesystem check (hardlink count) for torrents no longer in history

### When Torrents Are Removed

| Condition | Removed? |
|-----------|----------|
| `isFinished=true` (Transmission says done) | Yes |
| Upload ratio >= seed ratio limit | Yes |
| Stopped but ratio not met | **No** -- respects private tracker hit-and-run obligations |
| Still actively seeding | **No** |
| Hash not found in any history | **No** -- manual torrents are left alone |

### Manual Run

```bash
docker exec cron /scripts/transmission-cleanup.sh --dry-run   # preview
docker exec cron /scripts/transmission-cleanup.sh              # execute
```

## Boot Order

Everything starts automatically on reboot:

| Component | Mechanism |
|-----------|-----------|
| Storage mount (`$MEDIA_ROOT`) | `/etc/fstab` with `auto,_netdev` (NFS) |
| Docker service | `systemctl enable docker` |
| NFS dependency | systemd drop-in waits for `remote-fs.target` |
| All 10 containers (including cron) | `restart: unless-stopped` in compose |
| GitHub Actions runner | `systemctl enable` (runs as `mediaserver` user) |

Verify everything recovered with `./scripts/reboot-test.sh` (checks NFS, containers, endpoints, DBs, cron, TLS, backups).

## Dry-Run Mode

All scripts support `--dry-run` to preview what would happen without making changes:

```bash
docker exec cron /scripts/jellyfin-cleanup.sh --dry-run
docker exec cron /scripts/queue-cleanup.sh --dry-run
docker exec cron /scripts/transmission-cleanup.sh --dry-run
docker exec cron /scripts/jellyfin-watched-cleanup.sh --dry-run
```

## Healthchecks

The following services have Docker healthchecks: Jellyfin, Transmission, Sonarr, Radarr, Prowlarr, Seerr, and Status Page. Check their status with:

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
docker logs jellyfin --tail 50
```
