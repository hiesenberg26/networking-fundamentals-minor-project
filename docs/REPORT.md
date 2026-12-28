# Networking Fundamentals — Minor Project

**Student Name:** Sai Kashik  
**College:** CVR College  
**Course:** Cyber Security  
**Project:** Networking Fundamentals  
**Submitted to:** Team Unlox

---

## Scope and authorization

All configuration work described in this report is intended for a simulated or virtual lab such as Cisco Packet Tracer or GNS3. No configuration should be performed on live production network infrastructure without explicit authorization from its owner.

## Abstract

This project introduces fundamental computer-networking concepts and applies them through five activities: classifying network types and topologies, identifying MAC addresses, calculating IPv4 subnets, configuring static routes, and comparing static NAT with Port Address Translation (PAT). The report combines conceptual explanations, worked addressing examples, Cisco IOS configuration templates, verification commands, and an evidence checklist.

**Practical evidence status:** The worked examples below are reproducible lab plans. Add your own Packet Tracer/GNS3 screenshots and replace sample device-specific values with values observed in your lab.

# 1. Network Types and Topology Mapping

## 1.1 What is computer networking?

A computer network is a collection of interconnected devices that exchange data and share resources using communication links and agreed protocols. Examples of shared resources include files, printers, applications, and internet connectivity.

## 1.2 Network types by geographic scope

| Type | Meaning | Example |
|---|---|---|
| LAN (Local Area Network) | Connects devices in a limited area such as a room, home, office, or campus building. | Computers and printers connected within one office. |
| MAN (Metropolitan Area Network) | Connects multiple LANs across a city or metropolitan area. | A city-wide network connecting municipal buildings. |
| WAN (Wide Area Network) | Connects networks over large geographic distances, often across regions or countries. | A bank network connecting branches in different states. |

## 1.3 Five basic network topologies

### Bus
All devices share one main communication backbone.

- Advantage: Simple and inexpensive for a small setup.
- Disadvantage: A backbone fault can disrupt the entire network; performance can degrade as traffic increases.

### Star
Every end device connects to a central switch or hub.

- Advantage: Easy to manage and troubleshoot; one end-device cable failure normally affects only that device.
- Disadvantage: Failure of the central switch can affect all connected devices.

### Ring
Each device connects to two neighboring devices, forming a loop.

- Advantage: Predictable path and orderly access in some ring designs.
- Disadvantage: A break can disrupt a basic single ring unless redundancy or bypass mechanisms exist.

### Mesh
Devices have multiple interconnections. A full mesh connects every node to every other node.

- Advantage: Multiple paths provide resilience.
- Disadvantage: Full mesh requires many links and is costly/complex as the number of devices grows.

### Hybrid
Combines two or more topology types, such as star-bus or star-ring.

- Advantage: Can be designed to fit different parts of an organization.
- Disadvantage: Design and troubleshooting can be more complex.

## 1.4 Example scenario classification

The original assignment says that three scenarios will be provided by the mentor. Since those scenario descriptions were not included in the supplied brief, the following are clearly labelled practice examples; replace them with the mentor's actual scenarios.

| Practice scenario | Network scope | Topology most closely represented | Reason |
|---|---|---|---|
| PCs and printers connected inside one office floor | LAN | Star | End devices connect to a central access switch. |
| Several institutional buildings connected across one city | MAN | Hybrid | Multiple building LANs are interconnected over a metropolitan network. |
| Company branches connected across different countries | WAN | Hybrid | Geographically distant networks are connected through provider links/VPNs. |

## 1.5 Recommended topology for a 20-device office

A **star topology using a managed Ethernet switch** is a practical choice for a 20-device office LAN. Each computer, printer, and access point can connect to a central switch. It is straightforward to expand, manage, and troubleshoot. A failed endpoint cable generally affects only one endpoint. The central switch is a single point of failure, so a business-critical office may use redundant switches or uplinks.

**Diagram:** See `diagrams/topologies.mmd`.

**Observation to complete after lab:** [Describe the topology you drew or built and explain why it suits the office scenario.]

# 2. MAC Address Identification and Analysis

## 2.1 MAC address

