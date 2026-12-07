# Network Management

## Objective

Learn how to manage network devices remotely, synchronize their clocks and collect log messages on a central server.

## Management Server

I configured HQ-MGMT-SERVER with a static IP address of 192.168.70.20/24 and a default gateway of 192.168.70.1. NTP, Syslog and TFTP are enabled on the server. DNS is disabled on this server.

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

TFTP is enabled on HQ-MGMT-SERVER. It can be used to transfer configuration files between network devices and the server. A configuration backup and restore test has not yet been documented.

## Verification

I confirmed the management server settings and the NTP, logging and SSH configuration in the running configurations of HQ-R1 and EDGE-R1.

The following checks still need to be completed or recorded:

- Check NTP synchronization using `show ntp status` and `show ntp associations` where supported.
- Confirm that the management server receives Syslog messages.
- Test an SSH connection from IT-PC and confirm a connection from an Employee PC is denied.
- Test a configuration backup to TFTP using a lab-only configuration without sensitive credentials.

## What I Learned

- How NTP helps keep network device clocks synchronized.
- Why collecting logs centrally is useful for troubleshooting.
- How SSH provides encrypted remote access to network devices.
- How an access-class on VTY lines can restrict remote administration to the IT subnet.
- The purpose of TFTP for transferring configuration files.
