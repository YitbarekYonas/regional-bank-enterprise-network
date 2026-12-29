# Regional Bank Headquarters Enterprise Network

## Project Overview

This project designs and implements an enterprise network infrastructure for a regional bank headquarters with approximately 180 employees across three floors.

The network is designed to provide secure, reliable, scalable, and manageable connectivity for different departments, internal services, wireless users, and external Internet access.

The project uses Cisco Packet Tracer 9.0.1 to simulate an enterprise network environment and demonstrate practical networking skills, including VLANs, subnetting, inter-VLAN routing, redundancy, network security, and WAN connectivity.

## Network Topology

The following diagram illustrates the physical network topology and its major security and architectural zones.

![Regional Bank Headquarters Enterprise Network Topology](design/topology.png)

*Figure 1: Regional Bank Headquarters Enterprise Network Topology, designed in Cisco Packet Tracer.*

### Network Zones

- **WAN / INTERNET:** ISP1, ISP2, INET, and SRV-INET.
- **EDGE & SECURITY:** EDGE1 and FW1.
- **CORE LAYER:** CORE1 and CORE2.
- **DISTRIBUTION LAYER:** DS1 and DS2.
- **ACCESS LAYER:** ACC-F1, ACC-F2, ACC-F3, and ACC-SRV.
- **PUBLIC SERVICES – DMZ:** SW-DMZ and SRV-WEB.

## Project Objectives

- Design a structured three-tier enterprise network architecture.
- Implement VLAN-based network segmentation.
- Configure trunk links and inter-switch connectivity.
- Implement EtherChannel for link aggregation.
- Configure Spanning Tree Protocol for Layer 2 redundancy.
- Implement inter-VLAN routing and gateway redundancy.
- Provide Internet connectivity through dual ISP connections.
- Separate public-facing services using a DMZ.
- Implement network security and access control.
- Document configurations, testing, and troubleshooting.

## Network Environment

The simulated bank headquarters includes the following departments and network segments:

| VLAN | Department / Purpose |
|---|---|
| 10 | Executive |
| 20 | Administration |
| 30 | Finance |
| 40 | HR |
| 50 | IT |
| 60 | Retail Banking |
| 70 | Servers |
| 80 | Printers |
| 90 | Corporate Wi-Fi |
| 99 | Network Management |
| 100 | Guest Wi-Fi |
| 200 | DMZ |
| 999 | Unused Native VLAN |

## Network Architecture

The project follows a three-tier hierarchical network architecture.

### 1. Core Layer

Devices:
- CORE1
- CORE2

Responsibilities:
- Provides the high-speed network backbone.
- Connects the distribution layer.
- Supports a scalable enterprise network design.

### 2. Distribution Layer

Devices:
- DS1
- DS2

Responsibilities:
- Provides Layer 3 routing.
- Provides VLAN gateway services.
- Supports gateway redundancy.
- Provides network policy enforcement.
- Controls Layer 2 spanning-tree topology.

### 3. Access Layer

Devices:
- ACC-F1
- ACC-F2
- ACC-F3
- ACC-SRV

Responsibilities:
- Connects end-user devices.
- Provides access to departmental VLANs.
- Connects printers, wireless access points, and internal servers.

### 4. Edge and Security

Devices:
- EDGE1
- FW1

Responsibilities:
- Provides WAN connectivity.
- Handles routing and NAT/PAT.
- Provides firewall security between network zones.

### 5. WAN / Internet

Devices:
- ISP1
- ISP2
- INET
- SRV-INET

Responsibilities:
- Represents external network connectivity.
- Provides simulated Internet services.
- Supports the planned dual-ISP design.

### 6. Public Services – DMZ

Devices:
- SW-DMZ
- SRV-WEB

Responsibilities:
- Hosts public-facing services.
- Separates external-facing servers from internal banking resources.
- Provides an isolated network zone controlled by the firewall.

## Technologies and Tools

