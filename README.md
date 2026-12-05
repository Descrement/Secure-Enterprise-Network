# Secure-Enterprise-Network

Two-site enterprise network (Head Office and Branch Office) built in GNS3 with Cisco IOSv and IOSvL2.

**Jump to:** [Overview](#overview) · [Topology](#topology) · [Project status](#project-status) · [Network design](#network-design) · [How I built it](#how-i-built-it) · [Verification](#verification) · [Troubleshooting](#troubleshooting) · [What I learned](#what-i-learned) · [Repository structure](#repository-structure)

---

## Overview

Design and build a small enterprise network that connects a Head Office to a Branch Office, with segmented VLANs, centralized DHCP and DNS, internet access through NAT, and basic security.

| | |
|---|---|
| **Sites** | Head Office (HQ) and Branch Office |
| **VLANs** | 10 Server, 20 Staff, 30 Staff (Branch), 99 Management |
| **Devices** | 2 routers (IOSv), 2 switches (IOSvL2), 1 Docker server, 1 admin PC, 4 PCs (VPCS) |
| **Tools** | GNS3, Cisco IOSv 15.9(3)M6, Cisco IOSvL2 [version], VPCS, Docker |

**Technologies**

- **Done:** `VLANs` `802.1Q trunking` `inter-VLAN routing` `NAT/PAT`
- **In progress:** [`DHCP relay`] [`OSPF`] [`ACLs`] [`SSH`] [`port security`]

---

## Topology

![Network topology](topology/topology.png)

---

## Project status

| Step | Task | Status |
|:---:|---|:---:|
| 1 | Hostnames, IP addresses, DNS lookup disabled | ✅ Done |
| 2 | VLANs and access ports | ✅ Done |
| 3 | Trunk and inter-VLAN routing | ✅ Done |
| 4 | NAT/PAT on R1 | ✅ Done |
| 5 | DHCP and DNS with relay | ⬜ Planned |
| 6 | OSPF | ⬜ Planned |
| 7 | ACLs and hardening | ⬜ Planned |

---

## Network design

### VLAN plan

| VLAN | Name | Subnet | Site |
|:---:|---|---|---|
| 10 | Server | 10.1.10.0/24 | HQ |
| 20 | Staff | 10.1.20.0/24 | HQ |
| 99 | Management | 10.1.99.0/24 | HQ |
| 30 | Staff | 10.2.30.0/24 | Branch |
| 99 | Management | 10.2.99.0/24 | Branch |

### IP address table

| Device | Interface | IP address | Prefix | Default gateway | Notes |
|---|---|---|:---:|---|---|
| R1 | Gi0/0 | DHCP | - | - | Outside (NAT1) |
| R1 | Gi0/1 | no IP | - | - | 802.1Q trunk to SW1 (VLAN 10, 20, 99) |
| R1 | Gi0/1.10 | 10.1.10.1 | /24 | - | VLAN 10 gateway |
| R1 | Gi0/1.20 | 10.1.20.1 | /24 | - | VLAN 20 gateway |
| R1 | Gi0/1.99 | 10.1.99.1 | /24 | - | VLAN 99 gateway |
| R1 | Gi0/2 | 10.0.0.1 | /30 | - | WAN to R2 |
| R2 | Gi0/2 | 10.0.0.2 | /30 | - | WAN to R1 |
| R2 | Gi0/0 | no IP | - | - | 802.1Q trunk to SW2 (VLAN 30, 99) |
| R2 | Gi0/0.30 | 10.2.30.1 | /24 | - | VLAN 30 gateway |
| R2 | Gi0/0.99 | 10.2.99.1 | /24 | - | VLAN 99 gateway |
| SW1 | Vlan99 | 10.1.99.2 | /24 | 10.1.99.1 | Management |
| SW2 | Vlan99 | 10.2.99.2 | /24 | 10.2.99.1 | Management |
| Server | eth0 | 10.1.10.10 | /24 | 10.1.10.1 | DHCP and DNS |
| Admin | e0 | 10.1.99.10 | /24 | 10.1.99.1 | Management PC |
| PC1-PC4 | e0 | DHCP | - | From DHCP | Addresses from the Server |

---

## How I built it

Each step has a goal, then the commands and screenshots. Click a heading to expand it.

### Step 1: Hostnames, IP addresses and DNS lookup

> **Goal:** give every device a name and an address, and stop the CLI from hanging on typos.

<details>
<summary><b>Hostname</b> (repeat on every router and switch with its own name)</summary>

```
enable
configure terminal
hostname R1
end
```

- `enable` enters privileged EXEC mode (the prompt ends with `#`).
- `configure terminal` enters global configuration mode.
- `hostname R1` sets the device name.
- `end` returns to privileged EXEC mode.

![Hostname set on R1](screenshots/01-hostname.png)

</details>

<details>
<summary><b>IP address</b> (example: the R1 WAN link; repeat for every routed interface in the table)</summary>

```
enable
configure terminal
interface gigabitethernet 0/2
ip address 10.0.0.1 255.255.255.252
no shutdown
exit
```

- `interface gigabitethernet 0/2` selects the interface to configure.
- `ip address` sets the IP address and subnet mask.
- `no shutdown` brings the interface up.
- `exit` returns to global configuration mode.

![R1 Gi0/2 address](screenshots/02-ip-address.png)

</details>

<details>
<summary><b>Static IP for the Server</b> (Docker/Ubuntu node, so it uses Linux commands, not IOS)</summary>

```
ip addr add 10.1.10.10/24 dev eth0
ip link set eth0 up
ip route add default via 10.1.10.1
```

- `ip addr add` assigns the address and prefix to `eth0`. Write `10.1.10.10/24` with no space before `/24`, and name the interface with `dev eth0`.
- `ip link set eth0 up` brings the interface up.
- `ip route add default via` sets the default gateway (R1's VLAN 10 sub-interface).

> [!NOTE]
> These commands are lost when the node restarts. This image does not have `ifupdown` installed (`ifup: command not found`), so the file `/etc/network/interfaces` is not read. Run the three commands again after each start. Check with `ip a` and `ip route`.

![Server static IP](screenshots/07-ip-server.png)

</details>

<details>
<summary><b>Disable DNS lookup</b> (stops the CLI from trying to resolve a mistyped command as a hostname)</summary>

```
enable
configure terminal
no ip domain-lookup
end
write memory
```

`write memory` saves the running config (in RAM) to the startup config (in NVRAM), so it survives a reboot.

![DNS lookup disabled](screenshots/03-disable-dns.png)

</details>

### Step 2: VLANs and access ports

> **Goal:** create the VLANs on each switch and put every end-device port in the right one.
> VLANs 10, 20 and 99 on SW1. VLANs 30 and 99 on SW2.

<details>
<summary><b>Create a VLAN</b> (example: VLAN 30 on SW2; repeat for each VLAN on each switch)</summary>

```
enable
configure terminal
vlan 30
name Staff
end
```

- `vlan 30` creates the VLAN and enters VLAN configuration mode.
- `name Staff` gives the VLAN a name.
- `end` returns to privileged EXEC mode.

![VLANs created](screenshots/04-vlan-brief.png)

</details>

<details>
<summary><b>Assign an access port to a VLAN</b> (example: SW2 Gi0/1, a Branch PC port; repeat for each access port in the VLAN plan)</summary>

```
enable
configure terminal
interface gigabitethernet 0/1
switchport mode access
switchport access vlan 30
end
write memory
```

- `switchport mode access` makes the port an access port (one VLAN, for end devices).
- `switchport access vlan 30` puts the port in VLAN 30.
- `write memory` saves the configuration.

![Ports assigned to VLANs](screenshots/05-vlan-brief.png)

</details>

### Step 3: Trunk and inter-VLAN routing

> **Goal:** carry several VLANs over one cable to the router, and let the router route between them (router-on-a-stick).
> The router-facing switch ports (SW1 Gi0/0 and SW2 Gi0/0) are 802.1Q trunks. R1 Gi0/1 and R2 Gi0/0 have no IP of their own and carry one sub-interface per VLAN.

<details>
<summary><b>Trunk port</b> (example: SW1 Gi0/0; on SW2 allow VLANs 30 and 99 instead)</summary>

```
enable
configure terminal
interface gigabitethernet 0/0
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 10,20,99
end
write memory
```

- `switchport trunk encapsulation dot1q` sets 802.1Q as the trunking protocol.
- `switchport mode trunk` makes the port a trunk.
- `switchport trunk allowed vlan 10,20,99` lets only the listed VLANs cross the trunk.

> [!IMPORTANT]
> IOSvL2 needs the encapsulation line **before** it accepts `switchport mode trunk`.

![show interfaces trunk](screenshots/06-vlan-trunk.png)

</details>

<details>
<summary><b>Router sub-interfaces</b> (example: VLAN 10 on R1; repeat for VLANs 20 and 99 on R1, and for VLANs 30 and 99 on R2 Gi0/0, using the addresses in the IP table)</summary>

```
enable
configure terminal
interface gigabitethernet 0/1
no shutdown
exit
interface gigabitethernet 0/1.10
encapsulation dot1Q 10
ip address 10.1.10.1 255.255.255.0
end
write memory
```

- `no shutdown` on the physical interface brings it up. It keeps no IP address of its own, and its sub-interfaces only come up once it is up.
- `interface gigabitethernet 0/1.10` creates the sub-interface. The number after the dot is only a label, so matching it to the VLAN ID keeps it readable.
- `encapsulation dot1Q 10` tags the traffic with VLAN 10. This number must match the VLAN ID.
- `ip address` sets the VLAN's gateway address.

![R1 sub-interfaces](screenshots/08-subinterfaces.png)

</details>

Full configs for each device are in [`configs/`](configs/).

### Step 4: NAT/PAT on R1

> **Goal:** let every private subnet reach the internet through R1's single outside address (PAT).
> Outside: R1 Gi0/0 (DHCP from NAT1). Inside: Gi0/1.10, Gi0/1.20, Gi0/1.99 and Gi0/2.

<details>
<summary><b>Outside interface</b> (R1 Gi0/0, address from NAT1)</summary>

```
enable
configure terminal
interface gigabitethernet 0/0
ip address dhcp
ip nat outside
end
write memory
```

- `ip address dhcp` gets the outside address from the NAT1 node.
- `ip nat outside` marks Gi0/0 as the outside interface.
- The DHCP lease also installs a default route. Check it with `show ip route`.

![R1 outside interface](screenshots/09-nat-outside.png)

</details>

<details>
<summary><b>ACL for the private networks</b></summary>

```
configure terminal
access-list 10 permit 10.0.0.0 0.255.255.255
```

- This standard ACL matches every address that starts with 10, which covers all the VLAN subnets.
- The wildcard mask `0.255.255.255` is the inverse of 255.0.0.0.
- ACL 10 is used only inside the NAT rule. It is **not** applied to an interface.

![ACL 10 for NAT](screenshots/11-nat-overload-acl.png)

</details>

<details>
<summary><b>Inside interfaces and the PAT rule</b></summary>

```
configure terminal
interface gigabitethernet 0/1.10
ip nat inside
interface gigabitethernet 0/1.20
ip nat inside
interface gigabitethernet 0/1.99
ip nat inside
interface gigabitethernet 0/2
ip nat inside
exit
ip nat inside source list 10 interface gigabitethernet 0/0 overload
end
write memory
```

- `ip nat inside` marks each interface that traffic comes from. Every VLAN sub-interface and the WAN link to R2 need it.
- `ip nat inside source list 10 interface gigabitethernet 0/0 overload` translates the addresses matched by ACL 10 to the Gi0/0 address.
- `overload` is what turns NAT into PAT: many inside hosts share one outside address, using different port numbers.

![Inside interfaces and the PAT rule](screenshots/10-nat-inside.png)

</details>

<details>
<summary><b>Test</b></summary>

From the Server, ping 8.8.8.8. Then check the translation on R1 with `show ip nat translations`.

The output shows the Server's inside address (10.1.10.10) translated to R1's outside address (192.168.42.42) on its way to 8.8.8.8.

![NAT translation on R1](screenshots/12-nat-translation-log.png)

![Server reaching the internet](screenshots/13-server-to-internet.png)

</details>

### Steps 5 to 7: planned

- **Step 5:** [DHCP and DNS with relay]
- **Step 6:** [OSPF]
- **Step 7:** [ACLs and hardening]

---

## Verification

| Check | Command | Screenshot |
|---|---|:---:|
| VLANs and trunks | `show vlan brief`, `show interfaces trunk` | [todo] |
| Interface status | `show ip interface brief` | [todo] |
| Routing table | `show ip route` | [todo] |
| NAT translations | `show ip nat translations` | [view](screenshots/12-nat-translation-log.png) |
| Internet from the Server | `ping 8.8.8.8` | [view](screenshots/13-server-to-internet.png) |
| Connectivity between sites | Ping between HQ and Branch | [todo] |

---

## Troubleshooting

### 1. Trunk mode rejected on the switch

- **Symptom:** `switchport mode trunk` fails with `An interface whose trunk encapsulation is "Auto" can not be configured to "trunk" mode.`
- **Cause:** the trunk encapsulation was still `auto`, so the switch would not accept trunk mode.
- **Fix:** set `switchport trunk encapsulation dot1q` first, then `switchport mode trunk`.

### 2. Server IP command errors

- **Symptom:** `ip addr add` failed with `either "local" is duplicate, or "/24" is garbage`, and then `"dev" argument is required`.
- **Cause:** a space before `/24`, and no interface name in the command.
- **Fix:** write the address and prefix together and add the interface: `ip addr add 10.1.10.10/24 dev eth0`.

### 3. Server cannot ping its gateway

- **Symptom:** ping to 10.1.10.1 fails, and `show ip interface brief` on R1 shows Gi0/1 administratively down.
- **Cause:** the router's trunk-facing interface was shut down and the VLAN 10 sub-interface did not exist yet.
- **Fix:** run `no shutdown` on Gi0/1, then create `Gi0/1.10` with `encapsulation dot1Q 10` and the gateway address.

### 4. Overlapping subnet on a sub-interface

- **Symptom:** `ip address 10.1.10.1 255.255.255.0` on `Gi0/1.20` failed with `10.1.10.0 overlaps with GigabitEthernet0/1.10`.
- **Cause:** the VLAN 10 gateway was typed on the VLAN 20 sub-interface, and a router will not accept the same subnet on two interfaces.
- **Fix:** use the VLAN 20 gateway, `10.1.20.1`. The third number of each address matches its VLAN.

### 5. Internet traffic blocked after applying the NAT ACL to an interface

- **Symptom:** after running `ip access-group 10 out` on Gi0/0, internet traffic stopped.
- **Cause:** NAT had already changed the source address to R1's outside address, which does not match `permit 10.0.0.0 0.255.255.255`, so the hidden deny at the end of the ACL dropped it.
- **Fix:** remove the `ip access-group` line from Gi0/0. ACL 10 belongs in the NAT rule only.

### 6. Server shows "Network is unreachable" after a restart

- **Symptom:** `ping 8.8.8.8` fails with `ping: connect: Network is unreachable`.
- **Cause:** the address and route were set with `ip` commands, which are lost on restart. Editing `/etc/network/interfaces` does not help because this image has no `ifupdown` (`ifup: command not found`).
- **Fix:** run the three `ip` commands from Step 1 again after each start.

---

## What I learned

- [Short, specific points]

---

## Repository structure

```
Secure-Enterprise-Network/
├── README.md
├── topology/       network diagram
├── configs/        running configs for each device
└── screenshots/    verification output
```

Passwords and Cisco images are not included in this repository.
