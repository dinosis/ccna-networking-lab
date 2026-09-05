# Basic LAN Troubleshooting

-Exercise 1: Incorrect client IP address

Employee-PC-1 was manually switched from DHCP to static IP address

Incorrect IP configuration:

- IP address: 192.168.20.1
- Subnet Mask: 255.255.255.0
- Default Gateway: 192.168.10.1

Employee-PC-1 was unable to ping the router at 192.168.10.1
However, Employee-PC-2 was still able to send and receive pakcets using ping at 192.168.10.1

The other devices were functioning normally, which indicated that the problem was isolated to EMPLOYEE-PC-1.
The IP configuration of EMPLOYEE-PC-1 was checked and compared with the working devices.
EMPLOYEE-PC-1 was configured on the 192.168.20.0/24 network while the rest of the LAN was using 192.168.10.0/24. Therefore, EMPLOYEE-PC-1 had an IP address belonging to the wrong subnet.

EMPLOYEE-PC-1 was changed back to DHCP.

The router then assigned it a valid address from the 192.168.10.0/24 network.

After switching back to DHCP, EMPLOYEE-PC-1 successfully pinged:
192.168.10.1

### Lesson Learned

A problem affecting only one computer does not necessarily indicate a network-wide failure.

When other devices are working correctly, checking the affected device's:

- IP address
- Subnet mask
- Default gateway
- DNS configuration


## Exercise 2: Cable disconnected

Employee-PC-1's cable has been disconnected from HQ-SW1.

Employee-PC-1 is unable to reach the network. I reviewed the PC’s network configuration using ipconfig. It still showed the valid IP address 192.168.10.50, which was on the correct subnet.

Pinging the router with ```ping 192.168.10.1``` resulted in Request timed out. 

I then pinged the router from Employee-PC-2 and received successful replies. This indicated that the issue was isolated to Employee-PC-1 rather than affecting the entire network.

On HQ-SW1, I ran ```show ip interface brief```. FastEthernet0/1 showed ```down/down```, indicating that the switch was not detecting an active physical connection on that port.

I inspected the connection between Employee-PC-1 and HQ-SW1 and found that the cable was disconnected. After reconnecting it, the interface returned to ```up/up``` and Employee-PC-1 could successfully ping the router.


### Lesson Learned

A PC may still display a valid IP address even when it is not physically connected to the network.

When other devices are working and the affected PC has a valid IP configuration, its cable, link indicators, and switch-port status should be checked. The switch interface status helps confirm whether a physical connection is active.

## Exercise 3: Router interface shutdown


The router interface connected to the switch was configured with the `shutdown` command.

Each device was unable to ping the router using:

```
ping 192.168.10.1
```

The PCs could still communicate with each other because they were on the same subnet and connected through the network switch.

In the HQ-R1 CLI, I ran:

```
show ip interface brief
```

`GigabitEthernet0/0` showed `administratively down/down`, indicating that the interface had been disabled.

I then ran:

```
show running-config
```

The `shutdown` command appeared under `GigabitEthernet0/0`, confirming why the interface was disabled.

I restored the interface using:

```
enable
configure terminal
interface gigabitEthernet0/0
no shutdown
end
```

The CLI reported that the interface and line protocol had changed state to up.

I confirmed the repair by running:

```
show ip interface brief
```

`GigabitEthernet0/0` now showed `up/up`.

Finally, I used `ping 192.168.10.1` from each PC and confirmed that every device could reach HQ-R1.

### Lessons Learned

When a router interface is disabled, devices cannot reach the router. However, devices on the same subnet can still communicate through the switch.

`show ip interface brief` displays the interface’s current status, while `show running-config` reveals whether the interface was disabled using the `shutdown` command. Using `no shutdown` restored the interface and returned it to `up/up`.


## Exercise 4: DHCP Pool Removed

The router’s DHCP pool was removed using:

```
no ip dhcp pool HQ-LAN
```

I ran `ipconfig /all` on Employee-PC-1. It showed the address `169.254.136.153`, indicating that the PC requested a DHCP address but did not receive one.

I checked another PC, which still displayed a valid `192.168.10.x` address. This did not prove that DHCP was working because the PC could still be using an unexpired lease.

I forced Employee-PC-1 to request another address by selecting **Static** and then **DHCP**. The request failed again.

