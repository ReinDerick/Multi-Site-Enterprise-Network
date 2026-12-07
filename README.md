# Multi-Site Enterprise Network Deployment

## Project Overview

This project demonstrates the design, configuration, implementation, and validation of a multi-site enterprise network using Cisco Packet Tracer.

The network consists of a Head Office, Branch Office, Server Network, and simulated Internet connectivity. It uses VLAN segmentation, inter-VLAN routing, OSPF, centralized DHCP and DNS services, NAT/PAT, and network security configurations.

The project was developed to simulate a real-world enterprise network environment and demonstrate practical networking skills.

## Network Architecture

The network is divided into four main sections:

- **Head Office:** HR, IT, Finance, and Management departments.
- **Branch Office:** Sales and Operations departments, with a shared network printer.
- **Server Network:** Centralized DNS, DHCP, internal Web, and FTP services.
- **ISP Network:** Simulated Internet connectivity and a public Web Server.

## Technologies and Protocols

- Cisco Packet Tracer
- VLANs and VLAN segmentation
- IEEE 802.1Q
- Inter-VLAN Routing
- OSPF (Area 0)
- DHCP and DHCP Relay
- DNS
- HTTP and FTP
- NAT/PAT
- Access Control Lists (ACLs)
- SSH
- Switch Port Security
- Unused Switch Port Protection

## Network Design

### Router Infrastructure

The enterprise network uses four internal routers:

- Router0 – Head Office
- Router6 – Head Office
- Router1 – Branch Office
- Router2 – Server Network

The routers are interconnected using serial WAN links and OSPF for dynamic routing.

An additional ISP router (Router4) provides simulated Internet connectivity.

### VLAN Segmentation

| VLAN | Department / Network | Subnet |
|---|---|---|
| 10 | HR | 192.168.10.0/24 |
| 20 | IT | 192.168.20.0/24 |
| 30 | Finance | 192.168.30.0/24 |
| 40 | Management | 192.168.40.0/24 |
| 50 | Sales | 192.168.50.0/24 |
| 60 | Operations | 192.168.60.0/24 |
| 100 | Printer | 192.168.100.0/24 |
| 200 | Server Network | 192.168.200.0/24 |

## Project Implementation Phases

| Phase | Description | Status |
|---|---|---|
| 1 | Requirements and Network Design | Completed |
| 2 | Network Infrastructure Configuration | Completed |
| 3 | Routing Between Locations | Completed |
| 4 | Network Services Configuration | Completed |
| 5 | Internet Connectivity | Completed |
| 6 | Network Security | Completed |
| 7 | Troubleshooting and Network Validation | Completed |
| 8 | Professional Documentation | Completed |

## Network Services

The project includes centralized network services:

- DHCP Server: 192.168.200.10
- Internal Web Server: 192.168.200.20
- Internal FTP Server: 192.168.200.30
- Public Web Server: 198.51.100.10

DNS records were configured for internal and public domain name resolution.

## Network Security

Security configurations include:

- Router console and privileged access protection
- Local user authentication
- SSH version 2 for remote device management
- Telnet access disabled
- Switch management access security
- Switch Port Security using sticky MAC addresses
- Unused switch ports assigned to VLAN 999 and administratively disabled

## Testing and Verification

The network was tested to verify:

- End-to-end connectivity between departments and sites
- OSPF neighbor relationships and routing tables
- DHCP address assignment
- DNS name resolution
- Internal Web and FTP services
- Public Web Server connectivity
- NAT/PAT translations
- SSH access and Telnet restrictions
- Switch Port Security configurations

All documented validation tasks were successfully completed.

## Repository Contents

- `Packet-Tracer/` – Cisco Packet Tracer project file.
- `Network-Topology/` – Final network topology diagram.
- `Documentation/` – Network design, addressing, routing, services, security, and testing documentation.
- `Configurations/` – Router and switch configurations.
- `Evidence/` – Screenshots and verification results.

## Disclaimer

This is an educational networking simulation developed using Cisco Packet Tracer.

The public IP addresses used in the ISP simulation belong to documentation-only address ranges and do not represent actual public Internet services.

---

**Project:** Multi-Site Enterprise Network Deployment  
**Platform:** Cisco Packet Tracer  
**Focus:** Enterprise Networking, Routing, Network Services, and Security
