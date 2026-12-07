# 01 – Final Network Topology Documentation

## Overview

The network topology represents a multi-site enterprise network consisting of a Head Office, Branch Office, Server Network, and simulated ISP connection.

The topology was designed to provide communication between departments, centralized network services, and external network connectivity.

## Network Sections

### 1. Head Office

The Head Office contains four departments:

- HR – VLAN 10
- IT – VLAN 20
- Finance – VLAN 30
- Management – VLAN 40

The Head Office uses Router0 and Router6 to provide connectivity to its departmental networks.

### 2. Branch Office

The Branch Office contains:

- Sales – VLAN 50
- Operations – VLAN 60
- Shared Printer – VLAN 100

Router1 provides connectivity to the Branch Office networks.

### 3. Server Network

The Server Network contains:

- DNS/DHCP Server – 192.168.200.10
- Internal Web Server – 192.168.200.20
- Internal FTP Server – 192.168.200.30

Router2 provides connectivity to the Server Network.

### 4. ISP Network

The ISP network provides simulated external connectivity through Router4.

It includes a public Web Server:

- Public Web Server – 198.51.100.10

## Router Interconnections

The enterprise routers are connected in the following sequence:

Router0 ↔ Router6 ↔ Router1 ↔ Router2

Router2 is connected to the ISP router.

## Network Topology Diagram

The final Cisco Packet Tracer topology diagram is available in:

`Network-Topology/Final-Network-Topology.png`

## Packet Tracer Project

The complete network simulation is available in:

`Packet-Tracer/Multi-Site-Enterprise-Network.pkt`
