# Day 3 Progress – Layer 2 Foundation

**Project:** Regional Bank Headquarters Enterprise Network  
**Status:** Partially completed  
**Date:** December 28, 2026

## Completed work

### VLAN configuration
Created and verified the required VLANs on DS1, DS2, ACC-F1, ACC-F2, ACC-F3, ACC-SRV and SW-DMZ.

All switches use VTP transparent mode.

### Spanning Tree
- Enabled Rapid PVST+ on all seven switches.
- Configured DS1 as primary root for VLANs 10, 30, 50, 70, 90 and 99.
- Configured DS2 as primary root for VLANs 20, 40, 60, 80 and 100.
- Verified DS1 as root for VLAN 10.
- Verified DS2 as root for VLAN 20.

### Trunk configuration
Configured 802.1Q trunks between distribution and access switches.

- Native VLAN: 999
- Allowed VLANs restricted according to the addressing and segmentation plan.
- Verified trunking status and VLAN forwarding.

### EtherChannel
Configured a two-link EtherChannel between DS1 and DS2 using GigabitEthernet1/0/23 and GigabitEthernet1/0/24.

The initial LACP active configuration caused both links to be suspended with a VLAN-mask compatibility error in Packet Tracer.

After rebuilding the EtherChannel and testing static mode, both links successfully bundled using:

`channel-group 1 mode on`

Verification on both switches showed:

- Port-channel1: Layer 2, in use.
- Both physical interfaces: bundled.
- Port-channel1: 802.1Q trunking.
- Native VLAN: 999.
- Intended VLANs allowed and forwarding.

**Implementation note:** Static EtherChannel was selected for this Packet Tracer implementation after the LACP configuration failed repeatedly. Static EtherChannel does not negotiate, so both ends must have matching configuration. LACP remains preferable for production environments.

### Configuration persistence
Saved the running configurations on DS1 and DS2 to startup-config after the EtherChannel and STP configuration.

## Remaining Day 3 tasks

- Configure access ports on ACC-F1, ACC-F2, ACC-F3 and ACC-SRV.
- Configure DMZ access ports on SW-DMZ.
- Apply PortFast and BPDU Guard to endpoint-facing ports.
- Verify final VLAN assignments, trunking and STP behavior.
- Complete testing and documentation.

**Current milestone:** Core Layer 2 configuration partially completed and saved in Packet Tracer.