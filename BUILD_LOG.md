# Homelab Build & Troubleshooting Log

Chronological record of hardware provisioning, network bridging, container deployments, monitoring, and fault resolutions across `optiplex-lab1` and `mintbook`.

Jump to [Entry 01: MintBook Pro Bring-Up](#entry-01--mintbook-pro-bring-up-network-bridge--headless-config) · [Entry 02: OptiPlex 390 Server](#entry-02--optiplex-390-ubuntu-server-provisioning--link-recovery) · [Entry 03: Tailscale & Jellyfin](#entry-03--tailscale-zero-trust-mesh--jellyfin-deployment) · [Entry 04: Outage Maintenance Drill](#entry-04--planned-power-outage-shutdown--recovery-drill) · [Entry 05: Prometheus & Grafana](#entry-05--observability-stack-prometheus-node-exporter--grafana) · [Entry 06: Uptime Kuma & RAM Upgrade](#entry-06--uptime-kuma-deployment--optiplex-lab1-memory-upgrade) · [Entry 07: OptiPlex 9020 Node Addition](#entry-07--new-node-addition-dell-optiplex-9020-proxmox-staging) · [Entry 08: SIEM-Prep Stack](#entry-08--siem-prep-stack-dozzle-alertmanager-syslog-ng) · [Entry 09: Prometheus Rules & Alertmanager Link](#entry-09--prometheus-rules-target-alerts--alertmanager-network-link)

---

### Entry 01 — MintBook Pro Bring-Up, Network Bridge & Headless Config
* **Node:** MacBook Pro 7,1 (`mintbook` — Core 2 Duo P8600, 4 GB DDR3, Linux Mint 22.3)
* **Objective:** Repurpose an older MacBook Pro into a lid-closed Linux lab node, remote desktop utility box, and Wi-Fi-to-Ethernet uplink for the core server.
* **Configuration:**
  * Configured Cinnamon Power Management and `/etc/systemd/logind.conf` (`HandleLidSwitch=ignore` and `HandleLidSwitchExternalPower=ignore`) so the system stays awake and connected with the lid shut.
  * Enabled `openssh-server` (`22/tcp`) and `xrdp` (`3389/tcp`) for remote CLI and GUI access, locked down with `ufw` (`default deny incoming`).
  * Configured Internet Connection Sharing to bridge wireless connectivity out over the Ethernet interface (`enp3s0`).
* **Issue & Fix — Broadcom Wi-Fi Driver Unavailable After Install:**
  * **Symptom:** Wireless interface was missing after installing Linux Mint.
  * **Root Cause:** Proprietary Broadcom STA driver was not active out of the box and conflicted with open-source kernel modules.
  * **Resolution:** Installed `broadcom-sta-dkms` / `bcmwl-kernel-source` offline, blacklisted conflicting modules, and reloaded the `wl` kernel module.

---

### Entry 02 — OptiPlex 390 Ubuntu Server Provisioning & Link Recovery
* **Node:** Dell OptiPlex 390 SFF (`optiplex-lab1` — Core i5-2400, 4 GB DDR3, 240 GB Kingston SSD, Ubuntu 26.04.1 LTS Server)
* **Objective:** Install a headless Linux server OS on bare metal, establish network connectivity via `mintbook`, and apply baseline firewall hardening.
* **Configuration:**
  * Installed Ubuntu 26.04.1 LTS Server onto the internal 240 GB SATA SSD.
  * Verified outbound routing across the bridge subnet (`ping -c 3 1.1.1.1`), enabled `ufw` allowing `OpenSSH`, and transitioned to headless operation under the desk with no monitor, keyboard, or mouse attached.
* **Issues & Fixes:**
  1. **Unreachable Host (`100%` packet loss / `Lost carrier`):**
     * **Root Cause:** Faulty Ethernet patch cable linking `mintbook` to the OptiPlex NIC.
     * **Resolution:** Replaced the physical patch cable, renewed DHCP, and confirmed stable link carrier.
  2. **Interrupted `apt` / `dpkg` Package Lock:**
     * **Root Cause:** Package manager was interrupted during an early system update cycle.
     * **Resolution:** Repaired package configuration state via `sudo dpkg --configure -a` before completing `apt update && apt upgrade -y`.

---

### Entry 03 — Tailscale Zero-Trust Mesh & Jellyfin Deployment
* **Nodes:** `optiplex-lab1`, `mintbook`, and 2024 M3 MacBook Air (Admin Workstation)
* **Objective:** Connect all nodes over an encrypted private overlay network with zero router port forwarding and deploy containerized media streaming.
* **Configuration:**
  * Installed Tailscale across all three machines so SSH (`22/tcp`) and web UIs run exclusively over `tailscale0` (`<TAILSCALE_IP>`).
  * Installed Docker Engine and the Docker Compose plugin on `optiplex-lab1`.
  * Created persistent host bind-mount directories (`~/jellyfin/config`, `~/jellyfin/cache`, `~/jellyfin/media`) and deployed Jellyfin (`8096/tcp`) via `docker compose up -d`.
* **Verification:** Confirmed remote SSH administration and Jellyfin playback from the M3 MacBook Air over Tailscale with the home router's port-forwarding table completely empty.

---

### Entry 04 — Planned Power Outage Shutdown & Recovery Drill
* **Objective:** Safely power down all containers and Linux hosts prior to scheduled electrical work to prevent SQLite database corruption or filesystem issues.
* **Shutdown Sequence Executed:**
  1. Stopped running containers cleanly on `optiplex-lab1`: `cd ~/jellyfin && docker compose down`.
  2. Powered off the core server: `sudo shutdown -h now` (verified fans and power LED spun down completely).
  3. Powered off the companion bridge node (`mintbook`): `sudo shutdown -h now`.
* **Recovery Verification:** Once power and home Wi-Fi were restored, powered on `mintbook` followed by `optiplex-lab1`, verified automatic Tailscale mesh reconnection, and confirmed containers returned to `Up` state cleanly.

---

### Entry 05 — Observability Stack (Prometheus, Node Exporter & Grafana)
* **Node:** `optiplex-lab1`
* **Objective:** Deploy scalable host and container telemetry to track CPU, RAM, disk, and network utilization across the homelab.
* **Configuration:**
  * Created a modular Compose stack under `~/monitoring/` running `prom/prometheus:latest` (`9090` internal, 14-day TSDB retention), `prom/node-exporter:latest` (`9100` internal with `/proc`, `/sys`, and `/` read-only mounts), and `grafana/grafana:latest` (`3000/tcp`).
  * Configured `prometheus.yml` (`15s` scrape interval) targeting `node-exporter:9100`.
  * Connected Grafana to Prometheus (`http://prometheus:9090`) and imported **Node Exporter Full (Dashboard ID `1860`)**.
* **Issues & Fixes:**
  1. **YAML Parse Error (`mapping values are not allowed in this context`):**
     * **Root Cause:** Line 1 of `~/monitoring/docker-compose.yml` inadvertently included the `cat <<'EOF'` shell redirect header above `services:`.
     * **Resolution:** Inspected line numbers with `nl -ba`, removed the extraneous header line, validated syntax with `docker compose config > /dev/null`, and launched cleanly.
  2. **Credential Hygiene:**
     * Rotated the initial Grafana admin password directly inside the Grafana web UI after first login so active credentials are not left in plain-text YAML files.

---

### Entry 06 — Uptime Kuma Deployment & `optiplex-lab1` Memory Upgrade
* **Node:** `optiplex-lab1` (Dell OptiPlex 390 SFF — Core i5-2400, upgraded to 8 GB DDR3 [2×4 GB], 240 GB Kingston SSD, Ubuntu 26.04.1 LTS Server)
* **Objective:** Deploy lightweight service uptime monitoring in Docker and expand host memory capacity on the core server.
* **Configuration:**
  * Deployed **Uptime Kuma** in Docker with persistent host storage mounted to `/app/data` (default embedded SQLite database, `kuma.db`).
  * Configured Telegram alert routing to the dedicated `uptime-alerts` topic via group chat ID and `message_thread_id`.
  * Upgraded `optiplex-lab1` RAM from 4 GB (1×4 GB) to **8 GB DDR3 (2×4 GB)** and verified memory recognition via `free -h` and container status via `docker ps`.
* **Operational Notes:**
  * Containers are stopped cleanly via `docker compose down` prior to offline database backups or host shutdowns to prevent SQLite corruption.

---

### Entry 07 — New Node Addition: Dell OptiPlex 9020 (Proxmox Staging)
* **Node:** Dell OptiPlex 9020 (4th Gen Intel Core i5 vPro, 8 GB DDR3 [2×4 GB] base, Linux Mint pre-installed, AMD Radeon HD 8490 1 GB DDR3)
* **Objective:** Add a third hardware node to the homelab to serve as a dedicated Proxmox virtualization host alongside `optiplex-lab1` and `mintbook`.
* **Hardware Staging:**
  * Installed `2×8 GB` DDR3 sticks alongside the existing `2×4 GB` sticks to bring the node to **24 GB total RAM** in matched dual-channel slots (with 1×4 GB spare set aside).
  * Identified included low-profile **AMD Radeon HD 8490** (`P/N 71219811H0G`) for evaluation/removal in favour of integrated Intel HD Graphics 4600 (Intel Quick Sync) to reduce idle power draw.
  * Pending dedicated SATA SSD boot drive installation and Proxmox VE OS provisioning.

---

### Entry 08 — SIEM-Prep Stack (`dozzle`, `alertmanager`, `syslog-ng`)
* **Node:** `optiplex-lab1` (Dell OptiPlex 390 SFF — Ubuntu 26.04.1 LTS Server, 8 GB DDR3, 240 GB SSD)
* **Objective:** Stand up lightweight, portable log-viewing, alert-routing, and syslog-sink containers in an isolated `~/siem-prep/` Compose stack ahead of a future Proxmox / SIEM VM migration.
* **Configuration:**
  * Deployed `amir20/dozzle:latest` (`8080/tcp`) for browser-based live container log inspection.
  * Deployed `quay.io/prometheus/alertmanager:latest` (`127.0.0.1:9093/tcp`) with placeholder webhook routing (`alertmanager.yml`).
  * Deployed `balabit/syslog-ng:latest` (`514/udp+tcp`) writing incoming host logs to `./logs/${HOST}.log`.
* **Verification & Issue:**
  * Confirmed all three containers reached healthy/up states, Alertmanager `/healthy` returned `OK`, and a `logger` smoke test created `~/siem-prep/logs/optiplex-lab1.log`.
  * Hit `Permission denied` reading `optiplex-lab1.log` as a non-root user because the container creates files as `root:root` (`-rw-------`); resolved via `sudo` inspection (with optional `perm(0644)` in `syslog-ng.conf` for non-sudo reads).

---

### Entry 09 — Prometheus Rules, Target Alerts & Alertmanager Network Link
* **Node:** `optiplex-lab1` (Dell OptiPlex 390 SFF — Ubuntu 26.04.1 LTS Server, 8 GB DDR3, 240 GB SSD)
* **Objective:** Connect `~/monitoring/` Prometheus to `~/siem-prep/` Alertmanager over a shared Docker network, load alert rules, and verify API/health endpoints.
* **Configuration:**
  * Added `alerting` (`alertmanager:9093`) and `rule_files` (`/etc/prometheus/rules.yml`) to `~/monitoring/prometheus.yml`.
  * Mounted `./rules.yml` into `prometheus` and attached the service to the external `siem-prep_default` network in `~/monitoring/docker-compose.yml`.
  * Created `~/monitoring/rules.yml` with `RootDiskSpaceLow` (root filesystem under 15% free for 5m) and `ScrapeTargetDown` (`up == 0` for 2m).
* **Issues & Fixes:**
  1. **Prometheus Restart Loop on `rules.yml` Parse Error:**
     * **Symptom:** `prometheus` entered `Restarting` after `docker compose up -d` with `field rule not found in type rulefmt.RuleGroup`.
     * **Root Cause:** Line 3 of `~/monitoring/rules.yml` used singular `rule:` instead of `rules:`.
     * **Resolution:** Updated `rules.yml` to `rules:`, restarted `prometheus`, and verified via `docker exec prometheus wget -qO- http://alertmanager:9093/-/healthy` returned `OK`.
  2. **Empty Host `curl` Checks on Prometheus API:**
     * **Symptom:** `curl -s http://127.0.0.1:9090/api/v1/rules` returned nothing from the host shell.
     * **Root Cause:** `prometheus` does not publish port `9090` to the host; it is only reachable on the internal Docker networks.
     * **Resolution:** Queried the API inside the container with `docker exec prometheus wget -qO-`, confirming both `"RootDiskSpaceLow"` and `alertmanager:9093`.
