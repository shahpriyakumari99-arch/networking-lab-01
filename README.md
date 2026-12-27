# Networking Lab 01 — ARP & TCP Three-Way Handshake Analysis

![Platform](https://img.shields.io/badge/Platform-Kali%20Linux-blue)
![Tool](https://img.shields.io/badge/Tool-Wireshark-1679A7)
![Focus](https://img.shields.io/badge/Focus-Networking%20%7C%20SOC-green)

## Objective

Capture and analyze live network traffic using Wireshark to verify:
1. **ARP (Address Resolution Protocol)** — How IP addresses are resolved to MAC addresses on a local subnet.
2. **TCP Three-Way Handshake & Teardown** — Connection establishment (`SYN → SYN-ACK → ACK`) and graceful termination (`FIN → ACK → FIN → ACK`).

---

## Lab Environment

| Component | Details |
| :--- | :--- |
| **OS** | Kali Linux 2025.3 (VirtualBox) |
| **Network Mode** | Bridged Adapter (`eth0`) + Host-Only (`eth1`) |
| **Primary Interface (`eth0`)** | IP: `192.168.0.13` / MAC: `08:00:27:29:90:25` |
| **Secondary Interface (`eth1`)** | IP: `192.168.56.101` / MAC: `08:00:27:04:50:25` |
| **Default Gateway** | `192.168.0.1` (ZTE Router, MAC: `5c:7d:ae:c5:e1:a3`) |
| **Tools Used** | Wireshark, `ifconfig`, `ip route`, `curl` |

### Interface & Routing Verification
![ifconfig output](screenshots/01a-ifconfig.png)
![ip route output](screenshots/01b-iproute.png)

*Command outputs confirm `eth0` is on `192.168.0.0/24` with default gateway `192.168.0.1`.*

---

## Part 1: ARP — IP to MAC Resolution

### Wireshark Filter
```text
arp
