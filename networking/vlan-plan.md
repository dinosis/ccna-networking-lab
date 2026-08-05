# VLAN Plan

## Overview

Northstar Coffee Group will use VLANs to separate departments and device types. Segmentation improves security, reduces unnecessary network access and makes troubleshooting easier.

## Head Office VLANs

| VLAN ID | VLAN Name | Purpose | Example Devices |
|---|---|---|---|
| 10 | Management | Managers and company administrators | Management laptops and desktops |
| 20 | Employees | General office employees | Employee computers |
| 30 | POS | Point-of-sale systems | POS terminals |
| 40 | Guest | Customer and visitor Wi-Fi | Personal phones and laptops |
| 50 | Cameras-IoT | Security cameras and connected devices | Cameras and smart devices |
| 60 | Sales | Sales representatives and managers | Sales laptops |
| 70 | Servers | Internal company services | Domain controller, file server and help-desk server |
| 99 | Network-Management | Administration of network equipment | Routers, switches and access points |

## Café Downtown VLANs

| VLAN ID | VLAN Name | Purpose | Example Devices |
|---|---|---|---|
| 20 | Employees | Café staff devices | Staff computers and tablets |
| 30 | POS | Point-of-sale systems | POS terminals |
| 40 | Guest | Customer Wi-Fi | Customer devices |
| 50 | Cameras-IoT | Security cameras and connected devices | Cameras and IoT devices |
| 99 | Network-Management | Network equipment administration | Router, switch and access point |

## Café North VLANs

The second café will use the same VLAN structure as Café Downtown but will use a different IP-address range.

## Access Requirements

### Management

Management users require access to:

- Company servers
- Sales systems
- Finance systems
- Printers
- Internet services

### Employees

Employees require access to:

- Shared company resources
- Printers
- Approved internal services
- Internet services

Employees should not have access to:

- Network-management interfaces
- Security camera administration
- Unnecessary finance systems

### Sales

Sales users require access to:

- CRM platform
- Company email
- Shared sales documents
- Network printer
- Internet services

Sales users should not have direct access to:

- POS terminals
- Security cameras
- Network-management interfaces

### POS

POS terminals should communicate only with:

- Required payment and sales services
- Approved company servers
- Internet services required for payment processing

POS terminals should be isolated from guest and general employee devices.

### Guest Wi-Fi

Guest devices should have:

- Internet access

Guest devices should not have access to:

- Company computers
- POS systems
- Servers
- Cameras
- Network equipment

### Cameras and IoT

Cameras and IoT devices should be isolated from employee and guest devices. Only authorized management or IT users should be able to administer them.
