How the system works end-to-end — from a user adding something to their watchlist, to it appearing in Plex, to it being cleaned up after watching.

## Media Lifecycle

```
 ┌──────────┐     ┌───────────────┐     ┌──────────┐     ┌──────────────┐
 │  Trakt   │────►│ Sonarr/Radarr │────►│Prowlarr  │────►│  Indexers     │
 │Watchlist │     │(import lists) │     │(search)  │     │(1337x,EZTV…) │
 └──────────┘     └───────┬───────┘     └──────────┘     └──────┬───────┘
                          │                                      │
       ┌──────┐           │                              ┌───────▼───────┐
       │Seerr │───────────┘                              │ FlareSolverr  │
       │(UI)  │  (requests)                              │(CF bypass)    │
       └──────┘                                          └───────────────┘
                          │
                  ┌───────▼───────┐
                  │ Transmission  │
                  │ (download)    │
                  └───────┬───────┘
                          │
               ┌──────────▼──────────┐
               │   NFS Media Store   │
               │  /tv  /movies       │
               │  /guest-tv          │
               │  /guest-movies      │
               └──────────┬──────────┘
                          │
                  ┌───────▼───────┐
                  │     Plex      │
                  │ (15-min scan) │
                  └───────────────┘
```

**Why 15-minute scans?** NFS doesn't support inotify, and the firewall blocks bridge containers from reaching Plex on the host network. Sonarr/Radarr can't notify Plex directly, so Plex polls its own library directories.

## Cleanup Flows

Content leaves the system through three paths:

**1. Watched cleanup (automatic, daily)**
Tautulli tracks what's been watched → Prunarr removes content from Sonarr/Radarr that was watched 30+ days ago → transmission-cleanup.sh removes the orphaned torrent once seeding obligations are met.

**2. Trakt removal (user-initiated, hourly)**
User removes item from Trakt watchlist → trakt-sync.sh detects the removal → Sonarr/Radarr unmonitor and delete files → import exclusion added (prevents re-import) → transmission-cleanup.sh handles the orphan.

**3. Plex UI deletion (user-initiated, every 30 min)**
User deletes from Plex → plex-cleanup.sh detects the file is gone (state file diff) → triggers rescan in Sonarr/Radarr → confirms file missing → removes from Sonarr/Radarr → adds import exclusion.

All three paths end with transmission-cleanup.sh, which respects seeding obligations — public trackers are removed immediately, private trackers (nCore) seed for 72 hours minimum.

## Control Plane

The status page is the central dashboard. It doesn't orchestrate — it reads and displays.

```
Status Page (Flask, port 8080)
  ├── reads → Sonarr/Radarr API (library stats, history)
  ├── reads → Transmission RPC (active downloads)
  ├── reads → Plex API (identity/health)
  ├── reads → Tautulli API (watch stats)
  ├── reads → Prowlarr API (health)
  ├── reads → Trakt sync log file
  ├── writes → Sonarr-Guest/Radarr-Guest (import list creation during onboarding)
  ├── writes → plex.tv API (guest library sharing)
  └── writes → wg-easy API (VPN client creation/deletion)
```

The cron container handles all automation — it runs the scheduled scripts that do the actual work (syncing, cleanup, quota enforcement, notifications).

## Owner vs Guest Boundaries

Owners and guests share Plex and Transmission, but have completely separate media pipelines:

| | Owner | Guest |
|---|---|---|
| Sonarr | localhost:8989 | localhost:8990 (separate instance) |
| Radarr | localhost:7878 | localhost:7879 (separate instance) |
| Plex libraries | TV Shows, Movies | Guest TV, Guest Movies |
| Prunarr | Separate cron schedule | Separate cron schedule |
| Trakt lists | Per-user import lists | Per-guest import lists |
| Storage quota | None | Shared `GUEST_QUOTA_GB` across all guests |
| Download dirs | Default categories | `guest-sonarr`, `guest-radarr` |

**Why separate instances?** Isolation. A guest can't see, modify, or accidentally delete the owner's library. Quota enforcement works by tracking torrent download directories — guest torrents go to guest-specific paths.

## Networking

Two network modes, driven by a specific constraint:

- **Host network** (12 services): Plex, Tautulli, Seerr, Caddy, dnsmasq, Uptime Kuma, Status Page, wg-easy, Prunarr, Prunarr-Guest, Cron
- **Bridge network** (7 services): Sonarr, Radarr, Prowlarr, Transmission, FlareSolverr, Sonarr-Guest, Radarr-Guest

**Why so many on host?** A firewall rule blocks bridge-to-host traffic. Any container that needs to reach Plex (host network, port 32400) must be on the host network too. This cascades — Tautulli monitors Plex, Seerr talks to Plex, the status page reads from everything.

Bridge services communicate with each other via Docker service names (`sonarr`, `radarr`, `transmission`, `prowlarr`, `flaresolverr`).

## Related pages
- [Home](Home) — service list and quick overview
- [Setup](Setup) — installation steps
- [Maintenance](Maintenance) — cron jobs and cleanup details
- [Guest System](Guest-System) — onboarding and isolation