A Media Access Control (MAC) address is a link-layer identifier assigned to a network interface. A conventional Ethernet MAC address is 48 bits (6 bytes), commonly written as six hexadecimal octets, for example `00:1A:2B:3C:4D:5E`.

The first 24 bits are commonly called the Organizationally Unique Identifier (OUI), which identifies the block assigned to an organization. The remaining bits identify an interface within that block. Locally administered and randomized MAC addresses are exceptions to assumptions about manufacturer identification.

## 2.2 Find the MAC address on Windows

1. Open Command Prompt.
2. Run `ipconfig /all`.
3. Locate the active Ethernet or Wi-Fi adapter.
4. Record the `Physical Address` field.
5. Identify the first three octets as the OUI portion.
6. If appropriate, check the OUI against an IEEE registration lookup.

Command:

```cmd
ipconfig /all
```

**Actual device result:**  
- Adapter name: [ENTER ADAPTER]
- Physical/MAC address: [ENTER YOUR ACTUAL MAC]
- OUI (first 3 bytes): [ENTER OUI]
- Manufacturer lookup result: [ENTER RESULT OR “NOT IDENTIFIED”]

Do not copy a sample MAC address as though it belongs to your laptop.

## 2.3 MAC address table in a switch

In Packet Tracer, connect three or four PCs to a switch, assign IP addresses, and generate traffic (for example, ping between PCs). On a Cisco switch, use:

```text
enable
show mac address-table
```

The switch learns source MAC addresses from incoming Ethernet frames and associates them with the ports on which they were received. The table is dynamic and can age out entries.

| Device | MAC address observed | Switch port |
|---|---|---|
| PC0 | [CAPTURE FROM LAB] | [PORT] |
| PC1 | [CAPTURE FROM LAB] | [PORT] |
| PC2 | [CAPTURE FROM LAB] | [PORT] |
| PC3 | [CAPTURE FROM LAB] | [PORT] |

## 2.4 MAC address versus IP address

| MAC address | IP address |
|---|---|
| Used for delivery on a local data-link network. | Used for logical addressing and routing between networks. |
| Operates at the data-link layer (Layer 2). | Operates at the network layer (Layer 3). |
| Usually identifies a network interface on a local link. | Identifies a device/interface's network location in an IP network. |
| Ethernet MAC addresses are commonly 48 bits. | IPv4 addresses are 32 bits; IPv6 addresses are 128 bits. |

Both are needed because IP supports logical addressing and routing, while Ethernet uses MAC addresses to deliver frames across a local link. A host commonly uses ARP in IPv4 to discover the local MAC address associated with an on-link IPv4 next-hop address.

**Evidence to add:** Screenshot of `ipconfig /all` showing the active adapter's physical address (hide unrelated personal details), OUI lookup, Packet Tracer topology, and switch MAC address table.

# 3. Subnetting Calculation Exercise

## 3.1 Subnetting method

IPv4 addresses contain 32 bits. A CIDR prefix identifies the network bits. To create at least `S` equal-sized subnets from a parent network, borrow the smallest number `b` of host bits for which `2^b >= S`. The new prefix is the old prefix plus `b`.

For a conventional subnet with `h` host bits, the number of usable host addresses is `2^h - 2` (excluding the network and broadcast addresses). This conventional formula does not apply to special `/31` point-to-point and `/32` host routes.

## 3.2 Scenario 1 — Four subnets from 192.168.10.0/24

Required subnets: 4.  
Borrowed bits: `2^2 = 4`, so borrow 2 bits.  
New prefix: `/24 + 2 = /26`.  
Subnet mask: `255.255.255.192`.  
Host bits: 6. Usable hosts per subnet: `2^6 - 2 = 62`.  
Block size in the last octet: `256 - 192 = 64`.

| Subnet | Network address | First usable | Last usable | Broadcast |
|---|---|---|---|---|
| 1 | 192.168.10.0/26 | 192.168.10.1 | 192.168.10.62 | 192.168.10.63 |
| 2 | 192.168.10.64/26 | 192.168.10.65 | 192.168.10.126 | 192.168.10.127 |
| 3 | 192.168.10.128/26 | 192.168.10.129 | 192.168.10.190 | 192.168.10.191 |
| 4 | 192.168.10.192/26 | 192.168.10.193 | 192.168.10.254 | 192.168.10.255 |

