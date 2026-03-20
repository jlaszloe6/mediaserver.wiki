[Uptime Kuma](https://github.com/louislam/uptime-kuma) monitors all services and sends email alerts when something goes down.

## Dashboard

Access at `http://localhost:3001` (set up your admin credentials on first launch).

The dashboard shows real-time status, response times, and uptime history for every service.

## Monitored Services

All services listed in the [[Home]] page are monitored via HTTP or TCP checks on their respective localhost ports. Each monitor uses its service's built-in health endpoint.

| Service | Type | Endpoint |
|---------|------|----------|
| Plex | HTTP | `localhost:32400/web` |
| Sonarr | HTTP | `localhost:8989` |
| Radarr | HTTP | `localhost:7878` |
| Prowlarr | HTTP | `localhost:9696` |
| Transmission | HTTP | `localhost:9091` |
| Tautulli | HTTP | `localhost:8181` |
| Seerr | HTTP | `localhost:5055` |
| FlareSolverr | HTTP | `localhost:8191` |
| Sonarr-Guest | HTTP | `localhost:8990` |
| Radarr-Guest | HTTP | `localhost:7879` |
| Status Page | HTTP | `localhost:8080` |
| wg-easy | HTTP | `localhost:51821` |

Monitors retry multiple times before marking a service as **down**.

## Email Alerts

When a service goes down or comes back up, an email is sent to the configured address via Brevo SMTP. Configure SMTP settings through the **Uptime Kuma web UI** (Settings → Notifications) after first launch.

**Subject format:** `[Uptime Kuma] DOWN: Sonarr` / `[Uptime Kuma] UP: Sonarr`

## Docker Setup

Uptime Kuma runs on the host network (needs to reach all services on localhost):

```yaml
uptime-kuma:
  image: louislam/uptime-kuma:1
  container_name: uptime-kuma
  network_mode: host
  environment:
    - UPTIME_KUMA_PORT=3001
  volumes:
    - ./config/uptime-kuma:/app/data
  restart: unless-stopped
```

## Binding

By default, Uptime Kuma listens on all interfaces and is accessible from the LAN. To restrict access to the server only, block the port with a firewall rule and use an SSH tunnel instead:

```bash
sudo ufw deny 3001
ssh -L 3001:localhost:3001 user@server
```
