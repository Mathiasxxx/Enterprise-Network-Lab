# Enterprise Network Lab

A hands-on enterprise network simulation built in **Cisco Packet Tracer** as part of my CCNA studies. The project demonstrates network segmentation, inter-VLAN routing, gateway redundancy, secure switch administration and systematic troubleshooting.

I configured and tested the simulated devices myself, using AI-assisted guidance throughout the learning process.

## Network topology

```mermaid
graph TD
    R1["R1 · Primary gateway<br/>Cisco 2900 series"]
    R2["R2 · Standby gateway<br/>Cisco 2900 series"]
    SW1["SW1 · Layer 2 switch<br/>Management: 192.168.99.10"]
    R1 ---|"G0/0 — Gi0/1 · 802.1Q"| SW1
    R2 ---|"G0/0 — Gi0/2 · 802.1Q"| SW1
    SW1 ---|"Fa0/1 · VLAN 10"| ADMIN["ADMIN-PC"]
    SW1 ---|"Fa0/2 · VLAN 20"| IT["IT-PC"]
    SW1 ---|"Fa0/3 · VLAN 30"| GUEST["GUEST-PC"]
    SW1 ---|"Fa0/4 · VLAN 40"| SERVER["SERVER01<br/>192.168.40.10"]
```

The two routers use 802.1Q subinterfaces for all five VLANs. VLAN 99 is dedicated to management and has a switch virtual interface (SVI).

## IP addressing plan

All networks use a /24 subnet mask (255.255.255.0).

| VLAN | Department | Subnet | HSRP gateway | R1 | R2 |
|---:|---|---|---|---|---|
| 10 | ADMIN | 192.168.10.0/24 | 192.168.10.1 | 192.168.10.2 | 192.168.10.3 |
| 20 | IT | 192.168.20.0/24 | 192.168.20.1 | 192.168.20.2 | 192.168.20.3 |
| 30 | GUEST | 192.168.30.0/24 | 192.168.30.1 | 192.168.30.2 | 192.168.30.3 |
| 40 | SERVER | 192.168.40.0/24 | 192.168.40.1 | 192.168.40.2 | 192.168.40.3 |
| 99 | MANAGEMENT | 192.168.99.0/24 | 192.168.99.1 | 192.168.99.2 | 192.168.99.3 |

| Endpoint | IP address observed | Addressing |
|---|---|---|
| ADMIN-PC | 192.168.10.50 | DHCP |
| IT-PC | 192.168.20.50 | DHCP |
| GUEST-PC | 192.168.30.50 | DHCP |
| SERVER01 | 192.168.40.10 | Static |
| SW1 management SVI | 192.168.99.10 | Static |

## Technologies implemented

- VLAN segmentation and IEEE 802.1Q trunking
- Router-on-a-Stick and inter-VLAN routing
- HSRP gateway redundancy, failover and preemption
- DHCP pools for ADMIN, IT and GUEST
- Extended ACLs for guest traffic filtering
- Standard ACL restricting SSH administration
- SSH version 2 and a dedicated management VLAN
- PortFast and BPDU Guard on access ports

## High availability

R1 has HSRP priority 110 with preemption enabled; R2 has priority 100. Both routers share a virtual gateway address ending in .1 for each VLAN.

To test a failure, I shut down R1's G0/0 interface and verified that R2 became Active for all five HSRP groups. During the transition, initial ICMP tests showed 50% and 25% packet loss; subsequent pings succeeded. After restoring R1, it reclaimed the Active role through preemption.

![R2 active during failover](screenshots/06-hsrp-failover.png)

![R1 active after recovery](screenshots/08-hsrp-recovery.png)

## Network security

The extended ACL `GUEST-ISOLATION` is applied inbound to the VLAN 30 subinterface on both routers. It blocks IP traffic sourced from the guest subnet and destined for the ADMIN, IT, SERVER and MANAGEMENT networks, while allowing other traffic.

The switch uses SSH v2 with local authentication and a VTY access-class permitting only the IT subnet. Telnet is disabled on its VTY lines. Access ports use PortFast and BPDU Guard.

