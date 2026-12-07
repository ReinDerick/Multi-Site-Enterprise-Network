# 04 – Network Services Documentation

## Overview

This document describes the centralized network services implemented in the enterprise network.

The Server Network provides DHCP, DNS, internal Web, and FTP services.

## Server Inventory

| Server | IP Address | Services |
|---|---|---|
| DNS/DHCP Server | 192.168.200.10 | DNS and DHCP |
| Internal Web Server | 192.168.200.20 | HTTP |
| Internal FTP Server | 192.168.200.30 | FTP |
| Public Web Server | 198.51.100.10 | HTTP |

## DHCP Configuration

The centralized DHCP server dynamically assigns IP addresses to department clients.

The following DHCP pools were configured:

| DHCP Pool | Network | Default Gateway |
|---|---|---|
| HR_POOL | 192.168.10.0/24 | 192.168.10.1 |
| IT_POOL | 192.168.20.0/24 | 192.168.20.1 |
| FINANCE_POOL | 192.168.30.0/24 | 192.168.30.1 |
| MANAGEMENT_POOL | 192.168.40.0/24 | 192.168.40.1 |
| SALES_POOL | 192.168.50.0/24 | 192.168.50.1 |
| OPERATIONS_POOL | 192.168.60.0/24 | 192.168.60.1 |

DHCP configuration details:

- Subnet mask: 255.255.255.0
- Starting address: .100
- DNS Server: 192.168.200.10
- Maximum users: 50

DHCP relay functionality was configured using:

`ip helper-address 192.168.200.10`

This allows clients in remote VLANs to obtain IP addresses from the centralized DHCP server.

## DNS Configuration

The DNS server uses the following records:

| Domain Name | IP Address |
|---|---|
| www.company.local | 192.168.200.20 |
| internal.company.local | 192.168.200.30 |
| www.public-example.com | 198.51.100.10 |

DNS allows clients to access network services using domain names instead of IP addresses.

## Internal Web Server

The internal Web Server is configured at:

`192.168.200.20`

Website:

`http://www.company.local`

The website was successfully accessed from internal client devices.

## FTP Server

The FTP Server is configured at:

`192.168.200.30`

Domain:

`internal.company.local`

FTP login and directory listing were successfully tested from Head Office and Branch Office clients.

## Public Web Server

The public Web Server is configured at:

`198.51.100.10`

Domain:

`www.public-example.com`

The public website was successfully accessed from internal clients through the simulated ISP network.

## Network Services Verification

The following tests were completed:

- DHCP address assignment
- DNS name resolution
- Internal website access
- FTP authentication and directory listing
- Public website access
- Network connectivity to the servers

All documented network service tests passed.
