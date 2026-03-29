How the system works end-to-end -- from a user requesting something in Seerr, to it appearing in Jellyfin, to it being cleaned up after watching.

## Media Lifecycle

```
                         ┌───────────────┐     ┌──────────┐     ┌──────────────┐
              Seerr ────►│ Sonarr/Radarr │────►│Prowlarr  │────►│  Indexers     │
              (UI)       │  (manages)    │     │(search)  │     │(EZTV,YTS...) │
                         └───────┬───────┘     └──────────┘     └──────────────┘
                                 │
                         ┌───────▼───────┐
                         │ Transmission  │
                         │ (download)    │
                         └───────┬───────┘
                                 │
                      ┌──────────▼──────────┐
                      │   NFS Media Store   │
                      │  /tv  /movies       │
                      │  /tv-guests         │
                      │  /movies-guests     │
                      └──────────┬──────────┘
                                 │
                         ┌───────▼───────┐
                         │   Jellyfin    │
                         │ (libraries)   │
                         └───────────────┘
```

## Cleanup Flows

Content leaves the system through two paths:

**1. Watched cleanup (automatic, daily at 3 AM)**
`jellyfin-watched-cleanup.sh` queries the Jellyfin watched API for content watched 30+ days ago and deletes it from Sonarr/Radarr. `transmission-cleanup.sh` then removes the orphaned torrent once seeding obligations are met.

**2. Jellyfin UI deletion (user-initiated, every 30 min)**
User deletes from Jellyfin. `jellyfin-cleanup.sh` detects the file is gone via state file diff. Triggers rescan in Sonarr/Radarr, confirms file missing, removes from Sonarr/Radarr, and adds import exclusion.

All cleanup paths end with `transmission-cleanup.sh`, which respects seeding obligations -- public trackers are removed immediately, private trackers (nCore) seed for 72 hours minimum.

## Control Plane

The status page is the central dashboard. It reads and displays but does not orchestrate.

```
Status Page (Flask, port 8080)
  ├── reads → Sonarr API (library stats, history)
  ├── reads → Radarr API (library stats, history)
  ├── reads → Transmission RPC (active downloads)
  ├── reads → Jellyfin API (identity/health)
  └── reads → Prowlarr API (health)
```

The cron container handles all automation -- it runs the scheduled scripts that do the actual work (cleanup, notifications).

## Networking

All 10 services run on a custom Docker bridge network named `mediaserver`: Jellyfin, Sonarr, Radarr, Prowlarr, Transmission, Seerr, Caddy, Cron, Status Page, DuckDNS. There are no host-networked containers.

Inter-container communication uses Docker service names (`sonarr`, `radarr`, `transmission`, `prowlarr`, `jellyfin`, `seerr`). Caddy reverse-proxies to service names on the bridge network, not localhost.

**Published ports** (only three):
| Port | Service | Exposure |
|------|---------|----------|
| 443/tcp | Caddy | WAN (HTTPS reverse proxy) |
| 8096/tcp | Jellyfin | LAN only (direct access) |
| 51413/tcp | Transmission | WAN (torrent peer connections) |

No Docker socket is mounted in any container.

## Storage

Media files live on NFS (NAS). Docker depends on `remote-fs.target` via a systemd drop-in to ensure the mount is available before containers start.

| Service | Host Path | Container Path |
|---------|-----------|----------------|
| Sonarr/Radarr | `$MEDIA_ROOT` | `/data` |
| Transmission | `$MEDIA_ROOT/torrents` | `/downloads` |
| Jellyfin | `$MEDIA_ROOT/media/tv` | `/tv` |
| Jellyfin | `$MEDIA_ROOT/media/movies` | `/movies` |
| Jellyfin | `$MEDIA_ROOT/media/tv-guests` | `/tv-guests` |
| Jellyfin | `$MEDIA_ROOT/media/movies-guests` | `/movies-guests` |

inotify does not work over NFS. Two mechanisms ensure Jellyfin stays up to date:

1. **Import-triggered scan** -- Sonarr/Radarr notify Jellyfin via the built-in Emby/Jellyfin notification on import, upgrade, rename, and file deletion. Content appears immediately.
2. **Periodic scan** -- `jellyfin-scan.sh` runs every minute via cron as a fallback for manually added files outside the Sonarr/Radarr pipeline.

## Related pages
- [Home](Home) -- service list and quick overview
- [Setup](Setup) -- installation steps
- [Maintenance](Maintenance) -- cron jobs and cleanup details
- [Security Model](Security-Model) -- network isolation and firewall
