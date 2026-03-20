A self-hosted media server stack using Docker Compose (19 containers). Add movies and TV shows to your Trakt watchlist, and they'll automatically download and appear in Plex. Watched content is cleaned up after 30 days. Guests can self-onboard at `/onboard`.

## Services

| Service | Port | Description |
|---------|------|-------------|
| [Plex](https://plex.tv) | 32400 | Media server and player |
| [Seerr](https://github.com/seerr-team/seerr) | 5055 | Request management UI (browse & request media) |
| [Sonarr](https://sonarr.tv) | 8989 | TV show management and automation |
| [Radarr](https://radarr.video) | 7878 | Movie management and automation |
| [Prowlarr](https://prowlarr.com) | 9696 | Indexer manager (syncs to Sonarr/Radarr) |
| [Transmission](https://transmissionbt.com) | 9091 | BitTorrent download client |
| [FlareSolverr](https://github.com/FlareSolverr/FlareSolverr) | 8191 | Cloudflare bypass proxy for indexers |
| [Tautulli](https://tautulli.com) | 8181 | Plex monitoring and watch history tracking |
| [Prunarr](https://github.com/haijeploeg/Prunarr) | - | Automated cleanup of watched media |
| [Caddy](https://caddyserver.com) | 80/443 | Reverse proxy with automatic HTTPS |
| [DuckDNS](https://www.duckdns.org) | - | Dynamic DNS updater |
| [Uptime Kuma](https://github.com/louislam/uptime-kuma) | 3001 | Service monitoring and email alerts |
| Status Page | 8080 | Dashboard with magic link auth (library stats, downloads, activity, guest view) |
| [wg-easy](https://github.com/wg-easy/wg-easy) | 51820/51821 | WireGuard VPN server with web UI |
| Sonarr-Guest | 8990 | TV show management (guest pipeline) |
| Radarr-Guest | 7879 | Movie management (guest pipeline) |
| Prunarr-Guest | - | Watched media cleanup (guest pipeline) |
| Cron | - | Alpine container running all scheduled scripts and cron jobs |
| dnsmasq | 53 | LAN DNS override for DuckDNS domains (solves hairpin NAT) |

## Architecture

```
                         ┌─────────────────────────────────────┐
                         │           DOWNLOAD FLOW             │
                         └─────────────────────────────────────┘

Trakt Watchlist ◄─► Sonarr/Radarr ──► Prowlarr ──► Indexers
                      ▲    │                          │
              Seerr ──┘    ▼                          ▼
            (requests) Transmission ◄──────── Torrent Search
                            │
                            ▼
                       Plex Libraries

                         ┌─────────────────────────────────────┐
                         │           CLEANUP FLOWS             │
                         └─────────────────────────────────────┘

Watched 30+ days ago ──► Tautulli ──► Prunarr ──► delete from Sonarr/Radarr
Remove from Trakt   ──► trakt-sync.sh ──────────► delete from Sonarr/Radarr
Delete from Plex    ──► plex-cleanup.sh ─────────► delete from Sonarr/Radarr
Orphaned torrents   ──► transmission-cleanup.sh ─► remove from Transmission
```

## Pages

- [[User Guide]] - **Start here** — how to request and watch media
- [[User Journey]] - What happens behind the scenes for every action
- [[Requirements]] - Hardware, software, and network requirements
- [[Setup]] - Initial setup guide
- [[Trakt Integration]] - Watchlist automation (admin)
- [[Notifications]] - Email notification setup
- [[Language Preferences]] - Quality, subtitle, and language scoring (1080p preferred, English SRT subs, dual-audio)
- [[Remote Access]] - DuckDNS + Caddy HTTPS reverse proxy
- [[VPN]] - WireGuard split-tunnel VPN for Plex apps and full LAN access
- [[Monitoring]] - Uptime Kuma service monitoring and alerts
- [[Guest System]] - Self-service guest onboarding, separate pipeline, shared quota
- [[Status Page]] - Dashboard with service health, library stats, activity, and guest view
- [[Maintenance]] - Cron container and cleanup scripts
