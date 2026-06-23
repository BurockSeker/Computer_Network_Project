# AGÜ Campus Network — Cisco Packet Tracer

A scalable and secure **campus network** designed and simulated in **Cisco Packet Tracer** for Abdullah Gül University, connecting the Main Campus (Sümer) and the Branch Campus (Mimar Sinan). The design follows a hierarchical model with segmented VLANs per faculty/unit, inter-VLAN routing via Router-on-a-Stick, RIPv2 between campuses, centralized DHCP, wireless access, and a layered security setup (SSH, ACLs, port security).

> Course project for **COMP308 – Computer Networks** · Instructor: Abdulkadir Köse

![Network Topology](images/topology.png)

---

## Highlights

- **Two-campus design** — Main Campus (Sümer) and Branch Campus (Mimar Sinan) linked over RIPv2
- **8 VLANs** segmenting student labs, IT services, faculties, administration, Teknopark, and companies
- **Router-on-a-Stick** inter-VLAN routing on router sub-interfaces
- **Centralized DHCP** for dynamic address allocation across departments
- **Wireless access points** per VLAN for department-level Wi-Fi coverage
- **Security hardening** — SSH remote access, Access Control Lists (ACLs), and switchport port security
- **Validated** with ping tests, DHCP lease checks, routing inspection, and unauthorized-access attempts

---

## Network Architecture

### Main Campus — Sümer

| Building     | VLAN | Department / Use                              |
| ------------ | ---- | --------------------------------------------- |
| Merkez Lab   | 10   | Student Labs                                  |
| Merkez Lab   | 20   | IT Department (DHCP, DNS, Web, Mail servers)  |
| Ambar        | 30   | Faculty of Art & Design                       |
| Ambar        | 40   | Faculty of Business                           |
| Çelik Bina   | 50   | Administration                                |
| Çelik Bina   | 60   | Faculty of Engineering                        |

### Branch Campus — Mimar Sinan

| Building   | VLAN | Department / Use   |
| ---------- | ---- | ------------------ |
| Teknopark  | 70   | Teknopark Admin    |
| Teknopark  | 100  | Companies          |

---

## IP Addressing & VLAN Plan

| VLAN | Department      | Subnet            | Addressing   |
| ---- | --------------- | ----------------- | ------------ |
| 10   | Student Labs    | 195.148.10.0/24   | Static       |
| 20   | IT Department   | 195.148.20.0/24   | Static       |
| 30   | Art & Design    | 195.148.30.0/24   | DHCP         |
| 40   | Business        | 195.148.40.0/24   | DHCP         |
| 50   | Administration  | 195.148.50.0/24   | DHCP         |
| 60   | Engineering     | 195.148.60.0/24   | DHCP         |
| 70   | Teknopark Admin | 195.148.70.0/24   | DHCP         |
| 100  | Companies       | 195.148.100.0/24  | DHCP         |

---

## Configuration Overview

- **VLAN & switching** — each building's switches separate trunk and access ports; VLANs are isolated and carried to the router over an 802.1Q trunk.
- **Inter-VLAN routing** — Router-on-a-Stick: one physical router interface with a sub-interface per VLAN acting as the default gateway.
- **RIPv2** — distributes routes between the Main and Branch campuses so all VLANs are mutually reachable (subject to ACLs).
- **DHCP** — servers in the IT VLAN (20) hand out addresses to the DHCP-enabled VLANs.
- **SSH** — switches/router are configured for encrypted remote management instead of Telnet.
- **Wireless** — each VLAN has its own access point for laptops/tablets.
- **ACLs** — VLAN 100 (Companies) is blocked from internal academic/IT VLANs; VLAN 70 (Teknopark Admin) is permitted only to specific services such as the web server.
- **Port security** — access ports in the student lab restrict which devices can connect, so unauthorized hosts are denied (including DHCP).

## Testing & Validation

The topology was verified through:

- **Ping tests** — intra-VLAN, inter-VLAN, and cross-campus (e.g. VLAN 10 → VLAN 100)
- **DHCP** — confirmed leases on DHCP-enabled VLANs
- **Port security** — authorized device allowed, unauthorized device blocked from DHCP
- **ACL checks** — confirmed Company VLAN restrictions and Teknopark Admin permissions

Full results, screenshots, and justifications are in the [project report](docs/Group20_CN_FinalProjectReport.pdf).

---

## Repository Structure

```
agu-campus-network/
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   ├── Group20_CN_FinalProjectReport.pdf    # report (viewable on GitHub)
│   └── Group20_CN_FinalProjectReport.docx   # editable source
├── simulation/
│   └── AGU_Campus_Network.pkt               # open in Cisco Packet Tracer
└── images/
    ├── topology.png                         # full network topology
    └── topology-detail.png                  # building-level detail
```

## How to Open the Simulation

1. Install **[Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer)** (free with a Cisco Networking Academy account). The file targets a recent Packet Tracer version (8.x recommended).
2. Open `simulation/AGU_Campus_Network.pkt`.
3. Use the **Simulation** mode to step through packets, or click any device → **CLI** to inspect the running configuration.

---

## Author

**Burak Şeker**

## License

Released under the [MIT License](LICENSE). This is academic coursework shared for educational and portfolio purposes.
