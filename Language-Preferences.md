# Language Preferences

The stack can prioritize releases that include your preferred language alongside the original language. This is useful for bilingual households — you get dual-audio releases when available, but never lose the original language track.

## How It Works

Three mechanisms work together:

### 1. Indexer Priority

If you have a private tracker that specializes in your language, set its priority higher (lower number = higher priority) in Prowlarr. When two releases are otherwise equal in quality and custom format score, the release from the higher-priority indexer wins.

| Setting | Where | Effect |
|---------|-------|--------|
| Indexer priority | Prowlarr → Indexer → Edit → Priority | Preferred indexer used as tiebreaker |

Default priority is 25. Set your preferred indexer to 1.

### 2. Custom Formats

Custom Formats in Sonarr and Radarr score releases based on language content. Two custom formats handle the logic:

| Custom Format | Conditions | Score | Effect |
|---|---|---|---|
| **Preferred Language + Original** | Has your language AND has the original language | **+150** | Strongly prefer dual-audio releases |
| **Preferred Language Only** | Has your language but NOT the original language | **-50** | Penalize releases that dropped the original track |

The "Original Language" condition is dynamic — it checks against the movie/show's actual original language as reported by TMDB/TVDB:
- For an English movie → "Original" = English
- For a Korean drama → "Original" = Korean
- For a French film → "Original" = French

### Scoring Examples

| Release | Original Lang | CF Match | Score |
|---------|--------------|----------|-------|
| `Movie.2024.HUN.ENG.1080p` | English | Preferred + Original | +150 |
| `Movie.2024.HUN.KOR.1080p` | Korean | Preferred + Original | +150 |
| `Movie.2024.HUN.1080p` (no English) | English | Preferred Only | -50 |
| `Movie.2024.ENG.1080p` | English | (none) | 0 |
| `Movie.2024.MULTI.1080p` (HUN+ENG+more) | English | Preferred + Original | +150 |

A score of 0 is neutral — the release still gets grabbed if nothing better is available. The +150 bonus means a 720p dual-audio release can be preferred over a 1080p single-language release (depending on quality profile settings).

## Setup

### Prowlarr: Indexer Priority

1. Go to **Prowlarr → Indexers**
2. Edit your preferred language tracker
3. Set **Priority** to `1` (default is 25)
4. Save

Prowlarr syncs priorities to Sonarr/Radarr automatically.

### Sonarr/Radarr: Custom Formats

Create these in both Sonarr and Radarr under **Settings → Custom Formats → Add**:

#### Custom Format 1: Preferred Language + Original

| Field | Value |
|-------|-------|
| Name | `(Your Language) + Original Language` |
| **Condition 1** | Language: (Your Language), Required: Yes |
| **Condition 2** | Language: Original, Required: Yes |

#### Custom Format 2: Preferred Language Only

| Field | Value |
|-------|-------|
| Name | `(Your Language) Only` |
| **Condition 1** | Language: (Your Language), Required: Yes |
| **Condition 2** | Language: Original, Negate: Yes, Required: Yes |

### Quality Profile: Assign Scores

1. Go to **Settings → Profiles** (in both Sonarr and Radarr)
2. Edit the quality profile used by your media (e.g., "Any")
3. Scroll to **Custom Formats** and set scores:

| Custom Format | Score |
|---|---|
| Preferred Language + Original | **150** |
| Preferred Language Only | **-50** |

4. Save

### API Setup

The same configuration can be done via API. The `init-setup.sh` script doesn't currently automate this, but here are the key endpoints:

```bash
# Set indexer priority in Prowlarr
# GET the indexer, change .priority to 1, PUT it back
curl -X GET -H "X-Api-Key: $PROWLARR_KEY" \
  "http://localhost:9696/api/v1/indexer/$INDEXER_ID"

# Create custom format in Sonarr/Radarr
# Use LanguageSpecification with value=22 (Hungarian) or your language's ID
# Use value=-2 for "Original" language
curl -X POST -H "X-Api-Key: $API_KEY" \
  -H "Content-Type: application/json" \
  "http://localhost:8989/api/v3/customformat" \
  -d '{ ... }'

# Assign scores in quality profile
# GET the profile, update .formatItems[].score, PUT it back
curl -X PUT -H "X-Api-Key: $API_KEY" \
  -H "Content-Type: application/json" \
  "http://localhost:8989/api/v3/qualityprofile/$PROFILE_ID" \
  -d '{ ... }'
```

### 3. English SRT Subtitle Preference

Releases that include English SRT subtitles are preferred. This ensures soft subs are available out of the box, avoiding Plex transcoding triggered by image-based subtitles (PGS/ASS).

| Custom Format | Conditions | Score | Effect |
|---|---|---|---|
| **English SRT Subs** | Has English language AND release name matches `srt\|subs?` | **+100** | Prefer releases bundling English SRT subtitles |

This works alongside the language scoring — a release with Hungarian + Original audio + English SRT subs scores +250 total (the maximum).

### 4. Quality Profile: 1080p Preferred, 4K Fallback

The quality profile **HD-1080p Max** caps preferred quality at Bluray-1080p but allows 4K as a fallback when no 1080p release exists. A custom format penalizes 4K to ensure it's never chosen over an available 1080p release.

| Custom Format | Conditions | Score | Effect |
|---|---|---|---|
| **4K (2160p)** | Resolution is 2160p | **-200** | Only grab 4K if nothing else is available |

The cutoff is set to **Bluray-1080p** — once a 1080p release is grabbed, the system won't "upgrade" to 4K.

### Full Scoring Summary

| Custom Format | Score |
|---|---|
| Hungarian + Original Language | +150 |
| English SRT Subs | +100 |
| Hungarian Only | -50 |
| 4K (2160p) | -200 |

## Limitations

- **Language detection depends on release titles.** Sonarr/Radarr parse language from the torrent name (e.g., `HUN`, `DUAL`, `MULTI`). If the uploader doesn't tag the language, the custom format won't match and the release scores 0 (neutral).
- **No indexer-specific Custom Format.** Sonarr/Radarr don't support matching by indexer in Custom Formats — only by indexer flags (freeleech, etc.). Indexer preference is handled through Prowlarr's priority system instead.
- **Upgrade behavior.** If Sonarr/Radarr already grabbed an English-only release and a dual-audio release appears later, it will upgrade automatically (since the dual-audio release scores higher). This is desirable but means the same content may download twice.
