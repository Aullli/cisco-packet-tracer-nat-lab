# cisco-packet-tracer-nat-lab

Simulation of a NAT overload (PAT) network using Cisco Packet Tracer, with VLAN segmentation and outbound traffic filtering via ACL.

---

## Objectives

- Configure NAT overload (PAT) to allow multiple internal hosts to share a single public IP
- Segment internal network using VLANs (Users, Server, Admin)
- Apply Extended ACL to filter outbound traffic per VLAN
- Verify end-to-end connectivity from internal hosts to ISP

---

## Tools

| Tool | Version |
|------|---------|
| Cisco Packet Tracer | 8.x |
| Router | Cisco 2901 |
| Switch | Cisco 2960-24TT |

---

## Network Topology

![Topology](topology/topology.png)

| Segment | VLAN | Network | Gateway |
|---------|------|---------|---------|
| Users | 10 | 192.168.10.0/24 | 192.168.10.1 |
| Server | 20 | 192.168.20.0/24 | 192.168.20.1 |
| Admin | 30 | 192.168.30.0/24 | 192.168.30.1 |
| Router LAN | - | 192.168.50.0/24 | - |
| WAN (ISP) | - | 203.0.113.0/24 | 203.0.113.1 |

---

## VLAN Configuration

VLANs configured on Switch0 with 802.1Q trunking on Fa0/1 toward Router0.

![VLAN Brief](screenshots/vlan_trunk.png)

- VLAN 10 — Users → Fa0/2, Fa0/3
- VLAN 20 — Server → Fa0/4
- VLAN 30 — Admin → Fa0/5
- Trunk port Fa0/1 — allows VLAN 1, 10, 20, 30

---

## NAT Configuration

NAT overload (PAT) configured on Router0. Internal hosts share the public IP on GigabitEthernet0/1.

![NAT Section](screenshots/section_nat.png)

```
ip nat inside source list 1 interface GigabitEthernet0/1 overload
```

- `ip nat inside` — applied to subinterfaces facing internal VLANs
- `ip nat outside` — applied to Gi0/1 (WAN interface toward ISP)

### NAT Translation Table

![NAT Translation](screenshots/ip_nat_translation.png)

Internal hosts at `192.168.10.x` are translated to public IP `203.0.113.2` when reaching external destinations.

---

## Routing Table

![IP Route](screenshots/ip_route.png)

Default route configured:
```
ip route 0.0.0.0 0.0.0.0 203.0.113.1
```

All internal subnets directly connected via subinterfaces (router-on-a-stick).

---

## Access Control List (ACL)

Extended ACL `OUTBOUND-FILTER` applied to control outbound traffic per VLAN.

![Access List](screenshots/access_list.png)

| Rule | Action | Source | Destination | Port |
|------|--------|--------|-------------|------|
| 10 | permit | 192.168.10.0/24 | any | HTTP (80) |
| 20 | permit | 192.168.10.0/24 | any | HTTPS (443) |
| 30 | permit | 192.168.10.0/24 | any | DNS (53) |
| 40 | permit | 192.168.10.0/24 | any | ICMP echo |
| 50 | permit | any | 192.168.10.0/24 | ICMP echo-reply |
| 60-90 | permit | 192.168.20.0/24 | any | HTTP, HTTPS, DNS, ICMP |
| 100 | permit | 192.168.20.0/24 | any | ICMP echo |
| 110 | deny | any | any | - |

---

## Verification

Connectivity test from PC0 (VLAN 10) to ISP Router (203.0.113.1):

![Ping ISP](screenshots/ping_router_isp.png)

- Packets sent: 4
- Packets received: 4
- Packet loss: 0%

NAT translation confirmed active — internal IP `192.168.10.5` successfully translated to public IP `203.0.113.2`.

---

## Key Concepts

- **NAT Overload (PAT)** — Port Address Translation, many-to-one mapping using port numbers to differentiate sessions
- **Router-on-a-Stick** — Single physical interface with multiple subinterfaces for inter-VLAN routing
- **802.1Q Trunking** — Single trunk link carries traffic for multiple VLANs between switch and router
- **Standard ACL** — Used to define NAT source pool (which IPs get translated)
- **Extended ACL** — Used for granular traffic filtering based on source, destination, and protocol

---

## File Structure

```
cisco-packet-tracer-nat-lab/
├── README.md
├── topology/
│   ├── topology.png
│   └── nat.pkt
├── screenshots/
│   ├── ip_nat_translation.png
│   ├── access_list.png
│   ├── ip_route.png
│   ├── ping_router_isp.png
│   ├── section_nat.png
│   └── vlan_trunk.png
└── config/
    ├── router0.txt
    ├── router1.txt
    └── switch.txt