The ACL is stateless and intended for the lab's guest-subnet policy, not as a substitute for a production firewall or comprehensive anti-spoofing design.

![Guest ACL match counters](screenshots/09-guest-acl-counters.png)

## Verification and testing

| Test | Result | Evidence |
|---|---|---|
| VLAN access-port assignments | PASS | [VLAN verification](screenshots/01-vlan-verification.png) |
| Router subinterfaces | PASS | [Subinterface status on R2](screenshots/02-router-subinterfaces.png) |
| DHCP address allocation | PASS | [Bindings](screenshots/03-dhcp-bindings.png) · [Pools](screenshots/04-dhcp-pools.png) |
| Inter-VLAN routing before ACL deployment | PASS | Successful ping tests during lab |
| HSRP standby state | PASS | [R2 standby](screenshots/05-hsrp-standby.png) |
| HSRP failover | PASS | [R2 active](screenshots/06-hsrp-failover.png) |
| Connectivity recovery after failover | PASS | [Initial transition pings](screenshots/07-failover-ping-transition.png); subsequent pings succeeded |
| HSRP preemption | PASS | [R1 active again](screenshots/08-hsrp-recovery.png) |
| Guest network ACL | PASS | [Deny-rule counters](screenshots/09-guest-acl-counters.png) |
| Guest isolation during failover | PASS | [Blocked server/IT traffic, reachable gateway](screenshots/10-guest-isolation-during-failover.png) |
| SSH access from IT | PASS | [Successful login](screenshots/12-ssh-it-login.webp) |
| SSH access from ADMIN | BLOCKED | [Connection refused](screenshots/11-ssh-admin-denied.png) |
| SSH access from GUEST | BLOCKED | [Connection timeout](screenshots/10-guest-isolation-during-failover.png) |

### DHCP leases

![DHCP bindings for three VLANs](screenshots/03-dhcp-bindings.png)

### Secure remote administration

![Successful SSH login from IT workstation](screenshots/12-ssh-it-login.webp)

## Troubleshooting experience

| Issue | Investigation and resolution |
|---|---|
| Trunk ports missing from operational output | Used `show interfaces status` and `show cdp neighbors` to identify router cables on FastEthernet ports. Moved them to the intended GigabitEthernet trunk ports and verified trunking. |
| Duplicate virtual IP in VLAN 99 | Identified an HSRP group mismatch (group 0 vs. 99). Corrected the group configuration and verified Active/Standby roles. |
| Incorrect DHCP pool network | Corrected the ADMIN pool subnet and verified address allocation across the three client VLANs. |
| Initial ping packet loss | Repeated tests and checked `show ip arp`. Subsequent successful pings were consistent with initial ARP resolution. |
| CLI output interrupted by status messages | Configured synchronous console logging and re-enabled console logging after troubleshooting. |

Key verification commands:

```text
show vlan brief
show interfaces trunk
show interfaces status
show cdp neighbors
show ip interface brief
show ip route
show standby brief
show ip dhcp binding
show ip dhcp pool
show ip arp
show access-lists
show ip interface g0/0.30
```

## Repository structure

- `README.md` — project documentation, topology and addressing.
- `screenshots/` — original Packet Tracer screenshots from configuration and verification.
- Packet Tracer project (`.pkt`) — simulation file, once added to the repository root.

To explore the lab, open the Packet Tracer project in Cisco Packet Tracer. Use the addressing plan above and repeat the verification commands. Perform shutdown/failover tests only in the simulation. Restore R1's interface with `no shutdown` after testing.

## Known limitations and future improvements

- The single access switch remains a single point of failure; redundant switching is a potential improvement.
- DHCP runs on R1 only. HSRP provides gateway redundancy, not redundant DHCP service.
- There is no WAN or Internet connection; NAT/PAT and external routing were not implemented.
- The lab uses basic local authentication and simulated credentials. Production deployments would use stronger management controls, AAA, monitoring and appropriate security policies.
- Future extensions could include redundant switching, DHCP redundancy, centralized logging and Python-based network automation.

This is a simulated learning environment, not a production deployment.

## Author

**Mathias Fjallborg**  
Network Technology | CCNA Studies | IT Infrastructure
