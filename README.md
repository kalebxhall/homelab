# Homelab Infrastructure

**Multi-node Linux homelab built on repurposed hardware, Docker Compose, and a zero-trust Tailscale mesh.**

Jump to [Architecture](#architecture) · [Hardware & Nodes](#hardware--nodes) · [Security Posture](#security-posture) · [Troubleshooting Highlights](#troubleshooting-highlights)

---

## Architecture

Services stay completely off the public internet—no router port forwarding is used[span_7](start_span)[span_7](end_span). All administration and media streaming run over an encrypted WireGuard overlay mesh (`Tailscale`)[span_8](start_span)[span_8](end_span).

```mermaid
flowchart LR
    MBA["M3 MacBook Air<br/>(Admin Workstation · SSH)"] -- "Tailscale Mesh" --> MB["2010 MacBook Pro (mintbook)<br/>(Linux Mint · Wi-Fi to Ethernet Bridge)"]
    MB -- "Ethernet Bridge" --> OPT["Dell OptiPlex 390 SFF (optiplex-lab1)<br/>(Ubuntu Server · Docker Engine)"]
    OPT --- JEL["Docker: Jellyfin<br/>(Mesh-Only Access)"]