## 3.3 Scenario 2 — At least six subnets from 172.16.5.0/24

Required subnets: 6.  
Borrowed bits: `2^2 = 4` is insufficient; `2^3 = 8` is sufficient.  
New prefix: `/24 + 3 = /27`.  
Subnet mask: `255.255.255.224`.  
Host bits: 5. Usable hosts per subnet: `2^5 - 2 = 30`.  
Block size: `256 - 224 = 32`.

| Subnet | Network address | First usable | Last usable | Broadcast |
|---|---|---|---|---|
| 1 | 172.16.5.0/27 | 172.16.5.1 | 172.16.5.30 | 172.16.5.31 |
| 2 | 172.16.5.32/27 | 172.16.5.33 | 172.16.5.62 | 172.16.5.63 |
| 3 | 172.16.5.64/27 | 172.16.5.65 | 172.16.5.94 | 172.16.5.95 |
| 4 | 172.16.5.96/27 | 172.16.5.97 | 172.16.5.126 | 172.16.5.127 |
| 5 | 172.16.5.128/27 | 172.16.5.129 | 172.16.5.158 | 172.16.5.159 |
| 6 | 172.16.5.160/27 | 172.16.5.161 | 172.16.5.190 | 172.16.5.191 |
| 7 | 172.16.5.192/27 | 172.16.5.193 | 172.16.5.222 | 172.16.5.223 |
| 8 | 172.16.5.224/27 | 172.16.5.225 | 172.16.5.254 | 172.16.5.255 |

## 3.4 Scenario 3 — At least 50 hosts per subnet from 10.20.0.0/24

The requirement is at least 50 usable hosts per subnet. Five host bits provide only `2^5 - 2 = 30`, which is insufficient. Six host bits provide `2^6 - 2 = 62`, which is sufficient. Therefore the prefix is `/26` and the mask is `255.255.255.192`. This creates four equal-sized subnets.

| Subnet | Network address | First usable | Last usable | Broadcast |
|---|---|---|---|---|
| 1 | 10.20.0.0/26 | 10.20.0.1 | 10.20.0.62 | 10.20.0.63 |
| 2 | 10.20.0.64/26 | 10.20.0.65 | 10.20.0.126 | 10.20.0.127 |
| 3 | 10.20.0.128/26 | 10.20.0.129 | 10.20.0.190 | 10.20.0.191 |
| 4 | 10.20.0.192/26 | 10.20.0.193 | 10.20.0.254 | 10.20.0.255 |

## 3.5 Verification

After completing the manual calculations, verify each network using a subnet calculator or an offline tool. Record the tool used and any discrepancy. No online-calculator result is claimed in this template.

- Scenario 1 verification: [ADD TOOL / RESULT]
- Scenario 2 verification: [ADD TOOL / RESULT]
- Scenario 3 verification: [ADD TOOL / RESULT]
- Corrections made: [DESCRIBE, OR WRITE “NONE”]

# 4. Routing and Routing Table Analysis

## 4.1 Routing

Routing is the process of forwarding IP packets from one network to another. A router examines the destination IP address and selects a route, generally using the most specific matching route. A static route is manually configured by an administrator.

## 4.2 Example three-router lab plan

This example uses three routers and three LANs. Interface names may differ by router model in Packet Tracer; adapt them to the interfaces actually available.

| Link/interface | IP address | Network |
|---|---|---|
| R1 G0/0 (LAN 1) | 192.168.10.1/24 | 192.168.10.0/24 |
| R1 G0/1 (to R2) | 10.0.12.1/30 | 10.0.12.0/30 |
| R2 G0/0 (LAN 2) | 192.168.20.1/24 | 192.168.20.0/24 |
| R2 G0/1 (to R1) | 10.0.12.2/30 | 10.0.12.0/30 |
| R2 G0/2 (to R3) | 10.0.23.1/30 | 10.0.23.0/30 |
| R3 G0/0 (LAN 3) | 192.168.30.1/24 | 192.168.30.0/24 |
| R3 G0/1 (to R2) | 10.0.23.2/30 | 10.0.23.0/30 |

