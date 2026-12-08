# Wireless LAN Controller

## Objective

Learn how a wireless LAN controller (WLC) manages a lightweight access point and how wireless clients can be placed in a different VLAN from the wireless management devices.

## Wireless Network Configuration

In addition to the standalone Guest-AP used in Lab 04, I added HQ-WLC and HQ-LAP to the network.

| Device | IPv4 address | Subnet mask | Default gateway | Address assignment |
| --- | --- | --- | --- | --- |
| HQ-WLC | 192.168.40.4 | 255.255.255.0 | 192.168.40.1 | Static |
| HQ-LAP | 192.168.40.51 | 255.255.255.0 | 192.168.40.1 | DHCP (observed lease) |

On HQ-WLC, I configured a WLAN with the following settings:

| Setting | Value |
| --- | --- |
| Name and SSID | CAFE-WLC-TEST |
| Client VLAN | 30 (GUESTS) |
| Authentication | WPA2-PSK |
| Encryption | AES |
| Central control | Local switching, central authentication |

The lab wireless password is not included in this document.

With local switching, the lightweight AP forwards client traffic locally to the wired network while the controller manages the WLAN and centrally handles authentication. The AP and WLC use VLAN 40 for management, while the WLAN is mapped to VLAN 30 for client traffic.

## Switch Configuration

I checked HQ-SW1 using:

```
show interfaces trunk
show vlan brief
```

The output confirmed the following trunk settings:

| Port | Encapsulation | Native VLAN | Allowed VLANs |
| --- | --- | --- | --- |
| Fa0/20 | 802.1Q | 40 | 30,40 |
| Fa0/21 | 802.1Q | 40 | 30,40 |

Both VLANs were active and forwarding on these trunks. VLAN 30 and VLAN 40 were also allowed and forwarding on the trunk to HQ-R1 (Gi0/1).

## Client Configuration and Testing

I ran `ipconfig /all` on Guest-Laptop and confirmed the following settings on its Wireless0 interface:

| Setting | Value |
| --- | --- |
| IPv4 address | 192.168.30.52 |
| Subnet mask | 255.255.255.0 |
| Default gateway | 192.168.30.1 |
| DHCP server | 192.168.30.1 |
| DNS server | 198.51.100.10 |

I then tested the laptop's connectivity:

```
ping 192.168.30.1
ping 192.168.10.1
ping 198.51.100.10
```

| Destination | Result |
| --- | --- |
| Guest gateway (192.168.30.1) | 4/4 replies |
| Employee gateway (192.168.10.1) | 0/4 echo replies; destination host unreachable |
| Internet-Server (198.51.100.10) | 4/4 replies |

These tests confirmed wireless client connectivity in the Guest subnet, access to the simulated internet and the expected restriction on reaching the Employee gateway. The laptop also had a global IPv6 address in the 2001:DB8:30::/64 prefix and a link-local default gateway of FE80::1.

## Wireless Association Verification

I opened Desktop > PC Wireless on Guest-Laptop and checked Link Information. The connected SSID was CAFE-WLC-TEST, the security type was WPA2-Personal, and the IPv4 address was 192.168.30.52. This confirmed the client was connected to the intended wireless network.

## Remaining Verification

HQ-LAP received a valid management address through DHCP, but its Primary Controller field displays 0.0.0.0. This does not by itself establish whether the AP has joined a controller. I tried opening `https://192.168.40.4` from IT-PC to check the controller's registered access points, but the browser displayed Server Reset Connection. The cause has not been confirmed. Direct confirmation of AP registration and the exact device-to-port mapping of Fa0/20 and Fa0/21 are still pending. The successful client tests and SSID association do not by themselves verify controller registration.

## What I Learned

- A standalone AP and a controller-managed AP are different ways to provide wireless access.
- A WLC can centrally manage WLAN settings and authentication.
- Management traffic and wireless client traffic can use separate VLANs.
- Trunks can carry multiple VLANs, with untagged traffic assigned to the native VLAN.
- DHCP and ping tests help verify client addressing, connectivity and access restrictions.
- Successful client pings do not by themselves prove that a lightweight AP has joined its controller or that the client is using a particular SSID.
