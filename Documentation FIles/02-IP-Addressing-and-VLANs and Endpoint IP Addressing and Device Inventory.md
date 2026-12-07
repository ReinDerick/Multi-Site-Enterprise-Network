# 02 – IP Addressing and VLAN Documentation

## Overview

This document contains the IP addressing plan, VLAN assignments, router gateway addresses, WAN links, and network device connections used in the enterprise network.

## VLAN and Gateway Assignments

| VLAN | Department / Network | Network Address | Default Gateway |
|---|---|---|---|
| 10 | HR | 192.168.10.0/24 | 192.168.10.1 |
| 20 | IT | 192.168.20.0/24 | 192.168.20.1 |
| 30 | Finance | 192.168.30.0/24 | 192.168.30.1 |
| 40 | Management | 192.168.40.0/24 | 192.168.40.1 |
| 50 | Sales | 192.168.50.0/24 | 192.168.50.1 |
| 60 | Operations | 192.168.60.0/24 | 192.168.60.1 |
| 100 | Printer | 192.168.100.0/24 | 192.168.100.1 |
| 200 | Server Network | 192.168.200.0/24 | 192.168.200.1 |

Subnet mask for all listed LAN networks: `255.255.255.0`

## Router WAN Addressing

| Router | Interface | IP Address | Subnet Mask |
|---|---|---|---|
| Router0 | Serial0/1/0 | 172.16.10.1 | 255.255.255.252 |
| Router6 | Serial0/1/0 | 172.16.10.2 | 255.255.255.252 |
| Router6 | Serial0/1/1 | 172.16.10.5 | 255.255.255.252 |
| Router1 | Serial0/1/0 | 172.16.10.6 | 255.255.255.252 |
| Router1 | Serial0/1/1 | 172.16.10.9 | 255.255.255.252 |
| Router2 | Serial0/1/0 | 172.16.10.10 | 255.255.255.252 |

## ISP Addressing

| Device | Interface | IP Address | Subnet Mask |
|---|---|---|---|
| Router2 | G0/0/1 | 203.0.113.2 | 255.255.255.252 |
| Router4 | G0/0/0 | 203.0.113.1 | 255.255.255.252 |
| Router4 | G0/0/1 | 198.51.100.1 | 255.255.255.0 |
| Public Web Server | NIC | 198.51.100.10 | 255.255.255.0 |

Public Web Server default gateway: `198.51.100.1`

## Server Addressing

| Server | IP Address | Default Gateway |
|---|---|---|
| DNS/DHCP Server | 192.168.200.10 | 192.168.200.1 |
| Internal Web Server | 192.168.200.20 | 192.168.200.1 |
| Internal FTP Server | 192.168.200.30 | 192.168.200.1 |

## Printer Addressing

| Device | IP Address | Default Gateway |
|---|---|---|
| Shared Printer | 192.168.100.10 | 192.168.100.1 |

## Router-to-Switch Connections

| Router | Router Interface | Switch | Switch Port | Network |
|---|---|---|---|---|
| Router0 | G0/0/0 | Switch0 | Fa0/1 | HR |
| Router0 | G0/0/1 | Switch1 | Fa1/1 | IT |
| Router6 | G0/0/0 | Switch2 | Fa2/1 | Finance |
| Router6 | G0/0/1 | Switch3 | Fa3/1 | Management |
| Router1 | G0/0/0 | Switch4 | Fa0/1 | Sales |
| Router1 | G0/0/1 | Switch5 | Fa1/1 | Operations / Printer |
| Router2 | G0/0/0 | Switch6 | Fa0/1 | Server Network |

## DHCP Address Allocation

DHCP was configured to dynamically assign addresses to the six client department networks.

The DHCP pools use:

- Subnet mask: 255.255.255.0
- Starting IP address: .100
- DNS server: 192.168.200.10
- Maximum users: 50

The Printer and Server VLANs use their documented static IP assignments.

# Endpoint IP Addressing and Device Inventory

## 1. Overview

This document contains the complete endpoint IP addressing and device inventory for the Multi-Site Enterprise Network Deployment.

It identifies each connected device, its assigned department or network, VLAN, IP address, subnet mask, default gateway, DNS server, and physical switch connection.

The addressing plan uses both DHCP and static IP assignments depending on the device and its purpose.

## 2. IP Addressing Summary

| Department / Network | VLAN | Network Address | Default Gateway |
|---|---:|---|---|
| HR | 10 | 192.168.10.0/24 | 192.168.10.1 |
| IT | 20 | 192.168.20.0/24 | 192.168.20.1 |
| Finance | 30 | 192.168.30.0/24 | 192.168.30.1 |
| Management | 40 | 192.168.40.0/24 | 192.168.40.1 |
| Sales | 50 | 192.168.50.0/24 | 192.168.50.1 |
| Operations | 60 | 192.168.60.0/24 | 192.168.60.1 |
| Printer | 100 | 192.168.100.0/24 | 192.168.100.1 |
| Servers | 200 | 192.168.200.0/24 | 192.168.200.1 |
| Public LAN | N/A | 198.51.100.0/24 | 198.51.100.1 |

**Subnet Mask:** `255.255.255.0` for all listed networks.

## 3. Head Office Endpoints

### HR Department – VLAN 10

| Device | Assignment | IPv4 Address | Default Gateway | DNS Server | Connected Port |
|---|---|---|---|---|---|
| PC0 | DHCP | 192.168.10.100 | 192.168.10.1 | 192.168.200.10 | Switch0 Fa1/1 |
| PC1 | Static | 192.168.10.20 | 192.168.10.1 | 192.168.200.10 | Switch0 Fa2/1 |

### IT Department – VLAN 20

