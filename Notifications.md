Email notifications are sent via [Brevo](https://www.brevo.com) (formerly Sendinblue) SMTP relay.

## SMTP Setup (Brevo)

1. Create a free account at [brevo.com](https://www.brevo.com)
2. Add and verify a sender address under **Senders, Domains & Dedicated IPs**
3. Get SMTP credentials from **Settings → SMTP & API → SMTP**

**Note:** Without a custom domain, Brevo rewrites the sender address to `yourname@brevosend.com`. Emails still arrive, but the "from" won't show your actual email address.

## Automated Setup

Add your SMTP credentials to `.env`:

```bash
SMTP_SERVER=your-smtp-server
SMTP_PORT=587
SMTP_USER=your-smtp-user
SMTP_PASSWORD=your-smtp-key
SMTP_FROM=your-verified-sender@example.com
SMTP_TO=recipient@example.com
SEERR_SENDER_NAME=Media Server
```

Then run `./scripts/init-setup.sh` — it configures Sonarr, Radarr, and Seerr email notifications automatically.

## Sonarr / Radarr

Global notifications — all events go to all configured recipients.

**Triggers:**
- **Grab** — release sent to Transmission
- **Import Complete** — download imported into library
- **Upgrade** — better quality version found
- **Health Issue** — service problem detected

**Configure via API:**
```bash
curl -X POST "http://localhost:8989/api/v3/notification" \
  -H "X-Api-Key: YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Email",
    "implementation": "Email",
    "configContract": "EmailSettings",
    "onGrab": true,
    "onImportComplete": true,
    "onUpgrade": true,
    "onHealthIssue": true,
    "fields": [
      {"name": "server", "value": "your-smtp-server"},
      {"name": "port", "value": 587},
      {"name": "useEncryption", "value": 1},
      {"name": "username", "value": "your-smtp-user"},
      {"name": "password", "value": "your-smtp-key"},
      {"name": "from", "value": "your-verified-sender@example.com"},
      {"name": "to", "value": ["recipient@example.com"]}
    ]
  }'
```

## Seerr

Per-user notifications — each user is notified about their own requests only.

**Features:**
- Users who request media through Seerr get notified when it becomes available
- Poster images embedded in emails
- Users must have an email address set in their profile (`userEmailRequired: true`)

**Configure via API:**
```bash
# Authenticate (using Plex token)
curl -X POST http://localhost:5055/api/v1/auth/plex \
  -H "Content-Type: application/json" \
  -d '{"authToken":"YOUR_PLEX_TOKEN"}' -c cookies.txt

# Set email notification settings
curl -X POST http://localhost:5055/api/v1/settings/notifications/email \
  -b cookies.txt \
  -H "Content-Type: application/json" \
  -d '{
    "enabled": true,
    "embedPoster": true,
    "options": {
      "userEmailRequired": true,
      "emailFrom": "your-verified-sender@example.com",
      "smtpHost": "your-smtp-server",
      "smtpPort": 587,
      "secure": false,
      "ignoreTls": false,
      "requireTls": false,
      "allowSelfSigned": false,
      "senderName": "Your Server Name",
      "authUser": "your-smtp-user",
      "authPass": "your-smtp-key"
    },
    "types": 4062  // bitmask: Media Available + Media Auto-Approved + Media Declined + Media Failed + Test
  }'
```

**Testing:** Pass the full settings object to the test endpoint — an empty body will fail:
```bash
curl -X POST http://localhost:5055/api/v1/settings/notifications/email/test \
  -b cookies.txt \
  -H "Content-Type: application/json" \
  -d '{ ... full settings object ... }'
```

## Guest Import Notifications

The `guest-notify.sh` script runs every 15 minutes inside the `cron` container and emails guests when new content is imported into their guest libraries (Guest TV / Guest Movies). This keeps guests informed without requiring them to check Plex manually.

## Per-User vs Global Notifications

| Source | Notification scope | Use case |
|--------|-------------------|----------|
| Sonarr/Radarr | Global (all recipients) | Admin alerts (grabs, health issues) |
| Seerr | Per-user (requester only) | User-facing (request status updates) |
| guest-notify.sh | Per-guest | Guest import notifications (every 15 min) |

For multi-user setups, have users request media through **Seerr** rather than Trakt watchlists — this way each user gets notified only about their own requests.
