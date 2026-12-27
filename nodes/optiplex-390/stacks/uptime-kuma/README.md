# Uptime Kuma Stack

Sanitized template for `~/uptime-kuma/compose.yaml` on `optiplex-390` (`optiplex-lab1`).

- **Image:** `louislam/uptime-kuma:2`
- **Port:** `3001/tcp`
- **Persistence:** `./data:/app/data` (SQLite `kuma.db` — stop cleanly via `docker compose down` before backups or shutdowns)
- **Alerting:** Telegram topic routing is configured inside the Uptime Kuma web UI (keep real bot token/chat ID out of Git).
