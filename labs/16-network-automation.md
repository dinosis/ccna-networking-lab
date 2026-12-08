# Network Automation - Network Controller

## Objective

Learn how a network controller can discover devices and monitor network health from a central interface instead of checking each device individually through the CLI.

## Controller Configuration

I added HQ-NC1 to the IT network in VLAN 40. I checked its configuration under Config > Settings and GigabitEthernet0.

| Setting | Value |
| --- | --- |
| Interface | GigabitEthernet0 |
| IPv4 address | 192.168.40.52 |
| Subnet mask | 255.255.255.0 |
| Default gateway | 192.168.40.1 |
| DNS server | 198.51.100.10 |
| Address assignment | DHCP |

GigabitEthernet1 does not have an IPv4 address configured. The controller address is an observed DHCP lease and may change.

## Controller Access and Verification

From IT-PC, I tested connectivity using:

```
ping 192.168.40.52
```

All four packets received replies with 0% packet loss. I then opened the web browser and accessed `http://192.168.40.52` to view the controller interface.

## Device Discovery

Under Provisioning > Discovery, I found the completed discovery task `nc-lab`. The controller also showed completed inventory management and new device detection tasks. An internal health check was in progress, and another health check was marked complete.

Under Network Device, I reviewed the following inventory entries:

| IP address | Device |
| --- | --- |
| 192.168.40.2 | HQ-SW1 (shown as a switch in inventory) |
| 192.168.40.4 | HQ-WLC (identified from its configuration) |
| 192.168.40.51 | HQ-LAP (identified from its observed DHCP address) |
| 172.16.99.2 | EDGE-R1 (identified from its configuration) |
| 192.168.40.55 | Not identified |

Only HQ-SW1 had a visible hostname and device type in the inventory screenshot. The other entries do not prove that each device was successfully authenticated or fully managed.

## Network Health Monitoring

I reviewed the controller dashboard and found the following results:

| Metric | Result |
| --- | --- |
| Hosts | 10 |
| Hosts reachable by ping | 90% (9 of 10) |
| Network devices | 5 |
| Managed devices (inventory summary) | 80% (4 of 5) |
| Managed devices (health graph) | 100% |
| QoS scopes and policies | 0 each |

The managed device percentage differed between the graph and the inventory summary. I have not confirmed the reason for this difference or identified the unmanaged device or unreachable host.

## What I Learned

- A network controller provides a central place to discover devices and monitor network health.
- Device discovery and successful device management are not the same thing.
- Ping helps verify reachability, but it does not confirm that a controller can authenticate to a device or manage its configuration.
- The dashboard can help identify problems that need further investigation.
- Centralized management can reduce the need to check devices one at a time using the CLI.

## Next Steps

I have verified controller access, discovery and monitoring. I still need to review the discovery settings and individual management states. REST API requests, scripts and automated configuration changes have not been verified in this lab.
