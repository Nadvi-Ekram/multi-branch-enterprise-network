# Multi-Branch Enterprise Network Design

A six-branch enterprise network designed, built and verified in **Cisco Packet Tracer 9.0**. It covers VLSM address planning, DHCP, DNS and web hosting, OSPF dynamic routing, VLAN segmentation and NAT-PAT at the network edge.

![Topology overview](docs/images/topology-overview.png)

## Highlights

| Area | Implementation |
|------|----------------|
| Addressing | `10.15.0.0/23` split with VLSM into 18 subnets. 396 of 512 addresses are used and 116 are kept for growth |
| Core routing | Six Cisco 2911 routers in a ring, OSPF process 1, area 0, with equal-cost multipath across the ring |
| Host config | One DHCP server in each branch LAN (no relay needed) |
| Name services | Two DNS servers, each with A records for all six sites (`web1.com` to `web6.com`) |
| Web hosting | Six web servers, three in Data Center A (R1) and three in Data Center B (R6) |
| Segmentation | VLAN 10 Sales, VLAN 20 HR and VLAN 30 Admin across two 2960 switches over an 802.1Q trunk |
| Edge | PAT (NAT overload) on NAT-R1, translating `10.15.0.160/27` to `10.15.1.137` |

## Topology zones

- **Zone A: OSPF core.** A hexagonal ring of R1 to R6, each with its own branch LAN.
  ![OSPF core](docs/images/ospf-core-ring.png)
- **Zone B: VLANs.** Two switches with three colour-coded VLAN groups.
  ![VLAN zone](docs/images/vlan-zone.png)
- **Zone C: NAT-PAT.** An inside private network and an outside network.
  ![NAT-PAT zone](docs/images/nat-pat-zone.png)

## Addressing summary

| Network | Prefix | Network address | Gateway |
|---|---|---|---|
| R1 LAN (Data Center A) | /26 | 10.15.0.0 | 10.15.0.1 |
| VLAN 10 Sales | /26 | 10.15.0.64 | Layer 2 only |
| R2 LAN | /27 | 10.15.0.128 | 10.15.0.129 |
| NAT inside LAN | /27 | 10.15.0.160 | 10.15.0.161 |
| R3 LAN | /27 | 10.15.0.192 | 10.15.0.193 |
| VLAN 20 HR | /27 | 10.15.0.224 | Layer 2 only |
| R4 LAN | /27 | 10.15.1.0 | 10.15.1.1 |
| NAT outside LAN | /27 | 10.15.1.32 | 10.15.1.33 |
| R5 LAN | /28 | 10.15.1.64 | 10.15.1.65 |
| R6 LAN (Data Center B) | /28 | 10.15.1.80 | 10.15.1.81 |
| VLAN 30 Admin | /28 | 10.15.1.96 | Layer 2 only |
| Core ring links (6) | /30 | 10.15.1.112 to 10.15.1.135 | n/a |
| NAT link | /30 | 10.15.1.136 | n/a |

The full plan, the verification screenshots and the design discussion are in the [project report](report/Multi-Branch_Enterprise_Network_Report.pdf).

## Repository layout

```
├── packet-tracer/   Multi-Branch_Enterprise.pkt  (open with Packet Tracer 9.0+)
├── configs/         Running configs of every router and VLAN switch
├── report/          Full technical report (PDF)
└── docs/images/     Topology screenshots
```

## How to use

1. Open `packet-tracer/Multi-Branch_Enterprise.pkt` in Cisco Packet Tracer 9.0 or newer.
2. The host PCs use DHCP. If a PC shows no address, open **Desktop → IP Configuration** and switch it to DHCP again.
3. Things to try:
   - `ping 10.15.1.10` from a PC in the R1 LAN to test OSPF reachability across the ring.
   - `http://web4.com` in any PC's web browser to test DNS and HTTP.
   - `show ip route` on R1 to see the two equal-cost paths to `10.15.1.0/27`.
   - `show ip nat translations` on NAT-R1 right after pinging `10.15.1.34` from `10.15.0.162`.

## Tools

Cisco Packet Tracer 9.0 · Cisco 2911 routers · Cisco 2960-24TT switches · PC-PT · Server-PT
