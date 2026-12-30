# Regional Bank Headquarters – IP Addressing Plan

## 1. Overview

This document defines the IPv4 addressing scheme for the Regional Bank Headquarters Enterprise Network.

The network uses the private IPv4 address block:

**10.10.0.0/16**

The addressing plan is designed to support departmental segmentation, network management, wireless connectivity, internal services, printers, and the public-facing DMZ.

The design uses VLAN-based subnetting to separate departments and services into distinct broadcast domains.

The two distribution switches, DS1 and DS2, provide redundant default gateways using HSRP version 2.

## 2. Network Design Principles

The addressing scheme follows these principles:

- Each internal VLAN has a dedicated IPv4 subnet.
- Each VLAN uses an HSRP virtual IP address as its default gateway.
- The first usable IP address in each subnet is reserved for the HSRP virtual gateway.
- DS1 and DS2 use the next two usable addresses for their respective SVI interfaces.
- VLAN 200 is reserved for the DMZ and uses the firewall as its default gateway.
- VLAN 999 is reserved as the unused native VLAN and does not have an assigned IP subnet.
- Address allocation leaves room for the planned number of devices and future expansion.

## 3. VLAN and Subnet Allocation

| VLAN | Name | Network Address | Prefix | Subnet Mask | Usable Hosts |
|---|---|---|---|---|---:|
| 10 | Executive | 10.10.2.32 | /28 | 255.255.255.240 | 14 |
| 20 | Administration | 10.10.1.128 | /27 | 255.255.255.224 | 30 |
| 30 | Finance | 10.10.1.64 | /26 | 255.255.255.192 | 62 |
| 40 | HR | 10.10.1.224 | /27 | 255.255.255.224 | 30 |
| 50 | IT | 10.10.1.160 | /27 | 255.255.255.224 | 30 |
| 60 | Retail Banking | 10.10.0.128 | /25 | 255.255.255.128 | 126 |
| 70 | Servers | 10.10.2.0 | /27 | 255.255.255.224 | 30 |
| 80 | Printers | 10.10.2.48 | /28 | 255.255.255.240 | 14 |
| 90 | Corporate Wi-Fi | 10.10.0.0 | /25 | 255.255.255.128 | 126 |
| 99 | Network Management | 10.10.1.192 | /27 | 255.255.255.224 | 30 |
| 100 | Guest Wi-Fi | 10.10.1.0 | /26 | 255.255.255.192 | 62 |
| 200 | DMZ | 10.10.2.64 | /27 | 255.255.255.224 | 30 |
| 999 | Unused Native VLAN | No IP subnet assigned | — | — | — |

## 4. Distribution Switch SVI Addressing

DS1 and DS2 provide Layer 3 gateway functionality for the eleven internal VLANs.

The following table defines the SVI addresses and HSRP virtual gateway addresses.

| VLAN | HSRP Virtual Gateway | DS1 SVI Address | DS2 SVI Address | Subnet Mask |
|---|---|---|---|---|
| 10 | 10.10.2.33 | 10.10.2.34 | 10.10.2.35 | 255.255.255.240 |
| 20 | 10.10.1.129 | 10.10.1.130 | 10.10.1.131 | 255.255.255.224 |
| 30 | 10.10.1.65 | 10.10.1.66 | 10.10.1.67 | 255.255.255.192 |
| 40 | 10.10.1.225 | 10.10.1.226 | 10.10.1.227 | 255.255.255.224 |
| 50 | 10.10.1.161 | 10.10.1.162 | 10.10.1.163 | 255.255.255.224 |
| 60 | 10.10.0.129 | 10.10.0.130 | 10.10.0.131 | 255.255.255.128 |
| 70 | 10.10.2.1 | 10.10.2.2 | 10.10.2.3 | 255.255.255.224 |
| 80 | 10.10.2.49 | 10.10.2.50 | 10.10.2.51 | 255.255.255.240 |
| 90 | 10.10.0.1 | 10.10.0.2 | 10.10.0.3 | 255.255.255.128 |
| 99 | 10.10.1.193 | 10.10.1.194 | 10.10.1.195 | 255.255.255.224 |
| 100 | 10.10.1.1 | 10.10.1.2 | 10.10.1.3 | 255.255.255.192 |

