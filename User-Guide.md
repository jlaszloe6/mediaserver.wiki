This guide is for anyone with access to the media server. No technical knowledge required.

## How It Works

1. You add a movie or TV show to your **Trakt watchlist**
2. The server picks it up automatically (within an hour)
3. It downloads and appears in **Plex**, ready to watch
4. 30 days after you've watched it, it's automatically removed to free up space

You can also browse and request media through **Seerr**, a visual catalog with posters, ratings, and trailers.

## Getting Started

You need two accounts:

| Account | What it's for | Sign up |
|---------|--------------|---------|
| **Trakt** | Your watchlist — add shows/movies here to trigger downloads | [trakt.tv/join](https://trakt.tv/join) |
| **Plex** | Watching your media (TV, phone, browser, smart TV) | [plex.tv/sign-up](https://www.plex.tv/sign-up/) |

Once you have both accounts, visit the server's `/onboard` page to sign up. The admin will approve your request, and you'll receive an email to complete setup (Trakt authorization, VPN config, and Plex library access — all automatic).

## Adding Movies and TV Shows

### Option 1: Trakt Watchlist (recommended)

The fastest way to request media. Anything you add to your Trakt watchlist gets downloaded automatically.

**From the Trakt website:**

1. Go to [trakt.tv](https://trakt.tv) and sign in
2. Search for a movie or TV show
3. On the item's page, click the **bookmark icon** (Add to Watchlist)
4. Done — it will be picked up within the hour

**From the Trakt app:**

1. Open the Trakt app on your phone
2. Search for something or browse recommendations
3. Tap the **watchlist** button
4. Done

**Removing something you don't want:**

If you don't like a movie or show and want it gone from Plex, you have two options:

1. **Remove from Trakt watchlist** (recommended) — the server will automatically delete it from Plex within ~2 hours
2. **Delete from Plex** — use the three dots menu (⋮) → Delete. The server detects the deletion within 30 minutes and cleans up automatically

Either way, you only need to do one action — everything else is handled.

### Option 2: Seerr (browse and discover)

Seerr is a visual interface for browsing, discovering, and requesting media. Great for when you're not sure what to watch.

**Access Seerr:** Ask the admin for the Seerr URL.

**How to use Seerr:**

1. Sign in with your Plex account
2. Browse trending, popular, or upcoming movies and shows
3. Search for something specific
4. Click **Request** on anything you want
5. The server downloads it and it appears in Plex
6. It also gets added to your Trakt watchlist automatically (within an hour)

Seerr shows you the status of every title — whether it's already available, downloading, or pending.

## Watching on Plex

### Web Browser (no VPN needed)

Open the Plex web URL in any browser — laptop, desktop, or phone. Sign in with your Plex account. **No VPN required.** Ask the admin for the URL if you don't have it.

### Plex App (VPN required)

The Plex app on phones and Android TV requires a **VPN connection** to reach the server. Install WireGuard, import the config you received during onboarding, and enable it before opening the Plex app.

Available on:
- Phone/tablet (iOS, Android)
- Smart TV / Android TV
- Streaming devices (Roku, Apple TV, Fire TV, Chromecast)
- Game consoles (PlayStation, Xbox)
- Desktop (Windows, Mac, Linux)

Sign in with your Plex account and the server's libraries will appear automatically.

## Tips

- **Check before requesting:** Search Plex first — it might already be there.
- **TV shows download automatically:** When you add a TV series, all existing episodes download and new episodes download as they air.
- **Quality:** The server prefers 1080p releases. 4K is only downloaded as a fallback when no 1080p version is available. Releases with English subtitles included are preferred.
- **Subtitles:** Most downloads include English SRT subtitles. If a movie has no subs, you can enable Plex's subtitle search in the player.

> [!NOTE]
> **Watchlist sync timing:** The server checks your Trakt watchlist every hour. If you're in a hurry, ask the admin to trigger a manual sync.

> [!NOTE]
> **New releases:** Torrents for brand-new content may take a few hours to become available after airing. Movies won't download until a digital release is out.

> [!NOTE]
> **Space is limited:** Watched content is removed after 30 days. If you want to rewatch something later, just add it to your watchlist again.

## FAQ

**Q: I added something to my Trakt watchlist but it's not in Plex yet.**
The server checks your watchlist every hour, then downloads take time, and Plex scans for new files every 15 minutes. In total, it can take up to ~2 hours from watchlisting to appearing in Plex. If it's a very new release, torrents might not be available yet.

**Q: Can I request something that's still in theaters?**
You can add it to your watchlist, but it won't download until a digital release is available. The server will grab it automatically once it's out.

**Q: How do I know if something is downloading?**
Check Seerr — it shows the status of all requests (available, downloading, pending).

**Q: A show is missing some episodes.**
This can happen if torrents aren't available for certain episodes. Ask the admin to check.

**Q: Can I watch outside my home?**
Yes. Via **web browser** — just use the Plex web URL, no VPN needed. Via **Plex app** (phone/TV) — enable the WireGuard VPN first. Guests receive VPN config during onboarding; the admin sets up VPN clients manually (see [[VPN]]).

**Q: I finished a show. Do I need to do anything?**
No. Watched content is automatically cleaned up after 30 days. Just remove it from your Trakt watchlist if you don't want new episodes.

**Q: I deleted something from Plex but it came back. What happened?**
If the item is still on your Trakt watchlist, the server may try to re-download it. The cleanup script should prevent this by adding an import exclusion, but if it happens, remove the item from your Trakt watchlist too.