Example end devices:
- LAN 1 PC: `192.168.10.10/24`, gateway `192.168.10.1`
- LAN 2 PC: `192.168.20.10/24`, gateway `192.168.20.1`
- LAN 3 PC: `192.168.30.10/24`, gateway `192.168.30.1`

See `diagrams/routing.mmd`.

## 4.3 Static route configurations

The following commands are templates for the addressing plan above. Enter interface configuration on the correct interfaces and confirm the router model/interface names first.

**R1**
```text
enable
configure terminal
interface g0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
exit
interface g0/1
 ip address 10.0.12.1 255.255.255.252
 no shutdown
exit
ip route 192.168.20.0 255.255.255.0 10.0.12.2
ip route 192.168.30.0 255.255.255.0 10.0.12.2
end
show ip route
```

**R2**
```text
enable
configure terminal
interface g0/0
 ip address 192.168.20.1 255.255.255.0
 no shutdown
exit
interface g0/1
 ip address 10.0.12.2 255.255.255.252
 no shutdown
exit
interface g0/2
 ip address 10.0.23.1 255.255.255.252
 no shutdown
exit
ip route 192.168.10.0 255.255.255.0 10.0.12.1
ip route 192.168.30.0 255.255.255.0 10.0.23.2
end
show ip route
```

**R3**
```text
enable
configure terminal
interface g0/0
 ip address 192.168.30.1 255.255.255.0
 no shutdown
exit
interface g0/1
 ip address 10.0.23.2 255.255.255.252
 no shutdown
exit
ip route 192.168.10.0 255.255.255.0 10.0.23.1
ip route 192.168.20.0 255.255.255.0 10.0.23.1
end
show ip route
```

## 4.4 Routing table fields

- **Destination network:** The network or host prefix the route matches.
- **Subnet mask/prefix:** Defines the size of the destination network.
- **Next hop:** The neighboring router to which the packet should be forwarded.
- **Outgoing interface:** The local interface used to send the packet.
- **Metric:** A route-selection cost used by the routing protocol or routing process. For a static route, IOS commonly displays an administrative distance and metric; do not confuse administrative distance with a routing protocol metric.

## 4.5 Verification and troubleshooting

Run on each router:

```text
show ip interface brief
show ip route
show running-config
```

Test end-to-end connectivity from each LAN host:

```text
ping 192.168.20.10
tracert 192.168.30.10
```

On Cisco IOS, `traceroute` may be used from the router CLI. Check interface status, IP/mask accuracy, default gateways, next-hop reachability, and return routes if pings fail.

**Actual routing table outputs:** [PASTE `show ip route` output from R1, R2, and R3.]

# 5. NAT and PAT Configuration

## 5.1 NAT

Network Address Translation (NAT) modifies IP address information as packets pass between networks. It is commonly used to translate private internal addresses to addresses used on an external network.

## 5.2 Static NAT

Static NAT creates a fixed one-to-one mapping between an inside local address and an inside global address. It is useful when an internal service must be reachable through a consistent translated address, subject to routing and firewall policy.

Example lab addressing:
- Inside LAN: `192.168.50.0/24`
- Router inside interface: `192.168.50.1/24`
- Internal server: `192.168.50.10`
- Router outside interface: `203.0.113.2/30`
- Simulated upstream router: `203.0.113.1`
- Example translated address: `198.51.100.10`

The addresses in `203.0.113.0/24` and `198.51.100.0/24` are documentation ranges for examples; they are not real public service addresses.

Cisco IOS example (adapt interface names and upstream routing to the lab):

```text
enable
configure terminal
interface g0/0
 ip address 192.168.50.1 255.255.255.0
 ip nat inside
 no shutdown
exit
interface g0/1
 ip address 203.0.113.2 255.255.255.252
 ip nat outside
 no shutdown
exit
ip nat inside source static 192.168.50.10 198.51.100.10
end
show ip nat translations
show ip nat statistics
```

The simulated upstream network must have a route to the translated address through the NAT router, and the test host/service must be configured appropriately. A ping alone may not prove application reachability if ICMP is filtered.

