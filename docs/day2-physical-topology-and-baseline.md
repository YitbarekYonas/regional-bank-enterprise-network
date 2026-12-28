# Day 2 – Physical Topology and Baseline Configuration

**Project:** Regional Bank Headquarters Enterprise Network  
**Date:** December 27, 2026  
**Status:** Completed

## 1. Objective

Build the physical network topology in Cisco Packet Tracer, verify the selected device capabilities, connect the network devices according to the approved design and apply baseline configurations.

## 2. Hardware inventory

The Packet Tracer topology contains 26 devices:

| Device category | Quantity |
|---|---:|
| Cisco 2911 routers | 4 |
| Cisco ASA 5506-X firewall | 1 |
| Cisco Catalyst 3650-24PS Layer 3 switches | 4 |
| Cisco Catalyst 2960-24TT access switches | 5 |
| WLC-2504 wireless controller | 1 |
| Lightweight access points | 3 |
| Server-PT servers | 5 |
| Network printers | 3 |
| **Total** | **26** |

## 3. Device naming

### Routers
- ISP1
- ISP2
- INET
- EDGE1

### Firewall
- FW1

### Core and distribution switches
- CORE1
- CORE2
- DS1
- DS2

### Access switches
- ACC-F1
- ACC-F2
- ACC-F3
- ACC-SRV
- SW-DMZ

### Wireless devices
- WLC1
- AP-F1
- AP-F2
- AP-F3

### Servers
- SRV-DNS-DHCP
- SRV-FILE
- SRV-MON
- SRV-WEB
- SRV-INET

### Printers
- PRN-F1
- PRN-F2
- PRN-F3

## 4. Hardware and feature verification

Verified the main device capabilities before implementation.

- Catalyst 3650 switches support the required Layer 3 routing and SVI configuration.
- HSRP syntax was tested on the distribution and core switches.
- Catalyst 2960 switches support the required VLAN and trunk configuration.
- Cisco 2911 routers support the required IOS baseline configuration.
- ASA 5506-X was selected for firewall functionality.
- WLC-2504 and lightweight access points were selected for the wireless design.

**Simulator limitations recorded:**
- IP SLA commands were not supported on the tested EDGE1 router image.
- The ASA image rejected the planned MOTD banner command.
- Wireless controller and access-point registration remained unverified.

## 5. Physical topology and cabling

Created the physical topology using the approved device placement and cabling plan.

The topology includes:

- Dual core switches.
- Two distribution switches.
- Four access-layer switches for floors and internal servers.
- A separate DMZ access switch.
- Firewall and edge connectivity.
- Primary and backup ISP paths.
- Wireless controller and lightweight access points.
- Internal and external servers.
- Floor printers.

All 35 planned cable connections were completed.

CDP verification on DS1 confirmed the expected neighboring devices and interface connections.

Three cable connections used straight-through cables instead of the originally planned crossover cables. Auto-MDIX allowed the connections to operate, so the difference was documented rather than recabled.

## 6. Baseline device configuration

Configured and saved baseline settings on all 13 IOS devices:

- Four routers.
- Four Layer 3 switches.
- Five access switches.

Baseline settings included:

- Hostname.
- Disabled DNS lookup.
- Domain name `regionalbank.lab`.
- Service password encryption.
- Enable secret.
- MOTD banner.
- Console password and login.
- Synchronous console logging.
- Five-minute console/VTY idle timeout.

The ASA firewall received its hostname, domain name and enable password. Its unsupported banner command was documented as a simulator limitation.

## 7. Verification

The following checks were completed:

- DS1 CDP neighbors matched the expected physical connections.
- CORE1 CDP neighbors were verified.
- Device hostnames were checked.
- Baseline configurations were saved to startup configuration.
- DS1 console login and enable-secret behavior were tested.
- Physical cabling was reviewed and accepted.

## 8. Packet Tracer deliverables

The physical topology was saved as:

`packet-tracer/phase0-devices.pkt`

The completed cabled topology was saved as:

`packet-tracer/phase1-cabled.pkt`

## 9. Day 2 outcome

The physical network topology was completed, all 35 planned cable connections were installed, and baseline configurations were applied to the IOS devices and firewall.

**Deliverable:** Verified physical topology and baseline-configured network devices.