# Two-Site Enterprise Network · FortiGate SD-WAN over 3× IPsec

![Network architecture](diagram/network-architecture.svg)

> **Interactive version:** open [`diagram/index.html`](diagram/index.html) (download, or via GitHub Pages) to hover devices and click **Fail ISP-A/B/C** - the inter-site traffic visibly re-routes to the next healthy tunnel.

A sanitized reference design of a two-office network I build and operate as a Sr. System & Network Administrator: a head office (SITE-1) and a branch (SITE-2), each with **three ISP uplinks**, connected by **three redundant IPsec tunnels** that FortiGate **SD-WAN** steers by link quality.

> ⚠️ **Lab / template repository.** All names, IPs and keys are placeholders (RFC1918 LAN, RFC5737 documentation WAN ranges). No employer or client configuration, credentials or data is included. Configs are written for FortiOS 7.2/7.4 and should be reviewed and tested in a lab before production use.

## Live traffic flows (animated in the diagram)

| Colour | Flow | Path / control |
|---|---|---|
| 🟢 Green | SITE-2 user → DC-01 (AD auth, DNS) | User VLAN → FW-SITE2 → IPsec **T1** → FW-SITE1 → server VLAN (moves to T2/T3 on failure) |
| 🟣 Purple | User → application server | VLAN 20 → FortiGate inter-VLAN policy (IPS/AV) → VLAN 10 |
| 🔵 Blue | Users → internet | VLAN 20 → FortiGate (web filter, SSL inspection) → ISP-A |
| 🟠 Orange | Guest Wi-Fi → internet | VLAN 60 → FortiGate → ISP-B only |
| 🔴 Red | Guest → internal LAN | **Denied** by explicit policy at the FortiGate |
| 🟡 Amber | CCTV cameras → NVR | Stays inside isolated VLAN 40 |
| 🩷 Pink | IP phones → IP-PBX | Voice VLAN 30 with QoS |
| 🟨 Yellow | Biometric device → attendance server | VLAN 40 → VLAN 10, single allowed service |

## What this shows

| Area | Design choice |
|---|---|
| WAN resilience | 3 ISPs per site, one IPsec tunnel per ISP pair (T1 ISP-A, T2 ISP-B, T3 ISP-C) |
| Site-to-site VPN | IKEv2, AES-256-GCM, DH groups 20/21, DPD on-idle, auto-negotiate |
| Path selection | SD-WAN zone `VPN-OVERLAY`, SLA health-check (latency 150 ms, jitter 30 ms, loss 2 %) with priority T1 > T2 > T3 |
| Fail-safe routing | Static route to the remote LAN via the SD-WAN zone, plus a blackhole route (distance 254) so traffic never leaks to the internet if all tunnels drop |
| Segmentation | VLANs for servers, users, voice, CCTV/biometric (IoT), corporate Wi-Fi, guest Wi-Fi and management |
| Guest isolation | Guest SSID on its own VLAN, internet only, explicit deny to internal and VPN |
| Wireless | Corporate SSID with WPA2/3-Enterprise; guest SSID with captive portal and client isolation |

## Topology summary

| | SITE-1 (Head office) | SITE-2 (Branch) |
|---|---|---|
| Firewall | FortiGate 100F | FortiGate 80F |
| LAN supernet | 10.10.0.0/16 | 10.20.0.0/16 |
| Core switching | Cisco CBS350 + PoE access | Cisco CBS350 + access switch |
| Servers | DC-01 / DC-02 (AD DS, DNS, DHCP), app servers, attendance server | DC-03 (AD replica, DNS) |
| Wireless | Wireless controller + 4 × Cisco Aironet 1850 | 2 × Grandstream GWN7605 |
| Other | CCTV NVR, biometric, IP-PBX, printers | CCTV NVR, biometric |

### VLAN plan (x = 10 for SITE-1, 20 for SITE-2)

| VLAN | Purpose | Subnet |
|---|---|---|
| 10 | Servers | 10.x.10.0/24 |
| 20 | Users (wired) | 10.x.20.0/24 |
| 30 | Voice / IP-PBX | 10.x.30.0/24 |
| 40 | CCTV · biometric (IoT) | 10.x.40.0/24 |
| 50 | Wi-Fi CORP | 10.x.50.0/24 |
| 60 | Wi-Fi GUEST (internet only) | 10.x.60.0/24 |
| 99 | Network management | 10.x.99.0/24 |

### IPsec tunnels

| Tunnel | SITE-1 WAN | SITE-2 WAN | Tunnel IPs | Role |
|---|---|---|---|---|
| T1 | wan1 · 203.0.113.10 | 203.0.113.50 | 169.254.1.1 ↔ .2 | Primary |
| T2 | wan2 · 198.51.100.10 | 198.51.100.50 | 169.254.2.1 ↔ .2 | Active / first failover |
| T3 | wan3 · 192.0.2.10 | 192.0.2.50 | 169.254.3.1 ↔ .2 | Backup |

## Repository layout

```
diagram/
  network-architecture.svg   animated diagram with live packet flows (renders on GitHub)
  network-architecture.png   static image for slides / documents
  index.html                 interactive page with ISP / tunnel failover simulator
configs/
  fw-site1-ipsec-sdwan.conf  FortiOS CLI template for SITE-1
  fw-site2-ipsec-sdwan.conf  mirrored template for SITE-2
runbooks/
  ipsec-troubleshooting.md   step-by-step VPN / SD-WAN troubleshooting
```

## How failover works

1. Each FortiGate pings the remote firewall's management IP over all three tunnels every second (`HC-SITE2` / `HC-SITE1`).
2. A tunnel that breaks the SLA (or misses 3 probes) is removed from the SD-WAN rule.
3. Traffic moves to the next healthy member in priority order T1 → T2 → T3, usually within a few seconds.
4. When the tunnel recovers for 5 consecutive probes it is re-added automatically.

## Skills demonstrated

FortiGate · IPsec IKEv2 · SD-WAN · Network segmentation (802.1Q VLANs) · Cisco CBS350 · Wireless (Aironet, Grandstream) · Firewall policy design · Network documentation

---
**Author:** Satyaban Choudhury · SC-200 · MD-102 · CCNA · Fortinet Certified Associate – Cybersecurity · [Portfolio](https://satyabanchoudhury.github.io/)
