# Regional Bank Headquarters – Enterprise Network Design

A practical enterprise networking portfolio project built in **Cisco Packet Tracer 9.0.1**. This project simulates the design, implementation, configuration, and verification of a regional bank headquarters network.

The network is designed around a three-tier architecture with redundant distribution gateways, VLAN segmentation, dual ISP connectivity, firewall security, a DMZ, wireless access, and centralized network services.

---

## Project Overview

**Project name:** Regional Bank Headquarters Enterprise Network  
**Repository:** `regional-bank-enterprise-network`  
**Platform:** Cisco Packet Tracer 9.0.1  
**Network range:** `10.10.0.0/16`  
**Architecture:** Three-tier hierarchical network  
**Status:** Active Development

### Project Objectives

- Design a scalable enterprise network for a regional bank.
- Implement VLAN-based departmental segmentation.
- Configure inter-VLAN routing using Layer 3 switches.
- Implement gateway redundancy using HSRP.
- Implement Layer 2 redundancy using EtherChannel and Rapid PVST+.
- Design redundant WAN connectivity through two ISPs.
- Implement firewall security, NAT/PAT, and DMZ isolation.
- Configure centralized network services such as DHCP and DNS.
- Document configurations, verification results, and troubleshooting.

---

## Network Topology

![Regional Bank Headquarters Enterprise Network Topology](design/topology.png)

The network follows a three-tier hierarchical architecture:

| Layer | Devices | Responsibilities |
|---|---|---|
| Core | CORE1, CORE2 | High-speed Layer 3 backbone connectivity |
| Distribution | DS1, DS2 | Inter-VLAN routing, HSRP, STP root placement, and policy enforcement |
| Access | ACC-F1, ACC-F2, ACC-F3, ACC-SRV | Endpoint connectivity and VLAN assignment |

Additional network components include:

- **WAN:** ISP1, ISP2, INET, and EDGE1
- **Security:** FW1 (ASA firewall)
- **DMZ:** SW-DMZ and SRV-WEB
- **Wireless:** WLC1 and three lightweight access points
- **Internal services:** DNS/DHCP, file, and monitoring servers
- **Endpoints:** Departmental printers and client devices

---

## VLAN and IP Addressing Plan

The internal network uses the private address block `10.10.0.0/16`.

| VLAN | Name | Network | Subnet Mask | HSRP Virtual IP |
|---:|---|---|---|---|
| 10 | Executive | `10.10.2.32/28` | `255.255.255.240` | `10.10.2.33` |
| 20 | Administration | `10.10.1.128/27` | `255.255.255.224` | `10.10.1.129` |
| 30 | Finance | `10.10.1.64/26` | `255.255.255.192` | `10.10.1.65` |
| 40 | HR | `10.10.1.224/27` | `255.255.255.224` | `10.10.1.225` |
| 50 | IT | `10.10.1.160/27` | `255.255.255.224` | `10.10.1.161` |
| 60 | Retail Banking | `10.10.0.128/25` | `255.255.255.128` | `10.10.0.129` |
| 70 | Servers | `10.10.2.0/27` | `255.255.255.224` | `10.10.2.1` |
| 80 | Printers | `10.10.2.48/28` | `255.255.255.240` | `10.10.2.49` |
| 90 | Corporate Wi-Fi | `10.10.0.0/25` | `255.255.255.128` | `10.10.0.1` |
| 99 | Network Management | `10.10.1.192/27` | `255.255.255.224` | `10.10.1.193` |
| 100 | Guest Wi-Fi | `10.10.1.0/26` | `255.255.255.192` | `10.10.1.1` |
| 200 | DMZ | `10.10.2.64/27` | `255.255.255.224` | Planned: `10.10.2.65` |
| 999 | Unused Native VLAN | No IP subnet | — | — |

The complete addressing plan, including the distribution switch SVI addresses, is available in [`addressing/ip-addressing-plan.md`](addressing/ip-addressing-plan.md).

---

## Implemented Features

### Day 1 – Project Planning and Network Design

