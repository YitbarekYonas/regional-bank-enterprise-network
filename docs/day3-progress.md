# Day 3 — Layer 2 Network Foundation

## 1. Objective

Implement and verify the Layer 2 foundation of the Regional Bank Headquarters enterprise network using VLAN segmentation, 802.1Q trunking, Rapid PVST+, EtherChannel, and access-port security.

## 2. VLAN Implementation

Created the required VLANs across the distribution and access switches.

- VLAN 10 — Executive
- VLAN 20 — Administration
- VLAN 30 — Finance
- VLAN 40 — HR
- VLAN 50 — IT
- VLAN 60 — Retail Banking
- VLAN 70 — Servers
- VLAN 80 — Printers
- VLAN 90 — Corporate Wi-Fi
- VLAN 99 — Network Management
- VLAN 100 — Guest Wi-Fi
- VLAN 200 — DMZ
- VLAN 999 — Unused/Native

VTP was configured in transparent mode. VLAN 200 was restricted to SW-DMZ.

## 3. Trunk Configuration

Configured 802.1Q trunks between distribution and access switches.

- Native VLAN: 999
- DTP negotiation disabled using `switchport nonegotiate`.
- Allowed VLAN lists restricted according to the connected access switch.
- Trunk operation verified using `show interfaces trunk`.

## 4. EtherChannel

Configured a two-link Layer 2 EtherChannel between DS1 and DS2.

Static EtherChannel mode (`mode on`) was used after LACP configuration attempts resulted in suspended member ports and VLAN-mask compatibility errors in the Packet Tracer simulation.

Verification on both switches:

- Port-channel 1: `SU`
- Gi1/0/23: bundled (`P`)
- Gi1/0/24: bundled (`P`)

Both physical links successfully operate as one logical Port-channel.

## 5. Spanning Tree

Enabled Rapid PVST+ on all seven Layer 2 switches.

Configured root bridge priorities:

- DS1 primary root: VLANs 10, 30, 50, 70, 90 and 99.
- DS2 primary root: VLANs 20, 40, 60, 80 and 100.

Verified root bridge selection using `show spanning-tree vlan`.

## 6. Access Port Security

Configured endpoint ports with:

- Static access VLAN assignments.
- PortFast.
- BPDU Guard.

Unused access ports were assigned to VLAN 999 and administratively shut down.

## 7. Verification

The following commands were used:

```cisco
show vlan brief
show interfaces trunk
show etherchannel summary
show spanning-tree vlan 10
show spanning-tree vlan 20
show spanning-tree summary
show interfaces status
```

Results confirmed the intended VLAN assignments, trunk operation, EtherChannel membership, Rapid PVST+ operation, and spanning-tree root placement.

## 8. Known Simulator Limitation and Design Notes

- LACP attempts failed in the Packet Tracer environment; static EtherChannel was used as a documented simulator workaround.
- SW-DMZ Gi0/1 is configured as an access port in VLAN 200 for the firewall DMZ connection. Its physical link remains pending firewall interface configuration.
- The WLC management connection on ACC-SRV Fa0/4 is provisional and will be reviewed during wireless implementation.
- Native VLAN 999 is intentionally excluded from the allowed VLAN lists because it is reserved and unused.

## 9. Checkpoint

The completed Layer 2 configuration was saved in:

`packet-tracer/phase1-day3-l2.pkt`

Switch configuration backups are stored in the `configs/` directory.

**Status:** Day 3 Layer 2 implementation and verification completed. Ready for Layer 3 implementation.