# 06 – Testing and Verification Documentation

## Overview

This document summarizes the testing and verification performed after implementing the Multi-Site Enterprise Network.

The purpose was to confirm that network connectivity, routing, services, Internet access, and security configurations were functioning as expected.

## 1. End-to-End Connectivity Testing

Tests performed:

- PC-to-default-gateway connectivity
- Communication between PCs in the same department
- Communication between different departments
- Head Office to Branch Office connectivity
- Connectivity to internal servers
- Connectivity to the ISP router
- Connectivity to the public Web Server

Result: All documented connectivity tests passed.

## 2. Routing Verification

OSPF routing was verified on Router0, Router6, Router1, and Router2.

Tests performed:

- OSPF neighbor verification
- Routing table inspection
- Remote VLAN route verification
- WAN route verification
- Default route verification

Result:

- All three OSPF neighbor relationships reached FULL state.
- Remote networks were successfully learned.
- Default routes were verified across the enterprise network.

## 3. DHCP and DNS Validation

DHCP was tested using client devices from all six department networks.

Tested clients:

- PC0 – HR
- PC2 – IT
- PC4 – Finance
- PC6 – Management
- PC8 – Sales
- PC9 – Operations

Tests performed:

- Dynamic IP address assignment
- Default gateway assignment
- DNS server assignment
- Internal DNS resolution
- Public DNS resolution

Result: All documented DHCP and DNS tests passed.

## 4. Internal Network Services

The internal Web and FTP services were tested from Head Office and Branch Office clients.

Tests performed:

- Access to `www.company.local`
- FTP login
- FTP directory listing
- Access to internal server addresses

Tested clients:

- PC0 – Head Office
- PC8 – Branch Office

Result: Internal Web and FTP services were successfully accessed.

## 5. Internet Connectivity and NAT/PAT

Internet connectivity was tested through the simulated ISP network.

Tests performed:

- Public website access
- Public Web Server connectivity
- NAT/PAT translation verification
- Translation of private client addresses to the Router2 outside interface address

The NAT/PAT configuration was verified using the Router2 NAT translation table.

Example translated addresses:

- Inside Local: 192.168.10.100
- Inside Local: 192.168.50.100
- Inside Global: 203.0.113.2

Different port numbers were used to allow multiple internal connections to share the same outside IP address.

Result: Public website access and NAT/PAT translation tests passed.

## 6. Security Validation

Security configurations were verified across the routers and switches.

Tests performed:

- Router SSH access
- Telnet access restriction
- Router access security configuration
- Switch management security configuration
- Switch Port Security configuration
- Unused switch port shutdown
- VLAN 999 verification

Result:

- SSH access to all four internal routers was successful.
- Telnet access was blocked.
- Switch security configurations were verified.
- Endpoint Port Security configurations were verified.
- Unused ports were disabled.

## Final Verification Summary

| Test Category | Result |
|---|---|
| End-to-End Connectivity | Passed |
| OSPF Routing | Passed |
| DHCP Address Assignment | Passed |
| DNS Resolution | Passed |
| Internal Web Server | Passed |
| FTP Server | Passed |
| Public Web Server | Passed |
| NAT/PAT | Passed |
| Router SSH Security | Passed |
| Telnet Restriction | Passed |
| Switch Security Configuration | Verified |

## Conclusion

The Multi-Site Enterprise Network successfully completed the documented testing and verification activities.

The project demonstrates the implementation of a multi-site enterprise network with VLAN segmentation, dynamic routing, centralized network services, simulated Internet connectivity, NAT/PAT, and network security configurations.
