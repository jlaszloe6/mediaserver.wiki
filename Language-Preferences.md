The stack can prioritize releases that include your preferred language alongside English. This is useful for bilingual households -- you get dual-audio releases when available, but never lose the English track.

## How It Works

Two mechanisms work together (indexer priority is a manual step, not automated -- see the Limitations section):

### 1. Indexer Priority (manual)

If you have a private tracker that specializes in your language, set its priority higher (lower number = higher priority) in Prowlarr. When two releases are otherwise equal in quality and custom format score, the release from the higher-priority indexer wins. `init-setup.sh` does **not** set this automatically -- every indexer it adds gets the same default priority (25), and there's no logic anywhere that raises a "preferred" indexer's priority. You have to do this by hand.

| Setting | Where | Effect |
|---------|-------|--------|
| Indexer priority | Prowlarr -> Indexer -> Edit -> Priority | Preferred indexer used as tiebreaker |

Default priority is 25. Set your preferred indexer to 1 manually.

### 2. Custom Formats

Custom Formats in Sonarr and Radarr score releases based on language content. `init-setup.sh` creates these automatically. Read directly from the script rather than assumed: each condition below is a `LanguageSpecification` matching a **hardcoded** Radarr/Sonarr language ID -- there is no TMDB/TVDB "original language" lookup and no release-title regex matching involved anywhere in this mechanism.

| Custom Format | Conditions (as actually implemented) | Score | Effect |
|---|---|---|---|
| **Hungarian + Original** | Hungarian Audio (language id `22`) **AND** English Audio (language id `1`), both required | **+150** | Prefer releases with both Hungarian and English audio |
| **Hungarian Only** | Hungarian Audio (`22`) required, English Audio (`1`) negated (absent) | **-50** | Penalize Hungarian-only releases that dropped English |
| **English SRT Subs** | English Audio (language id `1`) required | **+100** | See the caveat below -- despite the name, this does not actually check for subtitles specifically |
| **4K** | Resolution is 2160p | **-200** | Only grab 4K if nothing else is available |

> [!WARNING]
> **"Hungarian + Original" really means "Hungarian + English" specifically** -- not a dynamic per-title "original language" as the name might suggest. For an English-original movie this happens to be the same thing; for anything with a different original language (a French film, a Korean drama, etc.) this custom format is really scoring for an *English* dual-audio release, not the title's actual original-language track.
>
> **"English SRT Subs" doesn't verify subtitle presence or format at all.** The condition is identical in kind to the "English Audio" check above (a `LanguageSpecification` matching English, id `1`) -- Sonarr/Radarr's language detection can't distinguish "this release has English audio" from "this release has English subtitles" reliably from the release title alone, and this custom format does not add a release-title regex (`srt`, `subs`, etc.) to narrow that down. In practice, actual subtitle coverage in this stack comes from **Bazarr** (see [[Maintenance]]), which fetches missing English subtitles as a separate, independent step regardless of what this custom format scores.

### Scoring Examples

> The examples below use Hungarian as the preferred language (the current configuration). Replace with your own language as needed.

| Release | CF Match | Score |
|---------|----------|-------|
| `Movie.2024.HUN.ENG.1080p` | Hungarian + Original (+150), English SRT Subs (+100) | +250 |
| `Movie.2024.HUN.1080p` (no English) | Hungarian Only | -50 |
| `Movie.2024.ENG.1080p` (no Hungarian) | (none of the above match) | 0 |
| `Movie.2024.MULTI.1080p` (HUN+ENG+more) | Hungarian + Original (+150), English SRT Subs (+100) | +250 |

A score of 0 is neutral -- the release still gets grabbed if nothing better is available. The +150/+250 bonus means a 720p dual-audio release can be preferred over a 1080p single-language release (depending on quality profile settings).

## Setup

### Prowlarr: Indexer Priority (do this manually)

1. Go to **Prowlarr -> Indexers**
2. Edit your preferred language tracker
3. Set **Priority** to `1` (default is 25)
4. Save

Prowlarr syncs priorities to Sonarr/Radarr automatically once set -- but nothing sets the value to `1` for you.

### Sonarr/Radarr: Custom Formats (automated by `init-setup.sh`)

If you're setting these up by hand instead (or want to see exactly what the script creates), under **Settings -> Custom Formats -> Add** in both Sonarr and Radarr:

| Custom Format | Condition 1 | Condition 2 |
|---|---|---|
| Hungarian + Original | Language: Hungarian, Required: Yes | Language: English, Required: Yes |
| Hungarian Only | Language: Hungarian, Required: Yes | Language: English, Negate: Yes, Required: Yes |
| English SRT Subs | Language: English, Required: Yes | -- |

### Quality Profile: Assign Scores

1. Go to **Settings -> Profiles** (in both Sonarr and Radarr)
2. Edit the "HD-1080p Max" quality profile (id `4`)
3. Scroll to **Custom Formats** and confirm/set scores:

| Custom Format | Score |
|---|---|
| Hungarian + Original | **150** |
| English SRT Subs | **100** |
| Hungarian Only | **-50** |
| 4K | **-200** |

4. Save

### Quality Profile: 1080p Preferred, 4K Fallback

The quality profile **HD-1080p Max** caps preferred quality at Bluray-1080p but allows 4K as a fallback when no 1080p release exists. The `4K` custom format above penalizes it to ensure it's never chosen over an available 1080p release.

The cutoff is set to **Bluray-1080p** -- once a 1080p release is grabbed, the system will not "upgrade" to 4K.

> [!NOTE]
> Jellyfin supports native hardware transcoding without a paid pass, so 4K transcoding is possible on supported hardware. However, on the i5-6500T, software transcoding 4K will cause buffering. Ensure the client is set to **Maximum** quality for direct play.

## Limitations

- **Language detection depends on release titles.** Sonarr/Radarr parse language from the torrent name (e.g., `HUN`, `DUAL`, `MULTI`). If the uploader does not tag the language, the custom format will not match and the release scores 0 (neutral).
- **"Original language" is really "English" here, not dynamic.** See the warning above -- this only behaves like a true original-language check for English-original content.
- **"English SRT Subs" doesn't check for subtitles.** Same caveat -- it's an English-audio-or-language-tag match, not a subtitle-format check. Bazarr is what actually guarantees English subtitle coverage.
- **No indexer-specific Custom Format, and no automated indexer-priority.** Sonarr/Radarr do not support matching by indexer in Custom Formats -- only by indexer flags (freeleech, etc.). Indexer priority must be set manually in Prowlarr; `init-setup.sh` does not touch it.
- **Upgrade behavior.** If Sonarr/Radarr already grabbed an English-only release and a dual-audio release appears later, it will upgrade automatically (since the dual-audio release scores higher). This is desirable but means the same content may download twice.
