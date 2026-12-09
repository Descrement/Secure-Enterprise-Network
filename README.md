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
| **Devices** | 2 routers (IOSv), 2 switches (IOSvL2), 1 Ubuntu server VM, 1 admin PC, 4 PCs (VPCS) |
| **Tools** | GNS3, VMware Workstation, Cisco IOSv 15.9(3)M6, Cisco IOSvL2 [version], VPCS, Ubuntu, dnsmasq |

**Technologies**

- **Done:** `VLANs` `802.1Q trunking` `inter-VLAN routing` `NAT/PAT` `DHCP server` `DNS server` `DHCP relay (HQ)`
- **In progress:** [`OSPF`] [`ACLs`] [`SSH`] [`port security`]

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
| 5 | Server, DHCP and DNS with relay | ✅ HQ done |
| 6 | OSPF | ⬜ Planned |
| 7 | ACLs and hardening | ⬜ Planned |

The Branch (VLAN 30) gets its DHCP pool and relay after R2, SW2 and OSPF are working.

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
| R1 | Gi0/1.20 | 10.1.20.1 | /24 | - | VLAN 20 gateway, DHCP relay |
| R1 | Gi0/1.99 | 10.1.99.1 | /24 | - | VLAN 99 gateway |
| R1 | Gi0/2 | 10.0.0.1 | /30 | - | WAN to R2 |
| R2 | Gi0/2 | 10.0.0.2 | /30 | - | WAN to R1 |
| R2 | Gi0/0 | no IP | - | - | 802.1Q trunk to SW2 (VLAN 30, 99) |
| R2 | Gi0/0.30 | 10.2.30.1 | /24 | - | VLAN 30 gateway |
| R2 | Gi0/0.99 | 10.2.99.1 | /24 | - | VLAN 99 gateway |
| SW1 | Vlan99 | 10.1.99.2 | /24 | 10.1.99.1 | Management |
| SW2 | Vlan99 | 10.2.99.2 | /24 | 10.2.99.1 | Management |
| Server | ens33 | 10.1.10.10 | /24 | 10.1.10.1 | Ubuntu VM: DHCP and DNS (dnsmasq) |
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

> [!NOTE]
> This test was run when the Server was still a Docker node. It was replaced by an Ubuntu VM in Step 5.

![NAT translation on R1](screenshots/12-nat-translation-log.png)

![Server reaching the internet](screenshots/13-server-to-internet.png)

</details>

### Step 5: Server, DHCP and DNS with relay

> **Goal:** run the Server as an Ubuntu VM that keeps its settings, and let it give HQ clients an address (DHCP) and names (DNS). R1 relays the DHCP requests from VLAN 20.
> The Server replaces the first Docker node, which lost its network settings every time it restarted (see Troubleshooting).

<details>
<summary><b>Create the Server VM and connect it to SW1</b></summary>

1. Install Ubuntu in VMware Workstation, then power the VM off.
2. In GNS3, set the path to `vmrun.exe` under Preferences, VMware.
3. Add the VM as a VMware VM template on the local server, with 1 network adapter.
4. Drag it into the topology and cable its adapter to SW1 Gi0/1, the access port in VLAN 10.
5. Start it from GNS3.

> [!NOTE]
> GNS3 assigns a free host-only VMnet to the adapter by itself. [Keep this section if you used a VMware VM node. If you used a Cloud node, describe that instead.]

</details>

<details>
<summary><b>Static IP and dnsmasq</b></summary>

Give the Server a fixed address in Ubuntu's network settings, so it survives restarts:

- Address: `10.1.10.10/24`
- Gateway: `10.1.10.1` (R1 Gi0/1.10)
- DNS: `8.8.8.8` until dnsmasq is running

Check it, then install dnsmasq, which does DHCP and DNS in one package:

```
ip a
ip route
ping 10.1.10.1
ping 8.8.8.8
sudo apt update
sudo apt install dnsmasq
```

</details>

<details>
<summary><b>DHCP and DNS configuration</b> (<code>/etc/dnsmasq.conf</code>)</summary>