### 4.1 HSRP Gateway Distribution

HSRP version 2 is configured with the VLAN ID as the group number.

The intended Active gateway assignments are:

**DS1 Active:**
- VLAN 10 – Executive
- VLAN 30 – Finance
- VLAN 50 – IT
- VLAN 70 – Servers
- VLAN 90 – Corporate Wi-Fi
- VLAN 99 – Network Management

**DS2 Active:**
- VLAN 20 – Administration
- VLAN 40 – HR
- VLAN 60 – Retail Banking
- VLAN 80 – Printers
- VLAN 100 – Guest Wi-Fi

The intended Active switch uses priority 110 with preemption enabled. The Standby switch uses priority 100.

## 5. DMZ Addressing

The DMZ is separated from the internal VLANs and is connected to the firewall.

| Component | Address | Description |
|---|---|---|
| Network | 10.10.2.64/27 | DMZ subnet |
| Subnet Mask | 255.255.255.224 | DMZ subnet mask |
| FW1 DMZ Interface | 10.10.2.65 | Planned DMZ default gateway |
| SRV-WEB | To be assigned | DMZ web server |
| Broadcast Address | 10.10.2.95 | DMZ broadcast address |
| Usable Range | 10.10.2.65–10.10.2.94 | Available host addresses |

The firewall (FW1) will provide the default gateway for the DMZ.

The web server's final static IP assignment will be documented when the DMZ configuration phase is implemented.

## 6. Address Allocation Guidelines

The following allocation guidelines will be followed during endpoint and service implementation.

| Device / Service | Allocation Method |
|---|---|
| HSRP virtual gateways | Reserved static addresses |
| DS1 and DS2 SVIs | Static addresses |
| Network infrastructure | Static addressing |
| Internal servers | Static addressing or documented DHCP reservations |
| Printers | Static addressing or documented DHCP reservations |
| Employee endpoints | DHCP |
| Corporate wireless clients | DHCP |
| Guest wireless clients | DHCP |
| DMZ servers | Static addressing |

Actual endpoint and server assignments will be added to the addressing documentation after configuration and verification.

## 7. Verification

The addressing plan was compared against the configured SVIs on DS1 and DS2.

The following commands were used:

```cisco
show ip interface brief
show ip route
show standby brief
```

### Verification Results

| Verification Item | Result |
|---|---|
| Eleven internal VLAN subnets defined | PASS |
| DS1 SVI addresses match the plan | PASS |
| DS2 SVI addresses match the plan | PASS |
| HSRP virtual IP addresses match the plan | PASS |
| HSRP group numbers match VLAN IDs | PASS |
| DMZ subnet reserved | PASS |
| Endpoint address assignments | PENDING |

The eleven internal VLANs were verified with connected and local routes on both distribution switches.

Client addressing and end-to-end connectivity have not yet been tested because endpoint PCs are not currently connected to the topology.

## 8. Future Updates

This document will be updated as additional network services are implemented.

Planned additions include:

- DHCP scopes and excluded address ranges.
- Static server and printer assignments.
- Wireless client addressing.
- Firewall inside, outside, and DMZ interface addressing.
- EDGE1 and ISP transit network addressing.
- Network management and monitoring addresses.
- NAT/PAT address translation design.

All future address assignments must be checked against this plan to prevent duplicate IP addresses and subnet overlap.

## 9. Conclusion

The Regional Bank Headquarters network uses a structured IPv4 addressing design based on the private `10.10.0.0/16` address block.

Departmental segmentation is implemented through dedicated VLAN subnets, while HSRP provides redundant default gateways through DS1 and DS2.

The addressing scheme provides a foundation for the upcoming routing, firewall, DHCP, wireless, and security implementation phases.