- Defined the regional bank network scenario and requirements.
- Planned the hierarchical network architecture.
- Selected network devices and established naming conventions.
- Created the initial repository structure.
- Designed the logical topology.

### Day 2 – Physical Topology and Device Baseline

- Added and connected the planned network devices.
- Implemented the physical topology in Packet Tracer.
- Configured baseline settings on the IOS devices.
- Configured the ASA hostname and initial management settings.
- Saved the physical topology checkpoint.

### Day 3 – Layer 2 Implementation

- Created the required VLANs.
- Configured VTP transparent mode.
- Implemented Rapid PVST+.
- Configured trunk links with native VLAN 999.
- Disabled Dynamic Trunking Protocol negotiation on configured trunks.
- Implemented a two-link static EtherChannel between DS1 and DS2.
- Assigned departmental access ports.
- Configured PortFast and BPDU Guard on endpoint ports.
- Established the planned STP root distribution between DS1 and DS2.
- Verified EtherChannel, trunking, VLANs, and spanning-tree configuration.

**Implementation note:** Static EtherChannel mode (`mode on`) was used after LACP configuration attempts encountered compatibility errors in Packet Tracer. Static EtherChannel does not negotiate with the neighboring switch, so matching configurations on both ends are essential. LACP remains the preferred production approach.

### Day 4 – Layer 3 Switching and HSRP

- Enabled IP routing on DS1 and DS2.
- Configured all 11 departmental and infrastructure SVIs on both distribution switches.
- Verified all 11 SVIs were operational (`up/up`).
- Verified connected and local routes for the configured VLANs.
- Configured HSRP version 2 for all 11 VLANs.
- Distributed HSRP Active roles between DS1 and DS2.
- Aligned HSRP Active roles with the intended STP root distribution.
- Verified HSRP virtual IPs and Active/Standby states.
- Tested VLAN 10 HSRP failover and recovery.

**Day 4 verification result:** VLAN 10 successfully failed over to DS2 when the DS1 VLAN 10 SVI was shut down. After restoring the DS1 SVI, DS1 reclaimed the Active role. This verifies SVI-level HSRP failover and recovery, not full switch-outage resilience or end-to-end client traffic continuity.

---

## HSRP Active Gateway Distribution

| VLAN | Department | Active Switch | Standby Switch |
|---:|---|---|---|
| 10 | Executive | DS1 | DS2 |
| 20 | Administration | DS2 | DS1 |
| 30 | Finance | DS1 | DS2 |
| 40 | HR | DS2 | DS1 |
| 50 | IT | DS1 | DS2 |
| 60 | Retail Banking | DS2 | DS1 |
| 70 | Servers | DS1 | DS2 |
| 80 | Printers | DS2 | DS1 |
| 90 | Corporate Wi-Fi | DS1 | DS2 |
| 99 | Network Management | DS1 | DS2 |
| 100 | Guest Wi-Fi | DS2 | DS1 |

This distribution shares gateway responsibilities across both distribution switches rather than relying on one switch for every VLAN.

---

## Testing and Verification

Testing is documented separately from implementation. A configured feature is not considered fully tested until its behavior has been verified.

| Area | Current Status |
|---|---|
| VLAN creation and assignment | Verified |
| Trunk configuration | Verified |
| Native VLAN 999 | Verified in trunk configuration |
| Static EtherChannel | Verified |
| Rapid PVST+ root distribution | Verified |
| Distribution switch SVIs | Verified: 11/11 up/up on both switches |
| HSRP configuration | Verified across all 11 VLANs |
| VLAN 10 HSRP failover | Passed |
| VLAN 10 HSRP recovery | Passed |
| Remaining VLAN failover tests | Not run |
| Client default-gateway connectivity | Not run |
| Inter-VLAN client connectivity | Not run |
| Complete distribution switch failure | Not run |
| WAN, firewall, and NAT testing | Pending |

See the detailed test plans:

- [`tests/day3-layer2-test-plan.md`](tests/day3-layer2-test-plan.md)
- [`tests/day4-hsrp-test-plan.md`](tests/day4-hsrp-test-plan.md)