```
listen-address=10.1.10.10
bind-interfaces
server=8.8.8.8
dhcp-range=set:vlan20,10.1.20.10,10.1.20.150,255.255.255.0,12h
dhcp-option=tag:vlan20,option:router,10.1.20.1
dhcp-option=tag:vlan20,option:dns-server,10.1.10.10
log-dhcp
```

- `listen-address` and `bind-interfaces` make dnsmasq listen only on the Server's own address, so it does not clash with Ubuntu's built-in resolver.
- `server=8.8.8.8` is the upstream DNS server for names the Server does not know.
- `dhcp-range` hands out 10.1.20.10 to 10.1.20.150 for 12 hours and tags the range `vlan20`. The gateway (.1) stays outside the range.
- The two `dhcp-option` lines give VLAN 20 clients their gateway (R1 Gi0/1.20) and DNS server (the Server).
- `log-dhcp` writes every DHCP step to the log.

After editing, check the syntax and restart the service:

```
dnsmasq --test
sudo systemctl restart dnsmasq
systemctl status dnsmasq
```

![dnsmasq configuration](screenshots/17-dhcp-config.png)

</details>

<details>
<summary><b>DHCP relay on R1</b></summary>

```
enable
configure terminal
interface gigabitethernet 0/1.20
ip helper-address 10.1.10.10
end
write memory
```

- Routers do not forward DHCP broadcasts. `ip helper-address` makes R1 forward the requests from VLAN 20 to the Server as unicast.
- Only VLAN 20 needs it. VLAN 10 and VLAN 99 use static addresses, and VLAN 30 gets its own relay on R2 later.

Check that R1 can reach the Server from the VLAN 20 side, so the replies can find their way back:

```
ping 10.1.10.10 source gigabitethernet 0/1.20
```

![R1 pings the Server from VLAN 20](screenshots/15-ping-server-from-R1.png)

</details>

<details>
<summary><b>Test</b></summary>

1. On the Server, follow the log with `journalctl -u dnsmasq -f`.
2. On PC1, run `ip dhcp`.
3. The log shows the four DHCP steps: DISCOVER, OFFER, REQUEST and ACK. PC1 received 10.1.20.107 with gateway 10.1.20.1 and DNS server 10.1.10.10.

![DHCP exchange in the dnsmasq log](screenshots/18-dnsmasq-log.png)

4. On the Server, check that names resolve and the internet is reachable:

![Server resolves google.com and reaches 8.8.8.8](screenshots/14-verif-dns.png)

</details>

### Steps 6 and 7: planned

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
| Relay path to the Server | `ping 10.1.10.10 source gigabitethernet 0/1.20` | [view](screenshots/15-ping-server-from-R1.png) |
| DHCP lease for PC1 | `journalctl -u dnsmasq -f` | [view](screenshots/18-dnsmasq-log.png) |
| DNS and internet from the Server | `ping google.com`, `ping 8.8.8.8` | [view](screenshots/14-verif-dns.png) |
| Connectivity between sites | Ping between HQ and Branch | [todo] |

---

## Troubleshooting

### 1. Trunk mode rejected on the switch

- **Symptom:** `switchport mode trunk` fails with `An interface whose trunk encapsulation is "Auto" can not be configured to "trunk" mode.`
- **Cause:** the trunk encapsulation was still `auto`, so the switch would not accept trunk mode.
- **Fix:** set `switchport trunk encapsulation dot1q` first, then `switchport mode trunk`.

### 2. Server IP command errors (first Docker Server)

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

### 6. Docker Server loses its network settings after a restart

- **Symptom:** `ping 8.8.8.8` fails with `ping: connect: Network is unreachable` after the Server node restarts.
- **Cause:** addresses set with `ip` commands are lost on restart, and the image has no `ifupdown` (`ifup: command not found`), so `/etc/network/interfaces` was not read.
- **Fix:** replaced the Docker node with an Ubuntu VM in VMware (Step 5), whose network settings are saved.

### 7. Error message when dnsmasq starts

- **Symptom:** the log shows `Failed to set DNS configuration: Unit dbus-org.freedesktop.network1.service not found`.
- **Cause:** a helper script (`resolvconf`) tries to register dnsmasq as the DNS server through systemd-networkd, which is not running on this VM.
- **Fix:** none needed. `systemctl status dnsmasq` shows the service running, and DNS and DHCP work.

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
