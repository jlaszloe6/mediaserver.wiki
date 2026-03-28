This guide is for anyone with access to the media server. No technical knowledge required.

## How It Works

1. You browse and request a movie or TV show through **Seerr**
2. The server downloads it automatically
3. It appears in **Jellyfin**, ready to watch
4. 30 days after you have watched it, it is automatically removed to free up space

## Getting Started

You need a **Jellyfin** account (created by the admin via the status page invite). Your Jellyfin credentials also work for **Seerr** (media requests).

## Adding Movies and TV Shows

### Seerr (browse, search, and request)

Seerr is the main way to add media. It is a visual interface for browsing, discovering, and requesting movies and TV shows.

**Access Seerr:** Open the Seerr URL provided by the admin, or ask for it.

**How to use Seerr:**

1. Sign in with your Jellyfin credentials
2. Browse trending, popular, or upcoming movies and shows
3. Search for something specific
4. Click **Request** on anything you want
5. The server downloads it and it appears in Jellyfin

Seerr shows you the status of every title -- whether it is already available, downloading, or pending.

**Removing something you do not want:**

If you do not like a movie or show and want it gone, delete it from Jellyfin. The server detects the deletion within 30 minutes and cleans up automatically.

## Watching on Jellyfin

### Web Browser

Open the Jellyfin web URL in any browser -- laptop, desktop, or phone:
- **Remote:** Use the DuckDNS HTTPS URL provided by the admin
- **LAN:** `http://<server-ip>:8096`

Sign in with your Jellyfin account.

### Jellyfin App (Phone/Tablet)

Available on:
- iOS: [Swiftfin](https://apps.apple.com/app/swiftfin/id1604098728) or [Jellyfin Mobile](https://apps.apple.com/app/jellyfin-mobile/id1480732211)
- Android: [Jellyfin for Android](https://play.google.com/store/apps/details?id=org.jellyfin.mobile)

Enter the server URL during app setup and sign in.

### Android TV / Smart TV

Use the [Jellyfin for Android TV](https://play.google.com/store/apps/details?id=org.jellyfin.androidtv) app. Enter the server URL during setup. The DuckDNS HTTPS URL works from anywhere -- no VPN needed.

### Other Devices

Jellyfin works on most platforms via web browser. For dedicated apps, see the [Jellyfin clients page](https://jellyfin.org/downloads/clients/).

## Tips

- **Check before requesting:** Search Jellyfin first -- it might already be there.
- **TV shows download automatically:** When you request a TV series, all existing episodes download and new episodes download as they air.
- **Quality:** The server prefers 1080p releases. 4K is only downloaded as a fallback when no 1080p version is available. Releases with English subtitles included are preferred.
- **Subtitles:** Most downloads include English SRT subtitles. If a movie has no subs, you can search for subtitles within the Jellyfin player.

> [!NOTE]
> **Request timing:** After requesting in Seerr, downloads typically complete within 1-2 hours. Movies will not download until a digital release is out.

> [!NOTE]
> **New releases:** Torrents for brand-new content may take a few hours to become available after airing. Movies will not download until a digital release is out.

> [!NOTE]
> **Space is limited:** Watched content is removed after 30 days. If you want to rewatch something later, just request it again in Seerr.

## FAQ

**Q: I requested something in Seerr but it is not in Jellyfin yet.**
Downloads take time depending on availability. In total, it can take up to ~1-2 hours from requesting to appearing in Jellyfin. If it is a very new release, torrents might not be available yet. Check Seerr for the request status.

**Q: Can I request something that is still in theaters?**
You can request it, but it will not download until a digital release is available. The server will grab it automatically once it is out.

**Q: How do I know if something is downloading?**
Check Seerr -- it shows the status of all requests (available, downloading, pending).

**Q: A show is missing some episodes.**
This can happen if torrents are not available for certain episodes. Ask the admin to check.

**Q: Can I watch outside my home?**
Yes. Use the DuckDNS HTTPS URL from any browser or Jellyfin app. No VPN is needed.

**Q: I finished a show. Do I need to do anything?**
No. Watched content is automatically cleaned up after 30 days.

**Q: I deleted something from Jellyfin but it came back.**
This should not happen -- the cleanup script adds an import exclusion when it detects a Jellyfin deletion. If it does happen, ask the admin to check the exclusion list in Sonarr/Radarr (Settings -> Import Lists -> Exclusions).
