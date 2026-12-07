# 05 – Network Security Documentation

## Overview

Network security configurations were implemented to protect routers, switches, and endpoint access ports.

The objective was to improve device access security and reduce unauthorized network access.

## 1. Router Access Security

Router access security was configured on:

- Router0
- Router6
- Router1
- Router2
- Router4

Security configurations include:

- Enable secret password
- Local administrator account
- Console authentication
- VTY authentication using the local user database
- Password encryption service
- MOTD login banner
- SSH version 2
- RSA key generation
- Telnet access disabled

## 2. Switch Management Access Security

Switch management access security was configured on:

- Switch0
- Switch1
- Switch2
- Switch3
- Switch4
- Switch5
- Switch6

Configurations include:

- Enable secret password
- Local administrator account
- Console authentication
- VTY authentication
- Password encryption service
- MOTD banner
- SSH version 2
- RSA key generation
- SSH-only remote access configuration

Note: Switch management SSH login was not tested because management IP addresses were not assigned. The security configurations were verified on all seven switches.

## 3. Switch Port Security

Port Security was configured on endpoint access ports across all seven switches.

Configuration features:

- Access mode
- Port Security enabled
- Maximum one MAC address per port
- Sticky MAC address learning
- Restrict violation mode

Port Security was applied to endpoint-facing access ports, not trunk or uplink ports.

## 4. Unused Switch Port Protection

Unused switch ports were assigned to:

- VLAN ID: 999
- VLAN Name: PARKING_LOT

Unused ports were administratively disabled using the shutdown command.

This helps prevent unauthorized devices from connecting through unused switch interfaces.

## 5. SSH and Remote Access

SSH version 2 was configured to provide secure remote management.

Telnet access was disabled on the routers.

SSH connectivity was successfully tested on all four internal routers.

Telnet access was tested and blocked.

## 6. Security Verification Results

| Security Feature | Result |
|---|---|
| Router Console Security | Verified |
| Router SSH Access | Passed |
| Router Telnet Restriction | Passed |
| Switch Management Security Configuration | Verified |
| Switch Port Security | Verified |
| Unused Port Shutdown | Verified |
| VLAN 999 Parking Lot | Verified |

## Conclusion

The network security configuration provides basic device access protection, secure remote management, and endpoint port protection throughout the enterprise network.