---

## Repository Structure

```text
regional-bank-network/
│
├── addressing/
│   ├── .gitkeep
│   └── ip-addressing-plan.md
│
├── configs/
│   ├── ACC-F1-day3.txt
│   ├── ACC-F2-day3.txt
│   ├── ACC-F3-day3.txt
│   ├── ACC-SRV-day3.txt
│   ├── DS1-day3.txt
│   ├── DS1-day4.txt
│   ├── DS2-day3.txt
│   ├── DS2-day4.txt
│   ├── SW-DMZ-day3.txt
│   └── .gitkeep
│
├── design/
│   ├── topology.png
│   └── .gitkeep
│
├── docs/
│   ├── day1-project-planning.md
│   ├── day2-physical-topology-and-baseline.md
│   ├── day3-progress.md
│   ├── day4-progress.md
│   └── .gitkeep
│
├── packet-tracer/
│   ├── phase0-devices.pkt
│   ├── phase1-cabled.pkt
│   ├── phase1-cabled.pkt~
│   ├── phase1-day3-l2.pkt
│   ├── phase2-day4-ds1-svis.pkt
│   ├── phase2-day4-ds2-svis.pkt
│   ├── phase2-day4-hsrp-complete.pkt
│   └── .gitkeep
│
├── tests/
│   ├── day3-layer2-test-plan.md
│   ├── day4-hsrp-test-plan.md
│   └── .gitkeep
│
├── troubleshooting/
│   ├── day3-lacp-etherchannel-issue.md
│   └── .gitkeep
│
├── .gitignore
└── README.md
```

---

## Packet Tracer Checkpoints

| File | Description |
|---|---|
| `phase0-devices.pkt` | Initial device placement |
| `phase1-cabled.pkt` | Physical topology and cabling |
| `phase1-day3-l2.pkt` | Layer 2 implementation |
| `phase2-day4-ds1-svis.pkt` | DS1 SVI implementation checkpoint |
| `phase2-day4-ds2-svis.pkt` | DS2 SVI implementation checkpoint |
| `phase2-day4-hsrp-complete.pkt` | Completed Day 4 SVI and HSRP configuration |

The `phase2-day4-hsrp-complete.pkt` file is the latest Day 4 checkpoint.

---

## Troubleshooting Documentation

Troubleshooting notes record actual implementation problems, observed symptoms, attempted solutions, and verified resolutions.

- [`troubleshooting/day3-lacp-etherchannel-issue.md`](troubleshooting/day3-lacp-etherchannel-issue.md) – Packet Tracer LACP compatibility issue and the static EtherChannel workaround.

---

## Upcoming Implementation

The next development stages will focus on:

1. Layer 3 core connectivity and routed backbone links.
2. Routing between the distribution and core layers.
3. Edge routing and dual ISP connectivity.
4. ASA firewall interface configuration and security zones.
5. DMZ connectivity and security policies.
6. NAT/PAT and WAN connectivity testing.
7. DHCP, DNS, and internal network services.
8. Wireless LAN configuration and segmentation.
9. ACLs and additional network security controls.
10. Endpoint deployment and end-to-end connectivity testing.
11. Final troubleshooting, documentation, and project validation.

---

## Learning Outcomes

This project provides practical experience with:

- Enterprise network architecture and hierarchical design.
- IPv4 subnetting and address allocation.
- VLANs and trunking.
- Rapid PVST+ and Layer 2 loop prevention.
- EtherChannel.
- Layer 3 switching and SVIs.
- HSRP gateway redundancy.
- Cisco IOS configuration and verification.
- Network troubleshooting and technical documentation.
- Git and GitHub portfolio management.

---

## Project Philosophy

This is a learning and portfolio project. Configurations, test results, and documentation are updated as implementation progresses.

Only features that have actually been configured and verified are reported as completed. Planned features and untested behavior remain clearly identified as pending.

**The goal is not just to build a network that works in Packet Tracer, but to understand why it works, how to verify it, and how to document it professionally.**
