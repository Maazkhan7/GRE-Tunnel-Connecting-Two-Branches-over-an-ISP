<div align="center">

# 🚇 GRE Tunnel: Connecting Two Branches over an ISP
### Plain Routing vs NAT vs GRE – EVE-NG

![Cisco](https://img.shields.io/badge/Cisco-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![EVE-NG](https://img.shields.io/badge/EVE--NG-Lab-blue?style=for-the-badge)
![CCNP](https://img.shields.io/badge/Level-CCNP-orange?style=for-the-badge)
![GRE](https://img.shields.io/badge/VPN-GRE%20Tunnel-red?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

</div>

---

## 🎯 Project Overview

Two branches with private networks are connected through an ISP router. The lab sends the same kind of traffic in three ways and compares what the far router sees:

1. **Plain routing**: private addresses cross the ISP.
2. **NAT (PAT)**: the private source is hidden behind the public address.
3. **GRE tunnel**: private traffic is carried inside a packet between the two public addresses.

| Item | Detail |
|---|---|
| Platform | EVE-NG, Cisco IOL (IOS XE 17.18) |
| Devices | 3 routers, 2 switches, 4 VPCS |
| LAN design | Router-on-a-stick, two VLANs per branch |
| Tunnel | GRE, `10.1.1.0/30` |

## 🗺️ Topology

![Topology](topology.png)

| Device | Interface | Address |
|---|---|---|
| R1 (Branch-A) | E0/0 to ISP | 1.1.1.1 |
| R1 | E0/1.10 – VLAN 10 (HR) | 192.168.1.1/24 |
| R1 | E0/1.20 – VLAN 20 (SALES) | 192.168.2.1/24 |
| R1 | Tunnel0 | 10.1.1.1/30 |
| R3 (Branch-B) | E0/1 to ISP | 2.1.1.2/24 |
| R3 | E0/0.30 – VLAN 30 (MS) | 192.168.3.1/24 |
| R3 | E0/0.40 – VLAN 40 (CISCO) | 192.168.4.1/24 |
| R3 | Tunnel0 | 10.1.1.2/30 |

> 📝 The second command box in the diagram is labelled `R2`, but it is the configuration of **Router3**.

---

## ⚙️ Tunnel Configuration

```cisco
! R1
interface Tunnel0
 ip address 10.1.1.1 255.255.255.252
 tunnel source Ethernet0/0
 tunnel destination 2.1.1.2
 tunnel mode gre ip

! R3
interface Tunnel0
 ip address 10.1.1.2 255.255.255.252
 tunnel source Ethernet0/1
 tunnel destination 1.1.1.1
 tunnel mode gre ip
```

**Send the remote LANs into the tunnel** (static routes, as shown in the routing tables below):

```cisco
! R1
ip route 192.168.3.0 255.255.255.0 10.1.1.2

! R3
ip route 192.168.1.0 255.255.255.0 10.1.1.1
ip route 192.168.2.0 255.255.255.0 10.1.1.1
```

---

## 🧪 Testing

### Stage 1: Plain routing
![Plain routing](01-plain-routing.png)

VPC6 pings `192.168.3.1`. The ICMP debug on R3 shows the reply going to **192.168.1.2**, the PC's real private address. The ISP had to carry private addresses.

### Stage 2: NAT (PAT)
![NAT](02-nat-pat.png)

The same PC pings Branch-B again. R3 now replies to **1.1.1.1**. PAT hides the private source, but the two LANs no longer see each other's real addresses.

### Stage 3: OSPF neighbor over the tunnel
![OSPF over GRE](03-ospf-over-gre.png)

```text
%OSPF-5-ADJCHG: Process 1, Nbr 192.168.2.1 on Tunnel0 from LOADING to FULL, Loading Done
```

GRE carries **multicast**, so OSPF can form a neighbor through the ISP.

### Stage 4: Traffic through the tunnel
![Ping and trace over GRE](04-ping-trace-over-gre.png)

```text
VPCS> trace 192.168.3.1
 1   192.168.1.1
 2   *10.1.1.2
```

| Test | R3 replies to | TTL at the PC |
|---|---|---|
| Plain routing | 192.168.1.2 | 253 (two routers in the path) |
| NAT | 1.1.1.1 | 253 |
| **GRE** | 192.168.1.2 | **254** (the ISP hop is hidden) |

The branches see real private addresses again, while the outer packet that the ISP routes is `1.1.1.1 → 2.1.1.2`.

---

## ✅ Verification

| Screenshot | What it shows |
|---|---|
| ![](05-r1-route-tunnel.png) | R1: route to 192.168.3.0 via 10.1.1.2, Tunnel0 up/up, **MTU 1476** |
| ![](06-r1-interfaces.png) | R1: interface summary |
| ![](07-r3-route-tunnel.png) | R3: route to 192.168.1.0 via 10.1.1.1, Tunnel0 up/up |
| ![](08-r3-routing-table.png) | R3: full routing table |
| ![](09-r3-interfaces.png) | R3: interface summary |
| ![](10-sw1-vlans-trunk.png) | SW-1: VLANs 10 and 20, 802.1Q trunk |
| ![](11-sw2-vlans-trunk.png) | SW-2: VLANs 30 and 40, 802.1Q trunk |

The MTU is 1476 because GRE adds 24 bytes: a 20-byte outer IP header and a 4-byte GRE header.

---

## 🏆 Key Takeaways

1. GRE joins private networks over a public network without the ISP knowing their routes.
2. The tunnel needs only one thing from the ISP: reachability between the two public addresses.
3. GRE carries multicast, so routing protocols work over it.
4. ⚠️ **GRE does not encrypt.** Anyone in the path can read the inner packet. Real networks add IPsec.

## 🛠️ Troubleshooting

| Problem | Check |
|---|---|
| Tunnel is up/down | Is there a route to the tunnel destination? |
| Tunnel keeps flapping | The route to the tunnel destination is learned through the tunnel itself (recursive routing) |
| Ping works, large transfers fail | MTU: set `ip mtu 1400` and `ip tcp adjust-mss 1360` |

## 🚀 Possible Improvements

- Advertise the LANs with OSPF over the tunnel instead of static routes.
- Add GRE keepalives to detect a dead peer.
- Encrypt the tunnel: see [GRE over IPsec](https://github.com/Maazkhan7/GRE-over-IPsec-VPN-with-OSPF-and-Tunnel-Protection).

## 📁 Files

| File | Description |
|---|---|
| `topology.png` | Topology with command boxes |
| `01` – `11` `.png` | Test and verification screenshots |
| `gre-eve-ng-lab.zip` | EVE-NG lab export (topology only, no saved device configurations) |

---

<div align="center">

**Maaz Khan** · CCNA-Certified Network & NOC Engineer

[Portfolio](https://maazkhan7.github.io) · [More labs](https://github.com/Maazkhan7)

</div>
