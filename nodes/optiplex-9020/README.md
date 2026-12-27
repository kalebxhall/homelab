# `optiplex-9020` *(Staged / Planned)*

**Role:** Planned dedicated Proxmox VE virtualization host and isolated cybersecurity/monitoring sandbox.

> [!NOTE]
> This node is **staged hardware only**—Proxmox VE and enterprise sandbox VMs have not been installed yet.

---

## Specs

| Component | Spec |
| :--- | :--- |
| Model | Dell OptiPlex 9020 |
| CPU | Intel Core i5-4570 (4th Gen vPro, 4 cores, 3.2 GHz, 84W TDP) |
| RAM | 24 GB DDR3 (2×4 GB + 2×8 GB; max 32 GB) |
| Storage | Existing HDD (pending SATA SSD boot drive) |
| GPU | Included low-profile AMD Radeon HD 8490 (`P/N 71219811H0G`) under evaluation for removal in favor of Intel HD 4600 (Quick Sync) |
| OS | Currently Linux Mint 22.3 (pending Proxmox VE conversion) |

---

## Planned Lab Design

- **Isolated enterprise sandbox:** Run multiple simulated enterprise user/workstation VMs inside Proxmox to practice controlled attack scenarios, log collection, and defensive monitoring.
- **SIEM / monitoring integration:** Migrate or expand the `siem-prep` stack into a dedicated VM (evaluating Wazuh / centralized syslog & alert routing) once provisioned.

---

## Planned Steps

- [ ] Install dedicated SATA SSD boot drive
- [ ] Provision Proxmox VE
- [ ] Build isolated internal network bridge / VLANs for sandbox VMs
- [ ] Deploy simulated enterprise user VMs + defensive monitoring / SIEM stack
