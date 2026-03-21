A separate download-and-cleanup pipeline for guest users with **self-service onboarding**. Guests get their own Sonarr, Radarr, and Prunarr instances with isolated media directories and a shared storage quota (default: 100 GB, configurable via `GUEST_QUOTA_GB` in `.env`). The owner pipeline is completely unchanged.

## Architecture

```
                    ┌──────────────────────────────────────────────┐
                    │              OWNER PIPELINE (unchanged)       │
                    └──────────────────────────────────────────────┘
Trakt Watchlist ──► Sonarr (:8989) / Radarr (:7878) ──► Prowlarr ──► Transmission
                                                                          │
                                                                     tv/ , movies/

                    ┌──────────────────────────────────────────────┐
                    │              GUEST PIPELINE                   │
                    └──────────────────────────────────────────────┘
Trakt Watchlist ──► Sonarr-Guest (:8990) / Radarr-Guest (:7879) ──► Prowlarr ──► Transmission
                                                                                      │
                                                                          guest-tv/ , guest-movies/
```

Both pipelines share the same **Prowlarr** (indexer manager) and **Transmission** (download client). Guest instances get their own Transmission categories to keep downloads separated.

## Media Directories

```
$MEDIA_ROOT/
├── media/
│   ├── tv/              # owner
│   ├── movies/          # owner
│   ├── guest-tv/        # guests (shared)
│   └── guest-movies/    # guests (shared)
└── torrents/
    └── complete/
```

All guests share the same `guest-tv` and `guest-movies` directories. There is no per-guest isolation at the filesystem level.

## Transmission Categories

| Category | Used by | Download path |
|----------|---------|---------------|
| `sonarr` | Sonarr (owner) | `torrents/complete` |
| `radarr` | Radarr (owner) | `torrents/complete` |
| `guest-sonarr` | Sonarr-Guest | `torrents/complete` |
| `guest-radarr` | Radarr-Guest | `torrents/complete` |

Categories are set in each Sonarr/Radarr instance's download client configuration.

## Plex Libraries

| Library | Path | Shared with |
|---------|------|-------------|
| TV Shows | `/tv` | All Plex users |
| Movies | `/movies` | All Plex users |
| Guest TV | `/guest-tv` | Guest Plex accounts only |
| Guest Movies | `/guest-movies` | Guest Plex accounts only |

Guest libraries are **not** shared with the owner's Plex account by default. Each guest gets access to the owner libraries plus the two guest libraries.

## Quota

A shared quota (configured via `GUEST_QUOTA_GB`, default: 100 GB) applies to all guest media combined (`guest-tv` + `guest-movies`). The `guest-quota.sh` script enforces this:

1. Checks total size of `$MEDIA_ROOT/media/guest-tv` and `$MEDIA_ROOT/media/guest-movies`
2. If over quota, pauses guest torrents in Transmission (identified by download directory)
3. If under quota, re-enables them
4. Logs current usage and action taken

Runs every 15 minutes inside the `cron` container. When Prunarr-Guest removes watched content, space is freed and the pipeline resumes automatically.

> The quota value is enforced at runtime from `GUEST_QUOTA_GB` and not hardcoded anywhere in the system.

## Guest Services

| Service | Port | Description |
|---------|------|-------------|
| Sonarr-Guest | 8990 | TV show management (guest pipeline) |
| Radarr-Guest | 7879 | Movie management (guest pipeline) |
| Prunarr-Guest | - | Watched media cleanup (guest pipeline) |

These are separate Docker containers with their own config volumes. They connect to the same Prowlarr and Transmission instances as the owner pipeline. The cron container needs Docker socket access (`/var/run/docker.sock`) to run `docker exec` commands against Prunarr and Prunarr-Guest.

### Sonarr-Guest / Radarr-Guest

- Root folders: `/data/media/guest-tv` and `/data/media/guest-movies`
- Download client: same Transmission, with `guest-sonarr` / `guest-radarr` categories
- Bound to `127.0.0.1` like the owner instances

### Prunarr-Guest

- Connects to Tautulli (same instance) but targets Sonarr-Guest and Radarr-Guest
- Same 30-day watched cleanup policy as the owner Prunarr
- Runs daily at 4:00 AM via the `cron` container

## Self-Service Onboarding (`/onboard`)

Guest onboarding is self-service. Guests visit a URL, fill out a form, and complete setup themselves after admin approval.

### Onboarding Flow

1. Guest visits `/onboard` on the status page
2. Fills in their name and email address
3. Admin receives a notification and **approves** the request
4. Guest receives an email with a link to complete setup:
   - **Trakt authorization** — guest does the Trakt device auth flow themselves (two-phase: they enter the code at `trakt.tv/activate`)
   - Once authorized, Sonarr-Guest and Radarr-Guest import lists are created automatically for the guest's Trakt watchlist
