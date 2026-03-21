What to back up, what can be rebuilt, and how to restore.

## What to Back Up

### Critical (cannot be rebuilt)

| Path | Contains | Loss impact |
|------|----------|-------------|
| `.env` | All secrets, API keys, tokens | Total system rebuild required |
| `./config/plex` | Library database, metadata, settings | Lose all library organization, watch history, user accounts |
| `./config/sonarr` | TV show database, import history, quality profiles | Lose all monitored series and download history |
| `./config/radarr` | Movie database, import history, quality profiles | Lose all monitored movies and download history |
| `./config/sonarr-guest` | Guest TV pipeline state | Lose guest import lists and monitoring |
| `./config/radarr-guest` | Guest movie pipeline state | Lose guest import lists and monitoring |
| `./config/statuspage` | SQLite DB (users, guests, sessions, snapshots) | Lose all guest accounts, onboarding state, login history |
| `./config/wg-easy` | WireGuard private keys and client configs | All VPN clients stop working — must recreate |
| `./config/caddy/data` | TLS certificates and ACME account | Must re-issue certificates (rate limit risk with Let's Encrypt) |
| `./config/tautulli` | Playback history and statistics | Lose all watch history (Prunarr needs this for cleanup decisions) |

### Nice to Have (loss is inconvenient but recoverable)

| Path | Contains | Recovery |
|------|----------|----------|
| `./config/prowlarr` | Indexer configs, sync settings | Re-add indexers manually (list in CLAUDE.md) |
| `./config/transmission` | Torrent state, active downloads | Active downloads restart from scratch |
| `./config/overseerr` | Seerr request history, user prefs | Users re-request, Plex auth re-links |
| `./config/uptime-kuma` | Monitoring history, alert configs | Reconfigure monitors manually |

### Not Needed (rebuildable or ephemeral)

| Path | Why |
|------|-----|
| `./config/caddy/config` | Auto-generated from Caddyfile |
| `./config/duckdns` | State file, recreated on start |
| `cron-state` volume | Cleanup state files, rebuilt on next run |
| `cron-logs` volume | Log files, not critical |

## Media Files

Media on NFS (`$MEDIA_ROOT`) is **not part of this backup strategy** — it's managed by the NAS. If the NAS has its own backup, media is covered. If not, media can be re-downloaded by Sonarr/Radarr from the existing monitored lists.

## Backup Strategy

### Minimum viable backup (weekly)

```bash
#!/bin/bash
# Backup critical configs
BACKUP_DIR="/path/to/backups/mediaserver-$(date +%Y%m%d)"
mkdir -p "$BACKUP_DIR"

# Stop services that use SQLite (prevents corruption)
docker compose stop statuspage tautulli

# Copy critical configs
for dir in plex sonarr radarr sonarr-guest radarr-guest statuspage wg-easy tautulli; do
    cp -a "./config/$dir" "$BACKUP_DIR/"
done
cp -a "./config/caddy/data" "$BACKUP_DIR/caddy-data"

# Restart stopped services
docker compose start statuspage tautulli

# Backup .env (encrypt it!)
gpg --symmetric --cipher-algo AES256 -o "$BACKUP_DIR/env.gpg" .env

echo "Backup complete: $BACKUP_DIR"
```

> **Important:** Stop SQLite-using services before copying their databases. Copying a SQLite file while it's being written can produce a corrupt backup.

### Quick status page DB backup (no downtime)

```bash
# SQLite online backup (safe while running)
docker exec statuspage python3 -c "
import sqlite3
src = sqlite3.connect('/app/data/statuspage.db')
dst = sqlite3.connect('/app/data/statuspage-backup.db')
src.backup(dst)
dst.close()
src.close()
"
cp ./config/statuspage/statuspage-backup.db /path/to/backups/
```

## Restore

### Full restore from backup

```bash
# 1. Stop everything
docker compose down

# 2. Restore configs
cp -a /path/to/backups/mediaserver-YYYYMMDD/* ./config/

# 3. Restore .env
gpg -d /path/to/backups/mediaserver-YYYYMMDD/env.gpg > .env

# 4. Restore Caddy data
mkdir -p ./config/caddy
mv ./config/caddy-data ./config/caddy/data

# 5. Start everything
docker compose up -d
```

### Restore single service

```bash
# Example: restore Sonarr only
docker compose stop sonarr
rm -rf ./config/sonarr
cp -a /path/to/backups/mediaserver-YYYYMMDD/sonarr ./config/
docker compose start sonarr
```

### After restore checklist

- [ ] All services healthy (check status page or `docker ps`)
- [ ] Plex libraries visible and playing
- [ ] Sonarr/Radarr import lists present
- [ ] Guest accounts still active (status page → Guests)
- [ ] VPN clients can connect
- [ ] Cron jobs running (`docker logs cron --tail 20`)

## Related pages
- [Setup](Setup) — initial installation
- [Maintenance](Maintenance) — cron jobs and automated cleanup
- [Architecture](Architecture) — system overview
