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
```

### Key Observations

- **ARP Request (Broadcast):**
  - Frame: `Who has 192.168.0.147? Tell 192.168.0.1`
  - Destination MAC: `ff:ff:ff:ff:ff:ff` (Broadcast)
  - Source MAC: `5c:7d:ae:c5:e1:a3` (`zte_c5:e1:a3` — Router)
- **ARP Reply (Unicast):**
  - Frame 2922: `192.168.0.179 is at b4:b5:d6:89:60:81`
  - Source MAC: `b4:b5:d6:89:60:81` (`ChongqingFug_89:60...`)
  - Destination MAC: `5c:7d:ae:c5:e1:a3` (sent directly back to the router)

### Wireshark Proof
![ARP Capture](screenshots/02-arp-capture.png)

### Concepts Confirmed
- ARP resolves **IP → MAC** strictly on the local broadcast domain.
- Request = **Broadcast** (target MAC unknown).
- Reply = **Unicast** (direct to the requester).
- Hosts and routers maintain independent ARP caches.
- `ip route` confirmed the default route: `default via 192.168.0.1 dev eth0`.

---

## Part 2: TCP Three-Way Handshake & Teardown

### Wireshark Filter
```text
ip.addr == 192.168.0.13 && tcp.port == 80
```

### Traffic Generation
```bash
curl -I https://example.com
```
![curl output](screenshots/04-curl-test.png)

### Captured Packet Sequence

| Frame | Direction | Ports | Flags | Seq / Ack | Meaning |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **58695** | Client → Server | `40952 → 80` | `SYN` | Seq=0, Ack=0 | Client initiates connection |
| **58710** | Server → Client | `80 → 40952` | `SYN, ACK` | Seq=0, Ack=1 | Server accepts |
| **58711** | Client → Server | `40952 → 80` | `ACK` | Seq=1, Ack=1 | Handshake complete |
| **58712** | Client → Server | `40952 → 80` | `PSH, ACK` | HTTP GET | Data transfer |
| **58749** | Server → Client | `80 → 40952` | `PSH, ACK` | HTTP 200 OK | Server response |
| **58751** | Client → Server | `40952 → 80` | `FIN, ACK` | Seq=377, Ack=311 | Client initiates close |
| **58752** | Server → Client | `80 → 40952` | `ACK` | Seq=311, Ack=369 | Server ACKs FIN |
| **58753** | Server → Client | `80 → 40952` | `FIN, ACK` | Seq=311, Ack=377 | Server closes |
| **58756** | Client → Server | `40952 → 80` | `ACK` | Seq=369, Ack=378 | Connection closed |

### Wireshark Proof
![TCP Handshake](screenshots/03-tcp-handshake.png)

### Ethernet & IP Layer Proof (Frame 58695)
- **Source MAC:** `08:00:27:29:90:25` (Kali `eth0`)
- **Destination MAC:** `5c:7d:ae:c5:e1:a3` (ZTE Router)
- **Source IP:** `192.168.0.13` (Kali)
- **Destination IP:** `146.75.73.91` (External Web Server)

> **Why the MAC and IP differ:** The destination IP stays constant end-to-end, but the destination MAC belongs to the default gateway (router) because the web server is outside the local subnet. The router will re-encapsulate the packet with a new MAC at each hop.

---

## Summary & Key Takeaways

- **ARP** = IP → MAC on the local subnet (broadcast request, unicast reply).
- **TCP Handshake** = `SYN → SYN-ACK → ACK`.
- **TCP Teardown** = `FIN → ACK → FIN → ACK`.
- **Layer 2 vs Layer 3:** Destination IP remains end-to-end; destination MAC changes hop-by-hop.
- **Bridged Mode** is required in VirtualBox so Kali can observe real LAN ARP broadcasts (NAT/Host-Only would hide them).
- **Useful Wireshark Filters:**
  - `arp`
  - `tcp.flags.syn == 1`
  - `ip.addr == 192.168.0.13 && tcp.port == 80`

---

## LinkedIn Post (Optional Share)

> **Lab 01 — Network Traffic Analysis with Wireshark**
>
> Today I captured and analyzed real network traffic on my local LAN using Wireshark:
>
> - **ARP** — confirmed IP → MAC resolution (broadcast request, unicast reply)
> - **TCP Three-Way Handshake** — `SYN → SYN-ACK → ACK`, plus graceful teardown (`FIN → ACK → FIN → ACK`)
> - **Ethernet Layer Proof** — destination MAC was the router's MAC because the server was on a different network, while the destination IP stayed the same end-to-end
>
> **Tools:** Wireshark, `ifconfig`, `ip route`, `curl`
>
> Building my SOC foundation one lab at a time.
> `#cybersecurity #networking #SOC #Wireshark #TCP #ARP`
