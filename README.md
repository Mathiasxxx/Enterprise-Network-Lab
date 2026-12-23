
# Enterprise Network Lab

## Project Overview

A hands-on enterprise network simulation built in Cisco Packet Tracer to develop and demonstrate practical networking, security, redundancy and troubleshooting skills.

This project was completed as part of my CCNA studies, with AI-assisted guidance and hands-on configuration and testing.

## Network Architecture

- 2 Cisco 2900 Series Routers
- 1 Cisco Layer 2 Switch
- 3 Client Workstations
- 1 Server
- 5 VLANs

## Technologies Implemented

- VLAN segmentation
- IEEE 802.1Q trunking
- Router-on-a-Stick
- Inter-VLAN routing
- HSRP gateway redundancy
- HSRP failover and preemption
- DHCP
- Extended and Standard ACLs
- SSH version 2
- PortFast and BPDU Guard
- Dedicated Management VLAN

## Network Topology

```mermaid
graph TD
    R1["R1 - Primary Router"] --- SW1["SW1 - Access Switch"]
    R2["R2 - Standby Router"] --- SW1
    SW1 --- A["ADMIN - VLAN 10"]
    SW1 --- B["IT - VLAN 20"]
    SW1 --- C["GUEST - VLAN 30"]
    SW1 --- D["SERVER - VLAN 40"]
    SW1 --- E["Management SVI - VLAN 99"]
```

## IP Addressing Plan

| VLAN | Department | Subnet | Virtual Gateway |
|---|---|---|---|
| 10 | ADMIN | 192.168.10.0/24 | 192.168.10.1 |
| 20 | IT | 192.168.20.0/24 | 192.168.20.1 |
| 30 | GUEST | 192.168.30.0/24 | 192.168.30.1 |
| 40 | SERVER | 192.168.40.0/24 | 192.168.40.1 |
| 99 | MANAGEMENT | 192.168.99.0/24 | 192.168.99.1 |

R1 uses .2 and R2 uses .3 in each subnet.

## High Availability

HSRP provides redundant default gateways across all five VLANs.

- R1: Priority 110 with preemption
- R2: Priority 100
- Automatic gateway failover
- Automatic recovery of the primary router

## Network Security

- Guest traffic is blocked from internal VLANs.
- Guest isolation is maintained during router failover.
- SSH management is restricted to the IT VLAN.
- Telnet is disabled on switch VTY lines.
- Access ports use PortFast and BPDU Guard.

## Verification and Testing

| Test | Result |
|---|---|
| DHCP address allocation | PASS |
| Inter-VLAN routing before ACL deployment | PASS |
| HSRP failover | PASS |
| HSRP preemption | PASS |
| Guest network isolation | PASS |
| Guest isolation during failover | PASS |
| SSH access from IT VLAN | PASS |
| Unauthorized SSH access | BLOCKED |

## Troubleshooting Experience

During implementation, several configuration issues were identified and resolved:

- Incorrect switch port assignments
- HSRP group mismatch causing duplicate IP addresses
- Incorrect DHCP network configuration
- Initial ICMP packet loss associated with ARP resolution

Verification commands included:

- show vlan brief
- show interfaces trunk
- show cdp neighbors
- show ip interface brief
- show ip route
- show standby brief
- show ip dhcp binding
- show ip arp
- show access-lists

## Known Limitations

- The access switch is a single point of failure.
- DHCP is hosted on R1 without redundancy.
- No external WAN or Internet connectivity.
- This is a simulated learning environment, not a production deployment.

## Future Improvements

- Redundant switching
- Redundant DHCP services
- Centralized logging and monitoring
- AAA authentication
- Network automation using Python

## Author

Mathias Fjallborg

Network Technology | CCNA Studies | IT Infrastructure