I configured Employee-PC-1 with a temporary unused static address under `FastEthernet0`:

* IP address: `192.168.10.50`
* Subnet mask: `255.255.255.0`
* Default gateway: `192.168.10.1`

I successfully pinged `192.168.10.1` using the static address. This proved that the PC, cable, switch, and router interface were working and helped isolate the problem to DHCP.

I ran `show ip interface brief` on HQ-R1. `GigabitEthernet0/0` showed `up/up`, confirming that the router’s LAN interface was operational.

I ran `show ip dhcp binding`, but no DHCP bindings appeared.

I then ran `show ip dhcp pool`. No pool information appeared, confirming that the router had no configured DHCP pool and identifying the root cause.

I recreated the DHCP pool using:

```
enable
configure terminal
ip dhcp pool HQ-LAN
network 192.168.10.0 255.255.255.0
default-router 192.168.10.1
end
```

I verified that DHCP was functioning by forcing Employee-PC-1 to request an address again.

I ran `ipconfig /all` and confirmed that the PC received the valid address `192.168.10.50`.

I pinged the router and another PC to confirm network connectivity.

Finally, I ran `show ip dhcp binding` and confirmed that the new DHCP lease appeared.

### Lessons Learned

* Existing devices may continue working with unexpired leases when DHCP fails.
* New and renewing devices experience the problem first.
* A `169.254.x.x` address indicates that the client failed to obtain an address through DHCP.
* Successful communication using a static address helps isolate the problem to DHCP.
* `show ip interface brief` checks interface status, not DHCP status.
* `show ip dhcp pool` displays configured DHCP pools and address availability.
* `show ip dhcp binding` displays addresses currently leased to clients.


# VLAN Access Mode

Employee-PC-2 was reconfigured to VLAN 20 instead of VLAN 10. Therefore unable to communicate with the other computers on the same VLAN.

I ran `ipconfig` on Employee-PC-2 and it showed an IP of 192.168.10.50 which is the correct subnet. An IP address does not reveal switch-port VLAN membership.

Testing with `ping` confirmed that the PC could not reach its intended gateway or another Employee device. `show vlan brief` and `show interfaces fastEthernet0/2 switchport` revealed that FastEthernet0/2 was assigned to the wrong VLAN.

Reassigning FastEthernet0/2 to VLAN 10 restored communication with the Employee network. 

I ran `ping 192.168.10.1` and `ping 192.168.10.51` to verify if Employee-PC-2 could communicate with both devices within the same VLAN but I received a "request timed out" error. 

I went into the HQ-SW1 CLI and ran `show vlan brief` showing that Fa0/2 was in the 20 POS section instead of the 10 Employees section. I then ran `show interfaces fastEthernet0/2 switchport` and it showed under Access Mode VLAN: 10 POS confirming that Employee-PC-2's VLAN was incorrectly configured.

I ran:

```
enable
configure terminal
interface fastEthernet0/2
switchport access vlan 10
end
```
I retested to confirm that Employee-PC-2 was now in the VLAN 10. I ran `show vlan brief` showing that Fa0/2 was in the Employees section. I then ran `show interfaces fastEthernet0/2 switchport` showing that Access Mode VLAN: 10 Employees.

From Employee-PC-2 I ran `ping 192.168.10.1` and `ping 192.168.10.51` both received successful packets transmission indicating that communication and configuration was correctly reconfigured.

## Lessons Learned


A PC can retain a valid IP address from an unexpired DHCP lease even when its switch port is assigned to the wrong VLAN. Employee-PC-2 still had a valid `192.168.10.x` address, but its traffic was being placed in VLAN 20.

Testing with `ping` confirmed that the PC could not reach its intended gateway or another Employee device. `show vlan brief` and `show interfaces fastEthernet0/2 switchport` revealed that FastEthernet0/2 was assigned to the wrong VLAN.

Reassigning FastEthernet0/2 to VLAN 10 restored communication with the Employee network.
By checking if Employee-PC-2 can establish communication with ping I saw that packets were not being sent or received. I then went to the HQ-SW1 to verify the PCs VLAN configuration and it showed that Employee-PC-2 was in fact not in the correct VLAN.

Once Employee-PC-2 was reconfigured to be in the correct VLAN and retested, communication was re-established with the other devices in the Employees VLAN. 
