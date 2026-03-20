## Overview

Trakt provides watchlist-based automation:
- **Add** to Trakt watchlist → Sonarr/Radarr automatically downloads
- **Remove** from Trakt watchlist → Sonarr/Radarr unmonitors the series/movie
- **Request via Seerr** → Sonarr/Radarr adds it → reverse-sync pushes it to your Trakt watchlist
- Syncs every hour via cron (built-in refresh is every 12 hours, too slow on its own)

## Setup

The automated setup requires `SONARR_TRAKT_CLIENT_ID` and `RADARR_TRAKT_CLIENT_ID` in `.env`. These are Sonarr/Radarr's built-in Trakt OAuth client IDs (find them in the [Sonarr](https://github.com/Sonarr/Sonarr) and [Radarr](https://github.com/Radarr/Radarr) source code).

### 1. Get a Trakt Device Code

Use Sonarr's built-in Trakt client ID to start the device code flow:

```bash
# Use the client ID from .env (SONARR_TRAKT_CLIENT_ID or RADARR_TRAKT_CLIENT_ID)
TRAKT_CLIENT_ID="your-trakt-client-id-from-env"

curl -s -X POST "https://api.trakt.tv/oauth/device/code" \
  -H "Content-Type: application/json" \
  -d "{\"client_id\":\"$TRAKT_CLIENT_ID\"}"
```

This returns a `user_code` and `verification_url`. Go to https://trakt.tv/activate and enter the code.

### 2. Poll for Token

```bash
curl -s -X POST "https://api.trakt.tv/oauth/device/token" \
  -H "Content-Type: application/json" \
  -d "{\"code\":\"DEVICE_CODE\",\"client_id\":\"$TRAKT_CLIENT_ID\",\"client_secret\":\"CLIENT_SECRET\"}"

# The client_secret is the same built-in OAuth secret used by Sonarr/Radarr.
# Find it in the Sonarr/Radarr source code alongside the client ID.
```

### 3. Create Import Lists

Use the obtained tokens to create `TraktUserImport` lists in both Sonarr and Radarr via their `/api/v3/importlist` endpoints. Set:
- `traktListType`: `0` (User Watch List)
- `enableAutomaticAdd`: `true`
- `searchForMissingEpisodes` / `searchOnAdd`: `true`

### 4. Enable Clean Library

Set the list sync level so removing from Trakt unmonitors in Sonarr/Radarr:

```bash
# Sonarr
curl -X PUT "http://localhost:8989/api/v3/config/importlist" \
  -H "X-Api-Key: YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{"listSyncLevel":"keepAndUnmonitor","id":1}'

# Radarr
curl -X PUT "http://localhost:7878/api/v3/config/importlist" \
  -H "X-Api-Key: YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{"listSyncLevel":"keepAndUnmonitor","id":1}'
```

## Hourly Force-Refresh

Sonarr/Radarr cache Trakt data for 12 hours (`minRefreshInterval`). A plain `ImportListSync` only processes cached data, so newly watchlisted items could take up to 12 hours to appear.

The `trakt-sync.sh` script runs hourly via cron and forces a fresh fetch by cycling (delete + recreate) every Trakt import list, then triggering `ImportListSync`. This busts the cache because the new list gets a fresh ID with no cached data.

```
scripts/trakt-sync.sh
```

Key details:
- Reads `SONARR_API_KEY` and `RADARR_API_KEY` from `.env` (no hardcoded keys)
- Uses `?forceSave=true` to bypass validation errors (e.g. empty watchlists)
- **Backs up list configs** (including OAuth tokens) before every deletion — if recreate fails, the next run auto-restores from backup
- Retries recreate up to 3 times before giving up
- Logs to a local log file
- Continues on individual list failures rather than aborting

### Manual Trigger

```bash
./scripts/trakt-sync.sh
```

## Automatic Cleanup of Unwanted Media

There are two ways to get rid of movies or shows you don't want. Both are fully automated — just do one action and everything else is handled.

### Method 1: Remove from Trakt Watchlist (recommended)

The simplest way. Remove the item from your Trakt watchlist and the chain does the rest:

1. **You** remove from Trakt watchlist (website or app)
2. **trakt-sync.sh** (hourly) syncs → Sonarr/Radarr unmonitors the item (`keepAndUnmonitor`)
3. **trakt-sync.sh** (next run) detects unmonitored items → deletes them with files
4. **Plex** drops the item from the library on the next 15-min scan

**Timeline:** ~1–2 hours from removal to gone from Plex.

### Method 2: Delete from Plex UI

If you prefer to delete directly from Plex (three dots menu → Delete), the `plex-cleanup.sh` script handles the rest:

1. **You** delete from Plex UI (files are removed from disk)
2. **plex-cleanup.sh** (every 30 min) triggers a disk rescan in Sonarr/Radarr
3. Script compares current state with a saved snapshot — detects items that lost files
4. Removes those items from Sonarr/Radarr with **import exclusion** (prevents Trakt from re-downloading them)

**Timeline:** ~30 minutes from deletion to fully cleaned up.

```
scripts/plex-cleanup.sh
```

Key details:
- A state file tracks which items have files
- First run only saves a baseline — no deletions until the second run
- For movies: tracks `hasFile` (true/false)
- For series: tracks `sizeOnDisk` (detects when all episode files are removed)
- Deleted items are added to the import exclusion list, so even if they're still on your Trakt watchlist, they won't be re-imported
- Logs to a local log file

> [!NOTE]
> **Import exclusion:** When you delete from Plex, the item stays on your Trakt watchlist but is excluded from re-import. If you want to re-download it later, you'll need to remove the exclusion in Sonarr/Radarr (Settings → Import Lists → Exclusions) and re-add it to your watchlist.

## Guest Trakt Authorization (Two-Phase)

Guest Trakt authorization is part of the self-service onboarding flow (see [[Guest System]]). The guest completes it themselves:

1. **Phase 1:** Guest visits `/onboard`, fills in name and email, admin approves
2. **Phase 2:** Guest receives a setup link, initiates a Trakt device auth flow, and enters the code at `trakt.tv/activate` themselves

Once authorized, Sonarr-Guest and Radarr-Guest import lists are created automatically for the guest's Trakt watchlist. No admin interaction is needed for the Trakt step.

## Reverse-Sync: Seerr → Trakt

When someone requests media through Seerr, it goes to Sonarr/Radarr but not to Trakt. The `trakt-sync.sh` script (Phase 3) handles this automatically:

1. Extracts OAuth tokens from Sonarr's Trakt import lists (no extra credentials needed)
2. Fetches all monitored movies and series from Sonarr/Radarr
3. Pushes them to each user's Trakt watchlist via `POST /sync/watchlist`

This runs every hour as part of the existing cron job. Items already on the watchlist are silently skipped by Trakt (idempotent).

**Result:** Anything in Sonarr/Radarr — whether added via Trakt, Seerr, or manually — appears on every user's Trakt watchlist within an hour.
