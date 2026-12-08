# Network Management

## Objective

Learn how to manage network devices remotely, synchronize their clocks and collect log messages on a central server.

## Management Server

I configured HQ-MGMT-SERVER with a static IP address of 192.168.70.20/24 and a default gateway of 192.168.70.1. NTP, Syslog and TFTP are enabled on the server. DNS is disabled on this server. NTP authentication is disabled for this lab.

## NTP Configuration

On HQ-R1 and EDGE-R1, I configured the same NTP server:

```
ntp server 192.168.70.20
```

NTP allows network devices to synchronize their clocks to a common time source. Accurate timestamps make it easier to compare log messages when troubleshooting.

## Centralized Logging

I configured HQ-R1 and EDGE-R1 to send log messages to HQ-MGMT-SERVER:

```
service timestamps log datetime msec
logging 192.168.70.20
```

A central Syslog server makes it possible to review events from multiple network devices in one place.

## SSH and Remote Access Restrictions

I configured SSH version 2 and a domain name on the routers. Local user accounts are configured for authentication. Passwords and password hashes are not included in this documentation.

```
ip domain-name cafe.local
ip ssh version 2
access-list 10 permit 192.168.40.0 0.0.0.255

line vty 0 4
 access-class 10 in
 login local
 transport input ssh
exit
```

On EDGE-R1, the same VTY settings are also configured for lines 5 through 15:

```
line vty 5 15
 access-class 10 in
 login local
 transport input ssh
exit
```

SSH encrypts remote management sessions. ACL 10 restricts incoming VTY connections to source addresses in the IT subnet (192.168.40.0/24). This is a management-access restriction, not a general traffic filter.

## TFTP

TFTP is enabled on HQ-MGMT-SERVER. It can be used to transfer configuration files between network devices and the server. I backed up HQ-R1's running configuration to the management server using:

```
copy running-config tftp:
```

I used 192.168.70.20 as the remote host and HQ-R1-backup as the filename. I checked the TFTP file list on HQ-MGMT-SERVER and confirmed that the backup was present. I have not tested restoring the configuration. TFTP does not provide encryption or authentication, so I only use it for this simulated lab.

## Verification

I confirmed the management server settings and the NTP, logging and SSH configuration in the running configurations of HQ-R1 and EDGE-R1.

On HQ-R1, I ran:

```
ping 192.168.70.20
show ntp associations
show ntp status
show clock
```

The ping succeeded (5/5). NTP was initially unsynchronized at stratum 16. The association later displayed the management server as the selected system peer, but the clock status was still unsynchronized. After more simulated time, two consecutive status checks showed:

```
Clock is synchronized, stratum 2, reference is 192.168.70.20
```

The clock offset was 0.00 msec and the loopfilter state was CTRL. This confirmed synchronization on HQ-R1. EDGE-R1's synchronization has not been checked.

On HQ-MGMT-SERVER, I checked the Syslog service and saw messages from 192.168.70.1, including a configuration event. This confirmed that HQ-R1 was sending logs to the server. I also confirmed the presence of the HQ-R1 backup in the TFTP file list.

SSH is configured, but I still need to test access from IT-PC and confirm that an Employee PC is denied. I have not verified Syslog delivery from EDGE-R1 or a TFTP restore.

## What I Learned

- How NTP helps keep network device clocks synchronized.
- Why collecting logs centrally is useful for troubleshooting.
- How SSH provides encrypted remote access to network devices.
- How an access-class on VTY lines can restrict remote administration to the IT subnet.
- The purpose of TFTP for transferring configuration files.