- Cisco Packet Tracer 9.0.1
- Cisco IOS CLI
- VLANs and IEEE 802.1Q trunking
- Rapid PVST+
- EtherChannel
- Inter-VLAN Routing
- HSRP
- Static Routing
- OSPF (planned)
- DHCP and DNS
- NAT/PAT
- Access Control Lists (ACLs)
- Firewall Security
- Wireless Networking
- Git and GitHub
- Arch Linux

## Repository Structure

```text
regional-bank-network/
├── addressing/
│   └── .gitkeep
├── configs/
│   ├── ACC-F1-day3.txt
│   ├── ACC-F2-day3.txt
│   ├── ACC-F3-day3.txt
│   ├── ACC-SRV-day3.txt
│   ├── DS1-day3.txt
│   ├── DS2-day3.txt
│   └── SW-DMZ-day3.txt
├── design/
│   ├── topology.png
│   └── .gitkeep
├── docs/
│   ├── day1-project-planning.md
│   ├── day2-physical-topology-and-baseline.md
│   ├── day3-progress.md
│   └── .gitkeep
├── packet-tracer/
│   ├── phase0-devices.pkt
│   ├── phase1-cabled.pkt
│   └── phase1-day3-l2.pkt  
├── tests/
│   └── .gitkeep
├── troubleshooting/
│   └── .gitkeep
├── .gitignore
└── README.md
```

*Note: `.git/` is Git's internal metadata directory and is intentionally excluded from the repository structure shown above.*

## Implementation Progress

| Phase | Description | Status |
|---|---|---|
| Phase 0 | Network planning and architecture design | Completed |
| Day 2 | Physical topology, cabling, and baseline configuration | Completed |
| Day 3 | VLANs, trunking, EtherChannel, and STP | Completed |
| Phase 2 | Layer 3 implementation | Upcoming |
| Phase 3 | Routing and gateway redundancy | Planned |
| Phase 4 | Network services and WAN connectivity | Planned |
| Phase 5 | Security implementation | Planned |
| Phase 6 | Testing, troubleshooting, and documentation | Planned |

## Completed Implementation Highlights

### Physical Infrastructure
- Designed and connected the network devices.
- Established physical links between routers, switches, firewall, and servers.
- Configured baseline settings on network devices.

### Layer 2 Implementation
- Created the required VLANs.
- Configured access ports for departmental devices.
- Configured 802.1Q trunk links.
- Set the native VLAN to VLAN 999.
- Disabled Dynamic Trunking Protocol negotiation on configured trunks.
- Implemented Rapid PVST+.
- Configured STP root bridge priorities across VLAN groups.
- Implemented a static EtherChannel between DS1 and DS2.
- Verified trunk operation, VLAN assignments, and EtherChannel status.

**EtherChannel note:** Static EtherChannel mode was selected after LACP compatibility issues were encountered in the Packet Tracer simulation.

## Design Considerations

- Departmental VLANs provide logical network segmentation.
- Redundant core and distribution switches support network availability.
- HSRP is planned to provide default gateway redundancy.
- Dual ISP connections provide a foundation for WAN redundancy.
- The DMZ separates public-facing services from internal banking resources.
- VLAN 999 is reserved as an unused native VLAN.
- Network management traffic is separated using VLAN 99.

The three-tier architecture is used as a learning and scalability model. A collapsed-core design may be more cost-effective for a smaller single-site deployment.

## Documentation and Evidence

The repository maintains project documentation, device configurations, Packet Tracer simulation files, topology diagrams, test evidence, and troubleshooting records.

- `docs/` – Project planning and implementation documentation.
- `configs/` – Saved network device configurations.
- `design/` – Network topology diagram and design materials.
- `packet-tracer/` – Cisco Packet Tracer simulation files.
- `tests/` – Network testing plans and results.
- `troubleshooting/` – Troubleshooting notes and solutions.
- `addressing/` – IP addressing plans and subnetting documentation.

## Project Goals

This project demonstrates practical enterprise networking knowledge through network design, configuration, testing, troubleshooting, and technical documentation.

The final goal is to build a complete simulated enterprise network and maintain it as a professional networking portfolio project.

---

**Project Status:** Active Development

**Simulation Platform:** Cisco Packet Tracer 9.0.1

**Operating System:** Arch Linux