## 5.3 PAT (NAT overload)

PAT allows multiple inside hosts to share one translated outside address. The router distinguishes concurrent sessions using transport-layer port numbers (and protocol information).

Example PAT configuration (use this as a separate configuration exercise from the static NAT example):

```text
enable
configure terminal
interface g0/0
 ip address 192.168.50.1 255.255.255.0
 ip nat inside
 no shutdown
exit
interface g0/1
 ip address 203.0.113.2 255.255.255.252
 ip nat outside
 no shutdown
exit
access-list 1 permit 192.168.50.0 0.0.0.255
ip nat inside source list 1 interface g0/1 overload
end
show ip nat translations
show ip nat statistics
```

Generate traffic from at least two inside hosts to an external test destination. Inspect the translation table for multiple inside-local entries and translated port/session information. Exact displayed columns vary by IOS version and traffic protocol.

## 5.4 Static NAT versus PAT

| Static NAT | PAT |
|---|---|
| Fixed one-to-one address mapping. | Many-to-one address sharing is typical. |
| A particular internal host maps to a consistent translated address. | Sessions are distinguished using port numbers and protocol information. |
| Useful for publishing a specific internal service with a stable mapping. | Useful for allowing many private clients to share an outside address. |
| Consumes a separate translated address per mapped host in a typical one-to-one design. | Conserves external IPv4 addresses. |

NAT is not a substitute for a firewall. Access-control policy should still restrict which traffic is permitted.

## 5.5 Verification

Use:

```text
show ip nat translations
show ip nat statistics
show access-lists
```

Record the source hosts used to generate traffic, the test destination, and the observed translation entries. Clear old translations only if appropriate for the isolated lab and after recording evidence.

**Evidence to add:** Static NAT configuration and translation screenshot; PAT configuration and translation table showing traffic from multiple internal hosts; successful connectivity test.

# 6. Troubleshooting and Observations

A structured troubleshooting sequence reduces guesswork:

1. Confirm physical/logical link status and interface state.
2. Verify IP addresses, subnet masks, and default gateways.
3. Check local connectivity before testing remote networks.
4. Inspect MAC learning on switches.
5. Inspect routing tables and next-hop reachability.
6. For NAT, verify inside/outside interface roles, ACL matches, translations, and return routing.
7. Record the symptom, test, result, root cause, and correction.

| Issue observed | Checks to perform | Actual root cause/correction |
|---|---|---|
| Host cannot reach local gateway | IP/mask, cable, switch port, VLAN, gateway interface | [COMPLETE FROM LAB] |
| Remote LAN unreachable | Static routes, next hop, return route, interface status | [COMPLETE FROM LAB] |
| NAT entry not created | Inside/outside labels, ACL, traffic direction, generated traffic | [COMPLETE FROM LAB] |

# 7. Conclusion

This project covers the fundamentals of network scope and topology, Layer 2 MAC addressing, IPv4 subnetting, static routing, routing-table interpretation, and address translation through NAT and PAT. The worked examples provide a consistent basis for building and testing a virtual network. Completing the practical exercises and attaching genuine screenshots will demonstrate the configuration process and the observations made during testing.

# Appendix — Evidence checklist

Add clear, readable screenshots with short captions and remove any unrelated personal information.

- [ ] Task 1: labelled diagrams for bus, star, ring, mesh, and hybrid.
- [ ] Task 1: mentor-provided scenario classification and office LAN justification.
- [ ] Task 2: Windows `ipconfig /all` MAC address evidence.
- [ ] Task 2: OUI lookup result.
- [ ] Task 2: Packet Tracer PCs/switch topology and MAC address table.
- [ ] Task 3: handwritten or typed manual working for all three mentor scenarios, if different from these examples.
- [ ] Task 3: verification results and corrections.
- [ ] Task 4: three-router topology with interface addressing.
- [ ] Task 4: `show ip route` output from every router.
- [ ] Task 4: successful end-to-end ping/traceroute tests.
- [ ] Task 5: static NAT configuration and translation evidence.
- [ ] Task 5: PAT configuration and multiple-host translation evidence.
- [ ] Final review: all placeholders replaced or explicitly marked not applicable.