| Device | Assignment | IPv4 Address | Default Gateway | DNS Server | Connected Port |
|---|---|---|---|---|---|
| PC2 | DHCP | 192.168.20.100 | 192.168.20.1 | 192.168.200.10 | Switch1 Fa0/1 |
| PC3 | Static | 192.168.20.20 | 192.168.20.1 | 192.168.200.10 | Switch1 Fa2/1 |

### Finance Department – VLAN 30

| Device | Assignment | IPv4 Address | Default Gateway | DNS Server | Connected Port |
|---|---|---|---|---|---|
| PC4 | DHCP | 192.168.30.100 | 192.168.30.1 | 192.168.200.10 | Switch2 Fa0/1 |
| PC5 | Static | 192.168.30.20 | 192.168.30.1 | 192.168.200.10 | Switch2 Fa1/1 |

### Management Department – VLAN 40

| Device | Assignment | IPv4 Address | Default Gateway | DNS Server | Connected Port |
|---|---|---|---|---|---|
| PC6 | DHCP | 192.168.40.100 | 192.168.40.1 | 192.168.200.10 | Switch3 Fa0/1 |
| PC7 | Static | 192.168.40.20 | 192.168.40.1 | 192.168.200.10 | Switch3 Fa1/1 |

## 4. Branch Office Endpoints

### Sales Department – VLAN 50

| Device | Assignment | IPv4 Address | Default Gateway | DNS Server | Connected Port |
|---|---|---|---|---|---|
| PC8 | DHCP | 192.168.50.100 | 192.168.50.1 | 192.168.200.10 | Switch4 Fa3/1 |
| Laptop0 | Static | 192.168.50.20 | 192.168.50.1 | 192.168.200.10 | Switch4 Fa2/1 |

### Operations Department – VLAN 60

| Device | Assignment | IPv4 Address | Default Gateway | DNS Server | Connected Port |
|---|---|---|---|---|---|
| PC9 | DHCP | 192.168.60.100 | 192.168.60.1 | 192.168.200.10 | Switch5 Fa0/1 |
| PC10 | Static | 192.168.60.20 | 192.168.60.1 | 192.168.200.10 | Switch5 Fa2/1 |

## 5. Printer Network

### Printer – VLAN 100

| Device | Assignment | IPv4 Address | Subnet Mask | Default Gateway | DNS Server | Connected Port |
|---|---|---|---|---|---|---|
| Printer0 | Static | 192.168.100.10 | 255.255.255.0 | 192.168.100.1 | N/A | Switch5 Fa3/1 |

The shared printer is connected to the Branch Office network and is accessible through its dedicated VLAN.

## 6. Server Network

### Server Network – VLAN 200

| Device | Assignment | IPv4 Address | Subnet Mask | Default Gateway | DNS Server | Connected Port |
|---|---|---|---|---|---|---|
| DNS/DHCP Server | Static | 192.168.200.10 | 255.255.255.0 | 192.168.200.1 | N/A | Switch6 Fa1/1 |
| Internal Web Server | Static | 192.168.200.20 | 255.255.255.0 | 192.168.200.1 | N/A | Switch6 Fa2/1 |
| Internal FTP Server | Static | 192.168.200.30 | 255.255.255.0 | 192.168.200.1 | N/A | Switch6 Fa3/1 |

The Server Network provides centralized network services:

- DNS
- DHCP
- Internal HTTP
- FTP

## 7. Public Internet Server

### Public LAN

| Device | Assignment | IPv4 Address | Subnet Mask | Default Gateway | DNS Server | Connected Port |
|---|---|---|---|---|---|---|
| Public Internet Server | Static | 198.51.100.10 | 255.255.255.0 | 198.51.100.1 | 192.168.200.10 | ISP LAN Fa0 |

The Public Internet Server is connected to the simulated ISP network and hosts the public website used for Internet connectivity testing.

## 8. DHCP and Static Addressing

The network uses two IP assignment methods.

### DHCP Assignment

The following endpoint devices receive their IP addresses dynamically:

- PC0 – HR
- PC2 – IT
- PC4 – Finance
- PC6 – Management
- PC8 – Sales
- PC9 – Operations

DHCP server: `192.168.200.10`

### Static Assignment

Static IP addressing is used for:

- PC1, PC3, PC5, and PC7
- Laptop0 and PC10
- Printer0
- All internal servers
- Public Internet Server

Static addressing provides consistent IP addresses for devices that require predictable network access.

## 9. Network Addressing Notes

- All internal department networks use `/24` addressing.
- All department default gateways use the `.1` address of their respective subnet.
- The centralized DNS server address is `192.168.200.10`.
- The printer and internal servers use static IP assignments.
- VLAN 100 is dedicated to the shared printer.
- VLAN 200 is dedicated to the internal servers.
- The Public Internet Server uses the simulated ISP network.
- `198.51.100.0/24` is a documentation-only TEST-NET range.

## 10. Verification

The following checks were performed during network validation:

- Verified endpoint IP addresses.
- Verified DHCP address assignments.
- Verified static IP configurations.
- Verified subnet masks and default gateways.
- Verified DNS server assignments.
- Verified physical switch port connections.
- Tested connectivity between endpoints and their default gateways.
- Tested access to centralized network services.

All listed device configurations represent the documented endpoint addressing plan for the project.

---

**Project:** Multi-Site Enterprise Network Deployment  
**Platform:** Cisco Packet Tracer  
**Document:** Endpoint IP Addressing and Device Inventory

## Notes

- All internal department gateways use the .1 address of their respective subnets.
- WAN serial links use /30 addressing.
- VLAN 999 is reserved as the unused-port parking VLAN.
- The ISP addresses use documentation-only TEST-NET ranges for simulation.
