# Basic LAN Troubleshooting

## Objective

Practice identifying and resolving basic network connectivity problems in Cisco Packet Tracer.

## Exercise 1: Incorrect Client IP Address

### Problem

Employee-PC-1 was manually switched from DHCP to a static IP address with the following configuration:

| Setting | Value |
| --- | --- |
| IP address | 192.168.20.1 |
| Subnet mask | 255.255.255.0 |
| Default gateway | 192.168.10.1 |

Employee-PC-1 was unable to ping the router at `192.168.10.1`.

### Investigation and Root Cause

I pinged the router from Employee-PC-2 and received successful replies. The other devices were functioning normally, which indicated that the problem was isolated to Employee-PC-1.

I checked its IP configuration and compared it with the working devices. Employee-PC-1 was configured on the `192.168.20.0/24` network, while the rest of the LAN was using `192.168.10.0/24`. The PC had an IP address belonging to the wrong subnet.

### Solution and Verification

I changed Employee-PC-1 back to DHCP. The router assigned it a valid address from the `192.168.10.0/24` network.

I then ran:

```
ping 192.168.10.1
```

The ping was successful.

### What I Learned

- A problem affecting only one computer does not necessarily indicate a network-wide failure.
- When other devices are working correctly, checking the affected device's IP address, subnet mask and default gateway is a good starting point.
- DNS configuration is also worth checking if a device can reach IP addresses but cannot resolve hostnames.

## Exercise 2: Disconnected Cable

### Problem

Employee-PC-1's cable was disconnected from HQ-SW1, preventing it from reaching the network.

### Investigation and Root Cause

I checked the PC's network configuration using `ipconfig`. It still showed the valid IP address `192.168.10.50`, which was on the correct subnet.

I ran:

```
ping 192.168.10.1
```

The result was `Request timed out`. I then pinged the router from Employee-PC-2 and received successful replies. This indicated that the issue was isolated to Employee-PC-1.

On HQ-SW1, I ran:

```
show ip interface brief
```

FastEthernet0/1 showed `down/down`, indicating that the switch was not detecting an active connection on that port.

I inspected the connection between Employee-PC-1 and HQ-SW1 and found that the cable was disconnected.

### Solution and Verification

After reconnecting the cable, the switch interface returned to `up/up` and Employee-PC-1 could successfully ping the router.

### What I Learned

- A PC may still display a valid IP address even when it is not physically connected to the network.
- When other devices are working and the affected PC has a valid IP configuration, I should check its cable, link indicators and switch-port status.
- The switch interface status helps confirm whether a physical connection is active.

## Exercise 3: Router Interface Shutdown

### Problem

The router interface connected to the switch was disabled using the `shutdown` command.

None of the PCs could ping the router at `192.168.10.1`. However, the PCs could still communicate with each other because they were on the same subnet and connected through the switch.

### Investigation and Root Cause

On HQ-R1, I ran:

```
show ip interface brief
show running-config
```

GigabitEthernet0/0 showed `administratively down/down`. The `shutdown` command appeared under the interface in the running configuration, confirming that it had been manually disabled.

### Solution and Verification

I restored the interface using:

```
enable
configure terminal
interface gigabitEthernet0/0
no shutdown
end
```

The CLI reported that the interface and line protocol had changed state to up.

I ran `show ip interface brief` again and confirmed that GigabitEthernet0/0 showed `up/up`.

Finally, I ran `ping 192.168.10.1` from each PC and confirmed that every device could reach HQ-R1.

### What I Learned

- When a router interface is disabled, devices cannot reach the router through that interface. Devices on the same subnet can still communicate through the switch.
- `show ip interface brief` displays the current interface status.
- `show running-config` helps confirm why an interface is administratively down.
- `no shutdown` enables an interface that has been manually disabled.