5. **WireGuard client** is auto-created — guest receives VPN configuration (see [VPN Setup in Onboarding](#vpn-setup-in-onboarding))
6. **Plex libraries are auto-shared** via the Plex plex.tv API — only **Guest TV** and **Guest Movies** are shared
7. Guest receives a welcome email with a link back to the onboarding page (VPN config download, setup instructions, Plex guide)

### Plex Sharing (plex.tv API)

Plex library sharing uses `POST https://plex.tv/api/servers/{machineId}/shared_servers` to auto-share Guest TV and Guest Movies only. Section IDs are fetched from plex.tv (not local library keys — they differ). This happens automatically during onboarding — no manual Plex sharing step needed.

### VPN Setup in Onboarding

The onboarding email includes VPN setup instructions for all device types:

| Device | Method |
|--------|--------|
| Phone / Tablet | QR code + `.conf` file download |
| Laptop / Desktop | `.conf` file download |
| Android TV | `.conf` file via USB or Google Drive |

### Guest Removal

From the admin interface, the admin can remove a guest (type-to-confirm required):
- Deletes their Trakt import lists from Sonarr-Guest and Radarr-Guest
- Revokes the Plex library share via plex.tv API
- Deletes the WireGuard VPN client via wg-easy API
- Clears `plex_shared` and `wg_client_id` in the database
- Does **not** delete media already downloaded (it may be shared with other guests)

## Parameterized Scripts

All cleanup and sync scripts loop over both owner and guest instances:

| Script | Owner instance | Guest instance |
|--------|---------------|----------------|
| `trakt-sync.sh` | Sonarr (:8989) / Radarr (:7878) | Sonarr-Guest (:8990) / Radarr-Guest (:7879) |
| `plex-cleanup.sh` | Sonarr / Radarr | Sonarr-Guest / Radarr-Guest |
| `transmission-cleanup.sh` | Sonarr / Radarr | Sonarr-Guest / Radarr-Guest |
| `queue-cleanup.sh` | Sonarr / Radarr | Sonarr-Guest / Radarr-Guest |

Each script detects guest instances via environment variables (`SONARR_GUEST_API_KEY`, `RADARR_GUEST_API_KEY`, etc.) and processes them in the same run. If guest env vars are not set, the scripts skip the guest pipeline silently.

## Cron Jobs

All guest cron jobs run inside the `cron` container alongside the owner jobs (see [[Maintenance]]):

| Schedule | Command | Description |
|----------|---------|-------------|
| Every 15 min | `guest-quota.sh` | Enforce guest quota (`GUEST_QUOTA_GB`) |
| Every 15 min | `guest-notify.sh` | Email guests when new content is imported |
| Daily 4:00 AM | `docker exec prunarr-guest prunarr movies remove --watched --days-watched 30 --force` | Guest movie cleanup |
| Daily 4:00 AM | `docker exec prunarr-guest prunarr series remove --watched --days-watched 30 --force` | Guest TV cleanup |

The existing `trakt-sync.sh`, `plex-cleanup.sh`, `transmission-cleanup.sh`, and `queue-cleanup.sh` handle both pipelines automatically — no additional entries needed for those.

## Setup

### 1. Create Guest Media Directories

```bash
mkdir -p $MEDIA_ROOT/media/guest-tv $MEDIA_ROOT/media/guest-movies
```

### 2. Start Guest Services

```bash
docker compose up -d sonarr-guest radarr-guest prunarr-guest
```

### 3. Run Init Script

```bash
./scripts/init-setup.sh --guest
```

This configures:
- **Sonarr-Guest** — Root folder `/data/media/guest-tv`, Transmission download client with `guest-sonarr` category
- **Radarr-Guest** — Root folder `/data/media/guest-movies`, Transmission download client with `guest-radarr` category
- **Prowlarr** — Adds Sonarr-Guest and Radarr-Guest as sync targets

### 4. Create Plex Libraries

In Plex (http://localhost:32400/web):
1. Add library **Guest TV** (type: TV Shows, folder: `/guest-tv`)
2. Add library **Guest Movies** (type: Movies, folder: `/guest-movies`)

### 5. Add Guest Environment Variables

Add to `.env`:
```bash
SONARR_GUEST_API_KEY=<from Sonarr-Guest UI>
RADARR_GUEST_API_KEY=<from Radarr-Guest UI>
GUEST_QUOTA_GB=100
```

Restart the status page container to pick up the new variables:
```bash
docker compose restart statuspage
```
Guest cron jobs are handled by the `cron` container — no host crontab changes needed.

## Per-Guest Onboarding

For each new guest — the process is self-service:

1. **Guest visits `/onboard`** — fills in their name and email
2. **Admin approves** — guest receives a setup link
3. **Guest completes Trakt auth** — enters a device code at `trakt.tv/activate`
4. **Automated steps** — WireGuard client auto-created, Plex Guest TV + Guest Movies auto-shared (plex.tv API), import lists created in Sonarr-Guest/Radarr-Guest
5. **Guest receives welcome email** — leads with VPN setup (required before Plex), includes button linking back to onboarding page for config download and setup instructions

## Environment Variables

| Variable | Description |
|----------|-------------|
| `SONARR_GUEST_API_KEY` | Sonarr-Guest API key |
| `RADARR_GUEST_API_KEY` | Radarr-Guest API key |
| `GUEST_QUOTA_GB` | Guest media quota in GB (default: 100) |
| `ADMIN_EMAILS` | Comma-separated admin email addresses for onboarding notifications |
