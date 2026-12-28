# Day 1 – Project Planning and Network Design

**Project:** Regional Bank Headquarters Enterprise Network  
**Date:** December 27, 2026  
**Status:** Completed

## 1. Project overview

The project involves designing and implementing a three-tier enterprise network for a regional bank headquarters with approximately 180 employees distributed across three floors.

The network is designed to support departmental segmentation, internal services, corporate and guest wireless, a public-facing DMZ, and redundant internet connectivity.

## 2. Business and technical requirements

The proposed network supports:

- Departmental network segmentation.
- Secure communication between departments.
- Centralized DHCP and DNS services.
- Internal file and application servers.
- Corporate and guest wireless networks.
- Public web hosting in a separate DMZ.
- Redundant distribution and core connectivity.
- Primary and backup internet connections.
- Network management isolation.
- Secure device administration through SSH.
- Monitoring, logging and configuration backups.

## 3. Network architecture

Selected a three-tier hierarchical architecture:

1. **Access layer:** Connects employee endpoints, printers, servers and wireless access points.
2. **Distribution layer:** Provides VLAN gateways, inter-VLAN routing, HSRP, ACL enforcement and spanning-tree control.
3. **Core layer:** Provides the routed backbone between distribution switches and the firewall.

The design also includes an edge router, two ISP routers, an internet simulation router and an ASA firewall.

**Design consideration:** A collapsed-core architecture could be more economical for a single-building network of this size. The three-tier model was selected to provide practical experience with enterprise network design and redundancy.

## 4. IP addressing strategy

Selected the private address block:

`10.10.0.0/16`

The design uses VLSM to allocate appropriately sized subnets to departments, servers, printers, wireless clients and network management.

The addressing plan also reserves separate ranges for infrastructure point-to-point links and loopbacks.

## 5. VLAN segmentation

The planned VLANs are:

| VLAN | Name |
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

Guest Wi-Fi is intended to have internet access without access to internal bank resources. The DMZ is separated from internal server networks.

## 6. Redundancy and routing strategy

The design includes:

- Two distribution switches.
- Two core switches.
- HSRP for redundant default gateways.
- EtherChannel for aggregated distribution connectivity.
- Rapid PVST+ for Layer 2 loop prevention.
- Two ISP connections with primary and backup routing.

## 7. Planned implementation phases

The project is divided into these phases:

- Phase 0: Planning, device inventory and feature verification.
- Phase 1: Layer 2 switching foundation.
- Phase 2: Layer 3 routing and gateway redundancy.
- Phase 3: DHCP, DNS and other network services.
- Phase 4: Wireless deployment.
- Phase 5: Dual-ISP connectivity and failover.
- Phase 6: Firewall, NAT and network security.
- Phase 7: Monitoring and documentation.
- Phase 8: Troubleshooting and validation.
- Phase 9: Final assessment.

## 8. Day 1 outcome

The project scenario, requirements, architecture, VLAN strategy, addressing approach and implementation phases were established.

**Deliverable:** Initial enterprise network design and project proposal.