# `mintbook` (MacBook Pro 7,1)

**Role:** Active companion Linux Mint node, lid-closed utility box, and Wi-Fi-to-Ethernet uplink bridge for `optiplex-390`.

---

## Specs

| Component | Spec |
| :--- | :--- |
| Model | MacBook Pro 7,1 (2010) |
| CPU | Intel Core 2 Duo P8600 (2 cores, 2.6 GHz, 25W TDP) |
| RAM | 4 GB DDR3 (2×2 GB; planned upgrade to 2×8 GB) |
| Storage | 250 GB Toshiba ATA HDD |
| OS | Linux Mint 22.3 |
| Services | `openssh-server` (`22/tcp`), `xrdp` (`3389/tcp`), `ufw` (`default deny incoming`), Tailscale (`<TAILSCALE_IP>`) |

---

## Key Host Configuration

- **Lid-closed operation:** Cinnamon Power Management + `/etc/systemd/logind.conf`:
  - `HandleLidSwitch=ignore`
  - `HandleLidSwitchExternalPower=ignore`
- **Wi-Fi-to-Ethernet bridge:** Internet Connection Sharing bridging wireless uplink out over `enp3s0` to `optiplex-390`.
- **Broadcom Wi-Fi fix:** Installed `broadcom-sta-dkms` / `bcmwl-kernel-source` offline, blacklisted conflicting open-source modules, and reloaded the `wl` kernel module.
- **Planned:** Install `node_exporter` and uncomment the `mintbook` scrape job in `nodes/optiplex-390/stacks/monitoring/prometheus.example.yml`.
