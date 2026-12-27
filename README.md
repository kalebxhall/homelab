# Homelab Infrastructure

**Multi-node Linux homelab built on repurposed hardware, Docker Compose, and a private Tailscale mesh.**

Jump to [Architecture](#architecture) · [Nodes & Templates](#nodes--templates) · [Services & Status](#services--status) · [Troubleshooting Highlights](#troubleshooting-highlights) · [Build Log](./BUILD_LOG.md)

---

## Architecture

Services stay off the public internet with no intended router port forwarding. Administration and self-hosted apps run over an encrypted WireGuard overlay mesh (`Tailscale`).

```mermaid
flowchart LR
    MBA["M3 MacBook Air<br/>(Admin Workstation · SSH)"] -- "Tailscale Mesh" --> MB["MacBook Pro 7,1 (mintbook)<br/>(Linux Mint · Bridge & Companion)"]
    MB -- "Ethernet Bridge" --> OPT["Dell OptiPlex 390 SFF (optiplex-lab1)<br/>(Ubuntu Server · Docker Engine)"]
    OPT --- JEL["Jellyfin"]
    OPT --- MON["Monitoring & Uptime<br/>(Prometheus · Grafana · Node Exporter · Uptime Kuma)"]
    OPT --- SIEM["SIEM-Prep Stack<br/>(Dozzle · Alertmanager · syslog-ng)"]
    P90["Dell OptiPlex 9020<br/>(Staged · Planned Proxmox VE)"] -. "Planned" .- MBA
```

---

## Nodes & Templates

Each node has its own folder under [`nodes/`](./nodes/) with specs, host notes, and sanitized `.example` templates (no real secrets, `.env` files, or Tailscale IPs).

| Node | Folder | Role | Status |
| :--- | :--- | :--- | :--- |
| **`optiplex-390`** (`optiplex-lab1`) | [`nodes/optiplex-390/`](./nodes/optiplex-390/) | Dell OptiPlex 390 SFF — Ubuntu 26.04.1 LTS Server & Docker host | Active |
| **`mintbook`** | [`nodes/mintbook/`](./nodes/mintbook/) | MacBook Pro 7,1 — Linux Mint 22.3 bridge & companion node | Active |
| **`optiplex-9020`** | [`nodes/optiplex-9020/`](./nodes/optiplex-9020/) | Dell OptiPlex 9020 — staged for Proxmox VE sandbox | Staged / Planned |

**Cross-node runbooks:** [`runbooks/power-outage-drill.md`](./runbooks/power-outage-drill.md)

---

## Hardware & Nodes

### Active Nodes

#### `optiplex-lab1` — Dell OptiPlex 390 SFF *(Core Server)*

| Component | Spec |
| :--- | :--- |
| CPU | Intel Core i5-2400 (4 cores, 3.1 GHz, 95W TDP) |
| RAM | 8 GB DDR3 (2×4 GB) |
| Storage | 240 GB Kingston SATA SSD |
| OS | Ubuntu 26.04.1 LTS Server (headless) |

#### `mintbook` — MacBook Pro 7,1 *(Bridge & Companion Node)*

| Component | Spec |
| :--- | :--- |
| CPU | Intel Core 2 Duo P8600 (2 cores, 2.6 GHz, 25W TDP) |
| RAM | 4 GB DDR3 (2×2 GB; planned upgrade to 2×8 GB) |
| Storage | 250 GB Toshiba ATA HDD |
| OS | Linux Mint 22.3 (lid-closed, `ufw`, `ssh`, `xrdp`) |

### Staged / Planned Nodes

#### Dell OptiPlex 9020 *(Planned Proxmox VE Sandbox)*

| Component | Spec |
| :--- | :--- |
| CPU | Intel Core i5-4570 (4th Gen vPro, 4 cores, 3.2 GHz, 84W TDP) |
| RAM | 24 GB DDR3 (2×4 GB + 2×8 GB; max 32 GB) |
| Storage | Existing HDD (pending SATA SSD boot drive) |
| OS | Currently Linux Mint 22.3 (staged for Proxmox VE conversion) |

---

## Services & Status

| Stack / Component | Purpose | Node | Status |
| :--- | :--- | :--- | :--- |
| **Tailscale** | Zero-trust WireGuard overlay mesh (`<TAILSCALE_IP>`) | All active | Active |
| **Jellyfin** | Self-hosted media streaming | `optiplex-lab1` | Active |
| **Prometheus + Node Exporter** | Time-series host metrics & alert rules (14d retention) | `optiplex-lab1` | Active |
| **Grafana** | Metrics dashboards (`Node Exporter Full`, ID `1860`) | `optiplex-lab1` | Active |
| **Uptime Kuma** | Service uptime monitoring + Telegram alerts | `optiplex-lab1` | Active |
| **Dozzle** | Browser-based live container logs | `optiplex-lab1` | Active |
| **Alertmanager** | Alert routing linked to Prometheus over `siem-prep_default` | `optiplex-lab1` | Active |
| **syslog-ng** | Centralized syslog sink (`./logs/${HOST}.log`) | `optiplex-lab1` | Active |
| **Proxmox VE / SIEM VM** | Isolated enterprise-style lab sandbox | OptiPlex 9020 | Planned |

---

## Troubleshooting Highlights

| Issue | Cause | Resolution |
| :--- | :--- | :--- |
| OptiPlex unreachable (`100%` packet loss / `Lost carrier`) | Faulty Ethernet patch cable from `mintbook` bridge | Replaced patch cable and renewed DHCP |
| Broadcom Wi-Fi missing on `mintbook` after Mint install | Proprietary `wl` driver inactive; open-source module conflict | Installed `broadcom-sta-dkms` / `bcmwl-kernel-source` offline and reloaded `wl` |
| Interrupted `apt` / `dpkg` lock on initial setup | Package manager interrupted mid-update | Recovered with `sudo dpkg --configure -a` |
| Prometheus restart loop after adding `rules.yml` | Used `rule:` instead of `rules:` in `rulefmt.RuleGroup` | Fixed YAML key and validated with container health check |
| `Permission denied` reading `syslog-ng` logs | Container writes files as `root:root` (`-rw-------`) | Inspected via `sudo` (optional `perm(0644)` in `syslog-ng.conf`) |

> **Full Build History:** See [`BUILD_LOG.md`](./BUILD_LOG.md) for Entries 01–09 covering provisioning, outage recovery drills, RAM upgrades, and stack wiring.
