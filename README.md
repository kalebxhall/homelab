# Homelab Infrastructure

**Multi-node Linux homelab built on repurposed hardware, Docker Compose, and a zero-trust Tailscale mesh.**

Jump to [Architecture](#architecture) · [Hardware & Nodes](#hardware--nodes) · [Services](#services) · [Troubleshooting Highlights](#troubleshooting-highlights)

---

## Architecture

Services stay completely off the public internet—no router port forwarding is used. All administration and media streaming run over an encrypted WireGuard overlay mesh (`Tailscale`).

```mermaid
flowchart LR
    MBA["M3 MacBook Air<br/>(Admin Workstation · SSH)"] -- "Tailscale Mesh" --> MB["MacBook Pro 7,1 (mintbook)<br/>(Linux Mint · Secondary Lab Node & Uplink)"]
    MB -- "Ethernet Bridge" --> OPT["Dell OptiPlex 390 SFF (optiplex-lab1)<br/>(Ubuntu Server · Docker Engine)"]
    OPT --- JEL["Docker: Jellyfin<br/>(Mesh-Only Access)"]
    OPT --- MON["Docker: Prometheus & Grafana<br/>(Metrics & Dashboards)"]
```

---

## Hardware & Nodes

### OptiPlex 390

| Component | Spec |
|-----------|------|
| CPU | Intel Core i5-2400 (4 cores, 3.1 GHz, 95W TDP) |
| RAM | 8 GB DDR3 |
| Storage | 240 GB Kingston SSD (SATA) |
| OS | Ubuntu 26.04.1 LTS Server |

### Optiplex 9020 (New node not yet configured)

| Component | Spec |
|-----------|------|
| CPU | Intel Core i5-4570 (4 cores, 3.2 GHz, 84W TDP) |  
| RAM | 24 GB DDR3 ( 2 x 4 GB, 2 x 8GB, with plans to max out at 32GB) |
| Storage | Yet to confirm (HDD, but looking to replace for a SSD |
| OS | Currently running Linux Mint 22.3 (Will be converted into a Proxmox Node |


### MacBook Pro 7,1

| Component | Spec |
|-----------|------|
| CPU | Intel Core 2 Duo P8600 (2 cores, 2.6 GHz, 25W TDP) |  
| RAM | 4 GB DDR3 ( 2 x 2 GB plan to max out at 2 x 8 GB) |
| Storage | 250 GB Toshiba HDD (ATA) |
| OS | Linux Mint 22.3 |

---

## Services

| Service | Description |
|---------|-------------|
| Grafana | Dashboards, visualization |
| Docker | Container runtime & Docker Compose orchestration |
| Prometheus | Time-series metrics scraping & storage |
| Tailscale | WireGuard overlay mesh VPN |
| Jellyfin | Self-hosted streaming server |

---

## Troubleshooting Highlights

| Issue | Cause | Resolution |
|-------|-------|------------|
| OptiPlex unreachable (100% packet loss / Lost carrier) | Faulty Ethernet patch cable between MacBook Pro bridge and OptiPlex NIC | Replaced patch cable |
| Broadcom Wi-Fi unavailable on MacBook Pro after Linux Mint install | Proprietary wl driver needed offline installation and conflicting open-source modules blacklisted | Installed broadcom-sta-dkms / bcmwl-kernel-source offline and reloaded wl kernel module |
| Interrupted apt / dpkg lock on initial server setup | Package manager interrupted during early update cycle | Recovered package state with sudo dpkg --configure -a before installing Docker Engine |
