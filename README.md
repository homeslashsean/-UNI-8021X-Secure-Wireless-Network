# Secure 802.1X Wireless Network

A group system report from a university network security course. We designed, built and tested centralized wireless authentication for a fictional multi-location fast food chain, using VLAN segmentation, WPA2-Enterprise, and Microsoft NPS as the RADIUS server against Active Directory.

Note: teammates' names and student IDs, the server hostname, client device names and MAC addresses, the university's router hostname, and the university WAN and DNS addresses have been redacted before posting this publicly. The lab configuration itself, tools used, and analysis are unchanged.

---

## The scenario

The group played a network consulting team. The client wanted staff to get onto the network and the internet with their own credentials, while keeping employee devices away from the administrative systems. It also had to scale, so onboarding new staff shouldn't mean reconfiguring the network.

The design separates the network into three VLANs: admin and servers (10), employees (20), and a dedicated jump gate (30). Putting the jump gate in its own VLAN was a deliberate change from the reference topology. A compromised employee device has to cross an extra, monitored boundary to get anywhere near the server, in line with NIST SP 800-53 SC-7 boundary protection.

## What's in here

The report covers:

- **Topology** - network diagram and the reasoning behind each design choice
- **Switch configuration** - port assignments, trunk and access ports, a trunk for the access point with a native management VLAN, unused ports shut down, and VTY lines locked to console-only management
- **Router configuration** - router-on-a-stick subinterfaces, NAT, DHCP relay, and an extended ACL (`EMPLOYEE-IN`) that allows DHCP, DNS, RDP to the jump gate and ping, while blocking the admin network
- **DHCP and DNS** - scopes and options per VLAN, an AD-integrated DNS zone, SRV record verification, and an external forwarder
- **RDP access control** - firewall scoping so only the jump gate VLAN can RDP to the server, plus SSH noted as an improvement
- **Wireless and RADIUS** - access point as the 802.1X authenticator, WPA2-Enterprise SSID mapped to the employee VLAN, NPS with PEAP / EAP-MSCHAPv2 and an AD group-based policy, including troubleshooting an NPS reason code 22 failure caused by a missing certificate
- **Validation** - laptops and phones authenticating successfully, wrong credentials denied and logged, and Nmap confirming the AP management interface was unreachable from the employee VLAN
- **Vulnerability scanning** - a Nessus Essentials scan of the DNS server that found plugin 33447 (DNS query ID prediction / cache poisoning, CVSS 6.8) caused by a narrow set of source ports, with source port randomization and DNSSEC recommended as fixes

## My role

My main implementation work was the Nessus configuration and testing. I also contributed to the feature list, scope and topology discussions, compiled the evidence and screenshots across the group, and revised and organized the final report. The time table at the end of the report breaks down each member's contribution.

## Tools used

- Cisco IOS (switch and router)
- Windows Server 2022 (AD DS, DNS, DHCP, NPS)
- Cambium cnPilot access point
- Nessus Essentials
- Nmap

## Skills demonstrated

| Area | Details |
|---|---|
| Network segmentation | VLAN design, trunking, router-on-a-stick, extended ACLs |
| Network hardening | Unused ports shut down, console-only switch management, scoped RDP |
| Identity and access | 802.1X, WPA2-Enterprise, RADIUS with NPS, AD group-based policy |
| Core services | DHCP relay and scopes, AD-integrated DNS, SRV records |
| Vulnerability assessment | Nessus scanning, CVSS interpretation, mitigation recommendations |
| Verification | Functional testing, Nmap from the client VLAN, NPS logs |
| Documentation | Consulting-style system report as part of a four-person team |
