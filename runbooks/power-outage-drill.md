# Planned Power Outage Shutdown & Recovery Drill

Procedure based on [`BUILD_LOG.md` Entry 04](../BUILD_LOG.md#entry-04--planned-power-outage-shutdown--recovery-drill) to shut down all containers and Linux hosts cleanly before scheduled electrical work.

## Shutdown Sequence

1. Stop Docker Compose stacks cleanly on `optiplex-390` (`optiplex-lab1`) to avoid SQLite corruption:
   ```bash
   for dir in ~/monitoring ~/siem-prep ~/uptime-kuma ~/jellyfin; do
     [ -d "$dir" ] && (cd "$dir" && docker compose down)
   done
   ```
2. Power off `optiplex-390`:
   ```bash
   sudo shutdown -h now
   ```
   Confirm fans and power LED spin down completely.
3. Power off `mintbook` (bridge node):
   ```bash
   sudo shutdown -h now
   ```

## Recovery Verification

1. Wait for power and home Wi-Fi to return.
2. Power on `mintbook` first so the Ethernet uplink bridge is ready.
3. Power on `optiplex-390`.
4. Confirm Tailscale mesh reconnection from the admin workstation.
5. Verify containers return to `Up` / healthy state (`docker ps` and Uptime Kuma/Grafana checks).
