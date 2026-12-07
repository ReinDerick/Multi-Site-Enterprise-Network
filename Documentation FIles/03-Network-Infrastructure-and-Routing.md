# 03 – Network Infrastructure and Routing Documentation

## Overview

This document describes the network infrastructure, router and switch inventory, and routing configuration used in the Multi-Site Enterprise Network Deployment.

## Router Inventory

| Router | Role |
|---|---|
| Router0 | Head Office – HR and IT |
| Router6 | Head Office – Finance and Management |
| Router1 | Branch Office |
| Router2 | Server Network and ISP Connection |
| Router4 | ISP Router |

## Switch Inventory

| Switch | Network / Department |
|---|---|
| Switch0 | HR |
| Switch1 | IT |
| Switch2 | Finance |
| Switch3 | Management |
| Switch4 | Sales |
| Switch5 | Operations and Printer |
| Switch6 | Server Network |

## WAN Infrastructure

The four internal enterprise routers are interconnected using serial point-to-point links.

| Connection | Network | Router Addresses |
|---|---|---|
| Router0 – Router6 | 172.16.10.0/30 | .1 / .2 |
| Router6 – Router1 | 172.16.10.4/30 | .5 / .6 |
| Router1 – Router2 | 172.16.10.8/30 | .9 / .10 |

The enterprise network connects to the ISP through Router2.

## Dynamic Routing – OSPF

OSPF was configured on all four internal enterprise routers.

Configuration details:

- Routing Protocol: OSPF
- Process ID: 1
- Area: 0
- Participating Routers: Router0, Router6, Router1, Router2
- OSPF Neighbor Relationships: 3
- Expected Neighbor State: FULL

OSPF allows the enterprise routers to dynamically exchange network routing information.

## OSPF Neighbor Relationships

| Local Router | Neighbor Router | Neighbor State |
|---|---|---|
| Router0 | Router6 | FULL |
| Router6 | Router0 | FULL |
| Router6 | Router1 | FULL |
| Router1 | Router6 | FULL |
| Router1 | Router2 | FULL |
| Router2 | Router1 | FULL |

## Default Routing

Default routes were configured to provide connectivity toward the simulated ISP.

- Router2 uses a static default route toward Router4 at 203.0.113.1.
- Router1 uses a static default route toward Router2 at 172.16.10.10.
- Router1 advertises the default route through OSPF.
- Router0 and Router6 learn default routing information through OSPF.

## Routing Verification Commands

The following commands were used to verify routing:

| Command | Purpose |
|---|---|
| `show ip route` | Displays the routing table |
| `show ip ospf neighbor` | Displays OSPF neighbor relationships |
| `show ip protocols` | Displays routing protocol information |
| `show ip ospf database` | Displays the OSPF link-state database |

## Verification Results

- All three OSPF neighbor relationships reached FULL state.
- Remote department networks were learned through OSPF.
- Serial WAN networks appeared in the routing tables.
- Default routing was verified across the enterprise network.
- Internal routers successfully communicated across the multi-site topology.
