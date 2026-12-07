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

# Endpoint IP Addressing Table

| Device | Department / Network | VLAN | Assignment | IPv4 Address | Subnet Mask | Default Gateway | DNS Server | Connected Port |
|---|---|---:|---|---|---|---|---|---|
| PC0 | HR | 10 | DHCP | 192.168.10.100 | 255.255.255.0 | 192.168.10.1 | 192.168.200.10 | Switch0 Fa1/1 |
| PC1 | HR | 10 | Static | 192.168.10.20 | 255.255.255.0 | 192.168.10.1 | 192.168.200.10 | Switch0 Fa2/1 |
| PC2 | IT | 20 | DHCP | 192.168.20.100 | 255.255.255.0 | 192.168.20.1 | 192.168.200.10 | Switch1 Fa0/1 |
| PC3 | IT | 20 | Static | 192.168.20.20 | 255.255.255.0 | 192.168.20.1 | 192.168.200.10 | Switch1 Fa2/1 |
| PC4 | Finance | 30 | DHCP | 192.168.30.100 | 255.255.255.0 | 192.168.30.1 | 192.168.200.10 | Switch2 Fa0/1 |
| PC5 | Finance | 30 | Static | 192.168.30.20 | 255.255.255.0 | 192.168.30.1 | 192.168.200.10 | Switch2 Fa1/1 |
| PC6 | Management | 40 | DHCP | 192.168.40.100 | 255.255.255.0 | 192.168.40.1 | 192.168.200.10 | Switch3 Fa0/1 |
| PC7 | Management | 40 | Static | 192.168.40.20 | 255.255.255.0 | 192.168.40.1 | 192.168.200.10 | Switch3 Fa1/1 |
| PC8 | Sales | 50 | DHCP | 192.168.50.100 | 255.255.255.0 | 192.168.50.1 | 192.168.200.10 | Switch4 Fa3/1 |
| Laptop0 | Sales | 50 | Static | 192.168.50.20 | 255.255.255.0 | 192.168.50.1 | 192.168.200.10 | Switch4 Fa2/1 |
| PC9 | Operations | 60 | DHCP | 192.168.60.100 | 255.255.255.0 | 192.168.60.1 | 192.168.200.10 | Switch5 Fa0/1 |
| PC10 | Operations | 60 | Static | 192.168.60.20 | 255.255.255.0 | 192.168.60.1 | 192.168.200.10 | Switch5 Fa2/1 |
| Printer0 | Printer | 100 | Static | 192.168.100.10 | 255.255.255.0 | 192.168.100.1 | N/A | Switch5 Fa3/1 |
| DNS/DHCP Server | Servers | 200 | Static | 192.168.200.10 | 255.255.255.0 | 192.168.200.1 | N/A | Switch6 Fa1/1 |
| Internal Web Server | Servers | 200 | Static | 192.168.200.20 | 255.255.255.0 | 192.168.200.1 | N/A | Switch6 Fa2/1 |
| Internal FTP Server | Servers | 200 | Static | 192.168.200.30 | 255.255.255.0 | 192.168.200.1 | N/A | Switch6 Fa3/1 |
| Public Internet Server | Public LAN | N/A | Static | 198.51.100.10 | 255.255.255.0 | 198.51.100.1 | 192.168.200.10 | ISP LAN Fa0 |


## Notes

- All internal department gateways use the .1 address of their respective subnets.
- WAN serial links use /30 addressing.
- VLAN 999 is reserved as the unused-port parking VLAN.
- The ISP addresses use documentation-only TEST-NET ranges for simulation.
