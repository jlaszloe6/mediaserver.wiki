A self-hosted media server stack using Docker Compose (15 containers). Browse and request movies and TV shows through Seerr, and they automatically download and appear in Jellyfin. Music, audiobooks, and ebooks follow their own, lighter-weight pipelines. Watched content is cleaned up after 30 days.

## Services

| Service | Port | Description |
|---------|------|-------------|
| [Jellyfin](https://jellyfin.org) | 8096 | Media server and player (LAN only, remote via Caddy) |
| [Seerr](https://github.com/seerr-team/seerr) | 5055 | Request management UI (browse and request media) |
| [Sonarr](https://sonarr.tv) | 8989 | TV show management and automation |
| [Radarr](https://radarr.video) | 7878 | Movie management and automation |
| [Bazarr](https://www.bazarr.media) | 6767 | Subtitle automation for Sonarr/Radarr (LAN only) |
| [Prowlarr](https://prowlarr.com) | 9696 | Indexer manager (syncs to Sonarr/Radarr/Lidarr) |
| [Transmission](https://transmissionbt.com) | 9091 | BitTorrent download client |
| [Lidarr](https://lidarr.audio) | 8686 | Music acquisition and management (LAN only) |
| [Navidrome](https://www.navidrome.org) | 4533 | Music server (Subsonic/OpenSubsonic API), remote via Caddy |
| [Audiobookshelf](https://www.audiobookshelf.org) | 13378 | Audiobook and ebook server, remote via Caddy |
| [Caddy](https://caddyserver.com) | 443 | Reverse proxy with automatic HTTPS |
| [DuckDNS](https://www.duckdns.org) | - | Dynamic DNS updater |
| Cron | - | Alpine container running most scheduled scripts |
| Ebook Pipeline | - | Debian + Calibre container: automated torrent-drop-to-Audiobookshelf ebook pipeline, on its own crontab |
| Status Page | 8080 | Owner dashboard with magic link auth (library stats, downloads, activity) |

## Architecture

```
                         ┌─────────────────────────────────────┐
                         │           DOWNLOAD FLOW             │
                         └─────────────────────────────────────┘

              Seerr ──► Sonarr/Radarr ──► Prowlarr ──► Indexers
            (requests)       │◄──────(release list)───────┘
                             │
                             ▼ (sends chosen release)
                       Transmission
                             │
                             ▼ (Sonarr/Radarr monitors, imports on completion)
                       Jellyfin Libraries

                         ┌─────────────────────────────────────┐
                         │           CLEANUP FLOWS             │
                         └─────────────────────────────────────┘

Watched 30+ days ago ──► jellyfin-watched-cleanup.sh ──► delete from Sonarr/Radarr
Delete from Jellyfin ─► jellyfin-cleanup.sh ────────────► delete from Sonarr/Radarr
Orphaned torrents   ──► transmission-cleanup.sh ────────► remove from Transmission
```

## Pages

- [[User Guide]] - **Start here** -- how to request and watch media
- [[User Journey]] - What happens behind the scenes for every action
- [[Architecture]] - System overview, media lifecycle, networking, storage
- [[Requirements]] - Hardware, software, and network requirements
- [[Setup]] - Initial setup guide
- [[Remote Access]] - DuckDNS + Caddy HTTPS reverse proxy
- [[Security Model]] - Network isolation, firewall, TLS, authentication
- [[Backup]] - Automated daily backups, restore, disaster recovery
- [[Maintenance]] - Cron container and cleanup scripts
- [[Notifications]] - Email notification setup
- [[Language Preferences]] - Quality, subtitle, and language scoring (1080p preferred, English SRT subs, dual-audio)
- [[Status Page]] - Owner dashboard with service health, library stats, and activity
- [[Troubleshooting]] - Symptom-based troubleshooting guide
