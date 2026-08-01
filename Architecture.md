How the system works end-to-end -- from a user requesting something in Seerr, to it appearing in Jellyfin, to it being cleaned up after watching.

## Media Lifecycle

```
                         ┌───────────────┐     ┌──────────┐     ┌──────────────┐
              Seerr ────►│ Sonarr/Radarr │────►│Prowlarr  │────►│  Indexers     │
              (UI)       │  (manages)    │     │(search)  │     │(YTS,TPB...)  │
                         └───────┬───────┘     └──────────┘     └──────────────┘
                                 │
                                 │ sends chosen release
                         ┌───────▼───────┐
                         │ Transmission  │
                         │ (download)    │
                         └───────┬───────┘
                                 │ Sonarr/Radarr monitors, imports on completion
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

## Music, Audiobooks & Ebooks

Separate, lighter-weight pipelines from the movie/TV flow above:

```
Music:      Lidarr ──► Prowlarr ──► Indexers ──► Transmission ──► /media/music ──► Navidrome ──► app
Audiobooks: Transmission (manual grab) ──► audiobook-import.sh ──► /media/audiobooks ──► Audiobookshelf ──► app
Ebooks:     drop .torrent in /watch-ebooks ──► ebook-pipeline (RPC add) ──► Transmission ──► ebook-pipeline (convert+organize) ──► /media/ebooks ──► Audiobookshelf ──► app / Kindle
```

- **Music** works like the movie/TV flow: Lidarr manages acquisition automatically.
- **Audiobooks** have no Sonarr/Radarr-equivalent acquisition app (Readarr is discontinued) -- grabbed manually into Transmission, then `audiobook-import.sh` copies the result into `/media/audiobooks` and triggers an Audiobookshelf scan. Copies rather than moves, so tracker seeding requirements are unaffected.
- **Ebooks** are fully automated despite also having no acquisition app: drop a `.torrent` into `$MEDIA_ROOT/watch-ebooks` and the dedicated `ebook-pipeline` container (separate from the main `cron` container -- it needs Calibre, which needs glibc, a poor fit for the Alpine cron image) adds it to Transmission over the RPC API, waits for completion, converts to epub with Calibre if needed, and imports it into Audiobookshelf's Ebooks library. Uses RPC rather than Transmission's native watch-dir specifically because `$MEDIA_ROOT/watch` is *already* Transmission's own native watch-dir for general downloads -- a second folder was needed to avoid the two mechanisms racing each other.
- epub is the standard format for the Ebooks library: Audiobookshelf only tracks reading progress for epub, and it's the safest format for Amazon's Send-to-Kindle.

## Control Plane

The status page is the dashboard, but it's not purely read-only: guest invite/remove actually creates and deletes accounts in Jellyfin and Seerr.

```
Status Page (Flask, port 8080)
  ├── reads  → Sonarr API (library stats, history)
  ├── reads  → Radarr API (library stats, history)
  ├── reads  → Transmission RPC (active downloads)
  ├── reads  → Jellyfin API (identity/health)
  ├── reads  → Prowlarr API (health)
  ├── writes → Jellyfin API (creates/deletes guest user accounts, sets library-restriction policy)
  └── writes → Seerr API (imports guest user, creates/updates guest Radarr/Sonarr server configs and override rules, deletes guest user)
```

The cron container handles the scheduled automation (cleanup, notifications) that runs independent of any dashboard action.

## Networking

All 15 services run on a custom Docker bridge network named `mediaserver`: Jellyfin, Sonarr, Radarr, Bazarr, Prowlarr, Transmission, Lidarr, Navidrome, Audiobookshelf, Seerr, Caddy, Cron, Ebook Pipeline, Status Page, DuckDNS. There are no host-networked containers.

Inter-container communication uses Docker service names (`sonarr`, `radarr`, `transmission`, `prowlarr`, `jellyfin`, `seerr`). Caddy reverse-proxies to service names on the bridge network, not localhost.

**Published ports** -- seven services publish a port to the host, but only two are actually reachable from the internet (via router port-forwarding); the rest bind to `$SERVER_IP` specifically and are LAN-only:

| Port | Service | Exposure |
|------|---------|----------|
| 443/tcp | Caddy | WAN (HTTPS reverse proxy) |
| 8096/tcp | Jellyfin | LAN only (direct access) |
| 8686/tcp | Lidarr | LAN only (no auth by default -- treat as sensitive) |
| 4533/tcp | Navidrome | LAN only (also proxied via Caddy for WAN access) |
| 13378/tcp | Audiobookshelf | LAN only (also proxied via Caddy for WAN access) |
| 5055/tcp | Seerr | LAN only (also proxied via Caddy for WAN access) |
| 51413/tcp | Transmission | WAN (torrent peer connections) |
| 51413/udp | Transmission | WAN (torrent peer connections -- uTP/DHT) |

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
| Navidrome | `$MEDIA_ROOT/media/music` | `/music` |
| Audiobookshelf | `$MEDIA_ROOT/media/audiobooks` | `/audiobooks` |
| Audiobookshelf | `$MEDIA_ROOT/media/ebooks` | `/ebooks` |
| Ebook Pipeline | `$MEDIA_ROOT/watch-ebooks`, `$MEDIA_ROOT/torrents/complete/ebooks-incoming`, `$MEDIA_ROOT/media/ebooks` | `/mnt/mediaserver/watch-ebooks`, `/mnt/mediaserver/torrents/complete/ebooks-incoming`, `/mnt/mediaserver/media/ebooks` |

inotify does not work over NFS. Two mechanisms ensure Jellyfin stays up to date:

1. **Import-triggered scan** -- Sonarr/Radarr notify Jellyfin via the built-in Emby/Jellyfin notification on import, upgrade, rename, and file deletion. Content appears immediately.
2. **Periodic scan** -- `jellyfin-scan.sh` runs every minute via cron as a fallback for manually added files outside the Sonarr/Radarr pipeline.

## Related pages
- [Home](Home) -- service list and quick overview
- [Setup](Setup) -- installation steps
- [Maintenance](Maintenance) -- cron jobs and cleanup details
- [Security Model](Security-Model) -- network isolation and firewall
