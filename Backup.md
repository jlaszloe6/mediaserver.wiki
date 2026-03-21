What to back up, what can be rebuilt, and how to restore.

## Automated Daily Backup

A daily backup runs at **2:30 AM** via `scripts/backup.sh` inside the cron container. Backups are stored on the NAS at `$BACKUP_DIR` (default: `$MEDIA_ROOT/backups`).

### What's included

| Item | Method |
|------|--------|
| All service configs (`./config/*`) | tar (Plex cache/metadata/logs excluded) |
| `.env` file | direct copy |
| SSH deploy keys (`.ssh/`) | direct copy |
| Sonarr, Radarr, Prowlarr, Tautulli SQLite DBs | `sqlite3 .backup` (fallback: file copy) |
| Statuspage SQLite DB | `sqlite3 .backup` via cron container |
| Uptime Kuma SQLite DB | file copy |

### What's NOT included

| Item | Why | Recovery |
|------|-----|----------|
| Media files (`$MEDIA_ROOT/media/`) | Managed by NAS | Re-download via Trakt watchlists |
| Plex cache, metadata, logs | Large, regenerable | Plex rebuilds on library scan |
| System configs (UFW, sysctl, PAM, fstab) | Outside Docker | `scripts/server-setup.sh` recreates them |
| GitHub Actions runner registration | Requires fresh token | Re-register with `config.sh` |

### Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `BACKUP_DIR` | `$MEDIA_ROOT/backups` | Backup destination on NAS |
| `BACKUP_RETENTION_DAYS` | `14` | Days to keep old backups |

### Manual run

```bash
docker exec cron /scripts/backup.sh           # run now
docker exec cron /scripts/backup.sh --dry-run  # preview
```

## Restore

Use `scripts/restore.sh` on the **host** (not inside a container):

```bash
./scripts/restore.sh --list              # list available backups
./scripts/restore.sh                     # restore latest
./scripts/restore.sh backup-XXX.tar.gz   # restore specific backup
./scripts/restore.sh --dry-run           # preview without changes
./scripts/restore.sh --force             # overwrite existing .env
```

The restore script:
1. Stops all containers
2. Extracts configs to `./config/`
3. Restores `.env` (if missing)
4. Restores SSH deploy keys
5. Replaces SQLite databases with backup copies
6. Cleans stale WAL/SHM journal files
7. Starts all containers

## Full Disaster Recovery

If the server is completely lost (disk failure, etc.):

1. **Fresh Ubuntu install** → run `scripts/server-setup.sh` (from repo or manual)
2. **Clone repo** to `/opt/mediaserver`
3. **Mount NAS** → backup files are at `$MEDIA_ROOT/backups/`
4. **Run restore**: `./scripts/restore.sh`
5. **Claim Plex** → browser sign-in at `http://localhost:32400/web` (cannot be automated)
6. **Seerr wizard** → `http://localhost:5055` (connect to Plex, Sonarr, Radarr)
7. **Trakt re-auth** → `./scripts/init-setup.sh --trakt` (interactive device-code flow)
8. **Re-register GitHub Actions runner** (new token from GitHub)

## Post-Restore Checklist

- [ ] All services healthy (`docker ps` or status page)
- [ ] Plex libraries visible and playing
- [ ] Sonarr/Radarr import lists present
- [ ] Guest accounts still active (status page → Guests)
- [ ] VPN clients can connect
- [ ] Cron jobs running (`docker logs cron --tail 20`)
- [ ] Reboot test passes (`./scripts/reboot-test.sh`)

## Reboot Health Check

After any reboot, verify recovery with:

```bash
./scripts/reboot-test.sh              # waits 60s, then checks everything
./scripts/reboot-test.sh --wait 0     # skip wait (services already up)
```

Checks: NFS mount, Docker, all 19 containers, service endpoints, SQLite databases, cron jobs, TLS certs, DNS, backups.

## Related pages
- [Setup](Setup) — initial installation and server provisioning
- [Maintenance](Maintenance) — cron jobs and automated cleanup
- [Architecture](Architecture) — system overview
