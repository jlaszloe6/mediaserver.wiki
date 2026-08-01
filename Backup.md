What to back up, what can be rebuilt, and how to restore.

## Automated Daily Backup

A daily backup runs at **2:30 AM** via `scripts/backup.sh` inside the cron container. Backups are stored on the NAS at `$BACKUP_DIR` (default: `$MEDIA_ROOT/backups`).

### What is included

| Item | Method |
|------|--------|
| All service configs (`./config/*`) | tar (Jellyfin cache/metadata/logs excluded) |
| `.env` file | direct copy |
| SSH deploy keys (`.ssh/`) | direct copy |
| Sonarr, Radarr, Prowlarr SQLite DBs | `sqlite3 .backup` on mounted config volumes |
| Jellyfin SQLite DB | `sqlite3 .backup` on mounted config volume |
| Statuspage SQLite DB | `sqlite3 .backup` on mounted config volume |

SQLite snapshots are taken directly on the mounted config volumes -- no `docker exec` needed.

### Integrity: encrypt-then-MAC

The backup archive is encrypted with AES-256-CBC, which has no built-in integrity check on its own -- a tampered or corrupted ciphertext would otherwise decrypt silently to garbage (or, via CBC bit-flipping, attacker-influenced plaintext) with nothing catching it. `backup.sh` also writes a detached HMAC-SHA256 sidecar next to every backup (`backup-*.tar.gz.enc.hmac`), keyed by a subkey derived from `BACKUP_ENCRYPTION_KEY` (never the master key itself, and never placed on any process's command line, so it can't leak via `ps`/`/proc`).

`restore.sh` verifies this sidecar before decrypting and **refuses to proceed on a mismatch**. An encrypted backup with no sidecar at all (i.e. one made before this feature existed) is also refused by default -- pass `--allow-unverified` to explicitly restore one anyway. See [[Security Model]] for the full write-up.

> [!WARNING]
> **Store `BACKUP_ENCRYPTION_KEY` somewhere off-server too -- a password manager, a printed copy, anything outside this machine and this NAS.** The backup archive is encrypted with this key (see [[Security Model]]), but the *only* copy of the key lives in `.env`, which is itself copied into every backup. If the server is lost entirely (disk failure, fire, theft) and you don't have the key anywhere else, the NAS backup still exists but there is no way to decrypt it -- `restore.sh` reads `BACKUP_ENCRYPTION_KEY` from a *local* `.env` that, in that scenario, doesn't exist yet. Losing the server and the key together turns "we have backups" into "we have an encrypted file we can never open."

### What is NOT included

| Item | Why | Recovery |
|------|-----|----------|
| Media files (`$MEDIA_ROOT/media/`) | Managed by NAS | Re-download via Seerr requests |
| Jellyfin cache, metadata, logs | Large, regenerable | Jellyfin rebuilds on library scan |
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
./scripts/restore.sh --allow-unverified  # allow a backup with no .hmac sidecar (legacy backups only)
```

The restore script:
1. Verifies the HMAC sidecar, if present (refuses on a mismatch, or on a missing sidecar unless `--allow-unverified` is passed)
2. Decrypts, then sanity-checks the archive itself (valid tar.gz, `manifest.txt` present) before touching anything live
3. Stops all containers
4. Extracts configs to `./config/`
5. Restores `.env` (if missing)
6. Restores SSH deploy keys
7. Replaces SQLite databases with backup copies
8. Cleans stale WAL/SHM journal files
9. Starts all containers

## Full Disaster Recovery

If the server is completely lost (disk failure, etc.):

1. **Fresh Ubuntu 24.04 install** -> run `scripts/server-setup.sh` (from repo or manual)
2. **Clone repo** to `/opt/mediaserver`
3. **Mount NAS** -> backup files are at `$MEDIA_ROOT/backups/`
3a. **Create a minimal `.env` with just `BACKUP_ENCRYPTION_KEY`** set to your off-server copy of the key (see the warning above) -- a fresh clone only has `.env.example`, and `restore.sh` needs this value *before* it can decrypt the backup that contains the real `.env`.
4. **Run restore**: `./scripts/restore.sh`
5. **Jellyfin setup** -> browser at `http://<SERVER_IP>:8096` (not `localhost` -- Docker publishes this bound to `$SERVER_IP` specifically) (if DB was lost, re-run setup wizard)
6. **Seerr wizard** -> `http://<SERVER_IP>:5055` (connect to Sonarr, Radarr)
7. **Re-register GitHub Actions runner** (new token from GitHub)

## Post-Restore Checklist

- [ ] All 15 containers healthy (`docker ps` or status page)
- [ ] Jellyfin libraries visible and playing
- [ ] Seerr connected to Sonarr and Radarr
- [ ] Cron jobs running (`docker logs cron --tail 20`)
- [ ] Reboot test passes (`./scripts/reboot-test.sh`)

## Reboot Health Check

After any reboot, verify recovery with:

```bash
./scripts/reboot-test.sh              # waits 60s, then checks everything
./scripts/reboot-test.sh --wait 0     # skip wait (services already up)
```

Checks: NFS mount, Docker, all 15 containers, service endpoints, SQLite databases, cron jobs, TLS certs, backups.

## Related pages
- [Setup](Setup) -- initial installation and server provisioning
- [Maintenance](Maintenance) -- cron jobs and automated cleanup
- [Architecture](Architecture) -- system overview
