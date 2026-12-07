# Homelab Build & Troubleshooting Log

Chronological record of hardware provisioning, network bridging, container deployments, monitoring, and fault resolutions across `optiplex-lab1` and `mintbook`[span_2](start_span)[span_2](end_span)[span_3](start_span)[span_3](end_span).

Jump to [Entry 01: MintBook Pro Bring-Up](#entry-01--mintbook-pro-bring-up-network-bridge--headless-config) · [Entry 02: OptiPlex 390 Server](#entry-02--optiplex-390-ubuntu-server-provisioning--link-recovery) · [Entry 03: Tailscale & Jellyfin](#entry-03--tailscale-zero-trust-mesh--jellyfin-deployment) · [Entry 04: Outage Maintenance Drill](#entry-04--planned-power-outage-shutdown--recovery-drill) · [Entry 05: Prometheus & Grafana](#entry-05--observability-stack-prometheus-node-exporter--grafana)

---

### Entry 01 — MintBook Pro Bring-Up, Network Bridge & Headless Config
* **Node:** MacBook Pro 7,1 (`mintbook` — Core 2 Duo P8600, 4 GB DDR3, Linux Mint 22.3)[span_4](start_span)[span_4](end_span)[span_5](start_span)[span_5](end_span)
* **Objective:** Repurpose an older MacBook Pro into a lid-closed Linux lab node, remote desktop utility box, and Wi-Fi-to-Ethernet uplink for the core server[span_6](start_span)[span_6](end_span)[span_7](start_span)[span_7](end_span).
* **Configuration:**
  * Configured Cinnamon Power Management and `/etc/systemd/logind.conf` (`HandleLidSwitch=ignore` and `HandleLidSwitchExternalPower=ignore`) so the system stays awake and connected with the lid shut[span_8](start_span)[span_8](end_span).
  * Enabled `openssh-server` (`22/tcp`) and `xrdp` (`3389/tcp`) for remote CLI and GUI access, locked down with `ufw` (`default deny incoming`)[span_9](start_span)[span_9](end_span)[span_10](start_span)[span_10](end_span).
  * Configured Internet Connection Sharing to bridge wireless connectivity out over the Ethernet interface (`enp3s0`)[span_11](start_span)[span_11](end_span)[span_12](start_span)[span_12](end_span).
* **Issue & Fix — Broadcom Wi-Fi Driver Unavailable After Install:**
  * **Symptom:** Wireless interface was missing after installing Linux Mint[span_13](start_span)[span_13](end_span).
  * **Root Cause:** Proprietary Broadcom STA driver was not active out of the box and conflicted with open-source kernel modules[span_14](start_span)[span_14](end_span).
  * **Resolution:** Installed `broadcom-sta-dkms` / `bcmwl-kernel-source` offline, blacklisted conflicting modules, and reloaded the `wl` kernel module[span_15](start_span)[span_15](end_span).

---

### Entry 02 — OptiPlex 390 Ubuntu Server Provisioning & Link Recovery
* **Node:** Dell OptiPlex 390 SFF (`optiplex-lab1` — Core i5-2400, 4 GB DDR3, 240 GB Kingston SSD, Ubuntu 26.04.1 LTS Server)[span_16](start_span)[span_16](end_span)[span_17](start_span)[span_17](end_span)
* **Objective:** Install a headless Linux server OS on bare metal, establish network connectivity via `mintbook`, and apply baseline firewall hardening[span_18](start_span)[span_18](end_span)[span_19](start_span)[span_19](end_span).
* **Configuration:**
  * Installed Ubuntu 26.04.1 LTS Server onto the internal 240 GB SATA SSD[span_20](start_span)[span_20](end_span)[span_21](start_span)[span_21](end_span).
  * Verified outbound routing across the bridge subnet (`ping -c 3 1.1.1.1`), enabled `ufw` allowing `OpenSSH`, and transitioned to headless operation under the desk with no monitor, keyboard, or mouse attached[span_22](start_span)[span_22](end_span).
* **Issues & Fixes:**
  1. **Unreachable Host (`100%` packet loss / `Lost carrier`):**
     * **Root Cause:** Faulty Ethernet patch cable linking `mintbook` to the OptiPlex NIC[span_23](start_span)[span_23](end_span).
     * **Resolution:** Replaced the physical patch cable, renewed DHCP, and confirmed stable link carrier[span_24](start_span)[span_24](end_span).
  2. **Interrupted `apt` / `dpkg` Package Lock:**
     * **Root Cause:** Package manager was interrupted during an early system update cycle[span_25](start_span)[span_25](end_span).
     * **Resolution:** Repaired package configuration state via `sudo dpkg --configure -a` before completing `apt update && apt upgrade -y`[span_26](start_span)[span_26](end_span)[span_27](start_span)[span_27](end_span).

---

### Entry 03 — Tailscale Zero-Trust Mesh & Jellyfin Deployment
* **Nodes:** `optiplex-lab1`, `mintbook`, and 2024 M3 MacBook Air (Admin Workstation)[span_28](start_span)[span_28](end_span)[span_29](start_span)[span_29](end_span)
* **Objective:** Connect all nodes over an encrypted private overlay network with zero router port forwarding and deploy containerized media streaming[span_30](start_span)[span_30](end_span)[span_31](start_span)[span_31](end_span).
* **Configuration:**
  * Installed Tailscale across all three machines so SSH (`22/tcp`) and web UIs run exclusively over `tailscale0` (`<tailscale-ip>`)[span_32](start_span)[span_32](end_span)[span_33](start_span)[span_33](end_span).
  * Installed Docker Engine and the Docker Compose plugin on `optiplex-lab1`[span_34](start_span)[span_34](end_span)[span_35](start_span)[span_35](end_span).
  * Created persistent host bind-mount directories (`~/jellyfin/config`, `~/jellyfin/cache`, `~/jellyfin/media`) and deployed Jellyfin (`8096/tcp`) via `docker compose up -d`[span_36](start_span)[span_36](end_span)[span_37](start_span)[span_37](end_span).
* **Verification:** Confirmed remote SSH administration and Jellyfin playback from the M3 MacBook Air over Tailscale with the home router's port-forwarding table completely empty[span_38](start_span)[span_38](end_span)[span_39](start_span)[span_39](end_span).

---

### Entry 04 — Planned Power Outage Shutdown & Recovery Drill
* **Objective:** Safely power down all containers and Linux hosts prior to scheduled electrical work to prevent SQLite database corruption or filesystem issues[span_40](start_span)[span_40](end_span).
* **Shutdown Sequence Executed:**
  1. Stopped running containers cleanly on `optiplex-lab1`: `cd ~/jellyfin && docker compose down`[span_41](start_span)[span_41](end_span).
  2. Powered off the core server: `sudo shutdown -h now` (verified fans and power LED spun down completely)[span_42](start_span)[span_42](end_span).
  3. Powered off the companion bridge node (`mintbook`): `sudo shutdown -h now`[span_43](start_span)[span_43](end_span).
* **Recovery Verification:** Once power and home Wi-Fi were restored, powered on `mintbook` followed by `optiplex-lab1`, verified automatic Tailscale mesh reconnection, and confirmed containers returned to `Up` state cleanly[span_44](start_span)[span_44](end_span).

---

### Entry 05 — Observability Stack (Prometheus, Node Exporter & Grafana)
* **Node:** `optiplex-lab1`[span_45](start_span)[span_45](end_span)
* **Objective:** Deploy scalable host and container telemetry to track CPU, RAM, disk, and network utilization across the homelab[span_46](start_span)[span_46](end_span).
* **Configuration:**
  * Created a modular Compose stack under `~/monitoring/` running `prom/prometheus:latest` (`9090` internal, 14-day TSDB retention), `prom/node-exporter:latest` (`9100` internal with `/proc`, `/sys`, and `/` read-only mounts), and `grafana/grafana:latest` (`3000/tcp`)[span_47](start_span)[span_47](end_span).
  * Configured `prometheus.yml` (`15s` scrape interval) targeting `node-exporter:9100`[span_48](start_span)[span_48](end_span).
  * Connected Grafana to Prometheus (`http://prometheus:9090`) and imported **Node Exporter Full (Dashboard ID `1860`)**[span_49](start_span)[span_49](end_span).
* **Issues & Fixes:**
  1. **YAML Parse Error (`mapping values are not allowed in this context`):**
     * **Root Cause:** Line 1 of `~/monitoring/docker-compose.yml` inadvertently included the `cat <<'EOF'` shell redirect header above `services:`[span_50](start_span)[span_50](end_span).
     * **Resolution:** Inspected line numbers with `nl -ba`, removed the extraneous header line, validated syntax with `docker compose config > /dev/null`, and launched cleanly[span_51](start_span)[span_51](end_span).
  2. **Credential Hygiene:**
     * Rotated the initial Grafana admin password directly inside the Grafana web UI after first login so active credentials are not left in plain-text YAML files[span_52](start_span)[span_52](end_span).
