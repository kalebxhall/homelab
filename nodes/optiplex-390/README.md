# `optiplex-390` (Hostname: `optiplex-lab1`)

**Role:** Active core headless Linux server and Docker Compose host.

Jump to [Specs](#specs) · [Active Stacks](#active-stacks) · [Security Notes](#security-notes)

---

## Specs

| Component | Spec |
| :--- | :--- |
| Model | Dell OptiPlex 390 SFF |
| CPU | Intel Core i5-2400 (4 cores, 3.1 GHz, 95W TDP) |
| RAM | 8 GB DDR3 (2×4 GB) |
| Storage | 240 GB Kingston SATA SSD |
| OS | Ubuntu 26.04.1 LTS Server (headless) |
| Access | SSH over Tailscale (`<TAILSCALE_IP>`) |

---

## Active Stacks

All stacks live under `~/<stack>/` on the host. Committed files here are **sanitized `.example` templates**—never live `.env` files, secrets, or databases.

| Stack | Host Path | Template Folder | Notes |
| :--- | :--- | :--- | :--- |
| **Jellyfin** | `~/jellyfin/` | [`stacks/jellyfin/`](./stacks/jellyfin/) | Self-hosted media server (`8096/tcp`, UID/GID `1000:1000`) |
| **Monitoring** | `~/monitoring/` | [`stacks/monitoring/`](./stacks/monitoring/) | Prometheus (`14d` retention, internal only), Node Exporter, Grafana (`3000/tcp`) |
| **Uptime Kuma** | `~/uptime-kuma/` | [`stacks/uptime-kuma/`](./stacks/uptime-kuma/) | Service uptime monitoring (`louislam/uptime-kuma:2`, `3001/tcp`, Telegram alerts in UI) |
| **SIEM-Prep** | `~/siem-prep/` | [`stacks/siem-prep/`](./stacks/siem-prep/) | Dozzle (`8080/tcp`), Alertmanager (`127.0.0.1:9093`), `syslog-ng` (`514/tcp+udp`) |

---

## Security Notes

- **Secrets:** Copy `.env.example` → `.env` on the host and set real values locally. Grafana password is referenced via `${GF_SECURITY_ADMIN_PASSWORD}` in the template.
- **Port binding reminder:** `alertmanager` binds to `127.0.0.1:9093`. `jellyfin`, `grafana`, `uptime-kuma`, `dozzle`, and `syslog-ng` currently publish on all interfaces in Compose (`"port:port"`). Because Docker writes `iptables` rules ahead of `ufw`, binding published ports explicitly to `<TAILSCALE_IP>` (or `127.0.0.1`) is recommended if restricting LAN exposure further.
- **Network link:** `prometheus` joins the external `siem-prep_default` Docker network to reach `http://alertmanager:9093`.
- **Alert rule accuracy note:** `rules.example.yml` currently mirrors the live `RootDiskSpaceLow` rule; `ScrapeTargetDown` (mentioned in `BUILD_LOG.md` Entry 09) is not yet present in the live file.
