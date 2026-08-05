# IP Addressing Plan

## Overview

Northstar Coffee Group will use private IPv4 addresses from the 10.0.0.0/8 range.

Each company location will receive a separate second octet:

- Head Office: 10.10.x.0/24
- Café Downtown: 10.20.x.0/24
- Café North: 10.30.x.0/24

The third octet will normally match the VLAN ID.

## Head Office

| VLAN ID | VLAN Name | Network | Default Gateway | Address Assignment |
|---|---|---|---|---|
| 10 | Management | 10.10.10.0/24 | 10.10.10.1 | DHCP |
| 20 | Employees | 10.10.20.0/24 | 10.10.20.1 | DHCP |
| 30 | POS | 10.10.30.0/24 | 10.10.30.1 | Static or reserved DHCP |
| 40 | Guest | 10.10.40.0/24 | 10.10.40.1 | DHCP |
| 50 | Cameras-IoT | 10.10.50.0/24 | 10.10.50.1 | Static or reserved DHCP |
| 60 | Sales | 10.10.60.0/24 | 10.10.60.1 | DHCP |
| 70 | Servers | 10.10.70.0/24 | 10.10.70.1 | Static |
| 99 | Network-Management | 10.10.99.0/24 | 10.10.99.1 | Static |

## Café Downtown

| VLAN ID | VLAN Name | Network | Default Gateway | Address Assignment |
|---|---|---|---|---|
| 20 | Employees | 10.20.20.0/24 | 10.20.20.1 | DHCP |
| 30 | POS | 10.20.30.0/24 | 10.20.30.1 | Static or reserved DHCP |
| 40 | Guest | 10.20.40.0/24 | 10.20.40.1 | DHCP |
| 50 | Cameras-IoT | 10.20.50.0/24 | 10.20.50.1 | Static or reserved DHCP |
| 99 | Network-Management | 10.20.99.0/24 | 10.20.99.1 | Static |

## Café North

| VLAN ID | VLAN Name | Network | Default Gateway | Address Assignment |
|---|---|---|---|---|
| 20 | Employees | 10.30.20.0/24 | 10.30.20.1 | DHCP |
| 30 | POS | 10.30.30.0/24 | 10.30.30.1 | Static or reserved DHCP |
| 40 | Guest | 10.30.40.0/24 | 10.30.40.1 | DHCP |
| 50 | Cameras-IoT | 10.30.50.0/24 | 10.30.50.1 | Static or reserved DHCP |
| 99 | Network-Management | 10.30.99.0/24 | 10.30.99.1 | Static |

## Addressing Conventions

- `.1` will normally be used as the default gateway.
- `.2` through `.49` will be reserved for network equipment, servers and other static devices.
- `.50` through `.199` will be used for DHCP clients.
- `.200` through `.254` will be reserved for future static devices and infrastructure.
- Servers, routers, switches, printers, POS systems and cameras should use static addresses or DHCP reservations.
- Employee, sales and guest devices should normally use DHCP.

## Initial Packet Tracer Lab

The first Packet Tracer exercise will use a simpler network before VLANs are introduced.

- Network: 192.168.10.0/24
- Router/default gateway: 192.168.10.1
- DHCP range: 192.168.10.50–192.168.10.150
- Devices: two employee computers, one POS computer and one guest computer
