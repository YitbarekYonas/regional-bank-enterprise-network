# Day 3 – Layer 2 Implementation Test Plan

## 1. Objective

This document records the verification tests for the Layer 2 implementation of the Regional Bank Headquarters Enterprise Network.

The purpose is to verify VLAN creation, access-port assignments, trunk operation, EtherChannel operation, and Spanning Tree Protocol configuration.

## 2. Test Environment

- Simulation platform: Cisco Packet Tracer 9.0.1
- Switching technology: Cisco Catalyst 3650 and 2960
- Spanning Tree Protocol: Rapid PVST+
- Native VLAN: VLAN 999
- EtherChannel: Static mode (`on`)
- EtherChannel group: Port-channel 1

### Switches Tested

| Switch | Role |
|---|---|
| DS1 | Distribution |
| DS2 | Distribution |
| ACC-F1 | Floor 1 Access |
| ACC-F2 | Floor 2 Access |
| ACC-F3 | Floor 3 Access |
| ACC-SRV | Server Access |
| SW-DMZ | DMZ Access |

## 3. VLAN Verification

**Command:**

```cisco
show vlan brief
```

### VLANs implemented

| VLAN ID | VLAN Name | Purpose |
|---|---|---|
| 10 | Executive | Executive department |
| 20 | Administration | Administration department |
| 30 | Finance | Finance department |
| 40 | HR | Human Resources |
| 50 | IT | IT department |
| 60 | Retail Banking | Retail Banking department |
| 70 | Servers | Internal servers |
| 80 | Printers | Network printers |
| 90 | Corp-WiFi | Corporate wireless |
| 99 | Net-Mgmt | Network management |
| 100 | Guest-WiFi | Guest wireless |
| 200 | DMZ | Public-facing services |
| 999 | Unused-Native | Unused native VLAN |

### Access-port assignment verification

| Switch | Interface range | VLAN | Purpose |
|---|---|---|---|
| ACC-F1 | Fa0/1–8 | 20 | Administration |
| ACC-F1 | Fa0/9–22 | 60 | Retail Banking |
| ACC-F1 | Fa0/23 | 80 | Printer |
| ACC-F1 | Fa0/24 | 99 | AP |
| ACC-F2 | Fa0/1–12 | 30 | Finance |
| ACC-F2 | Fa0/13–22 | 40 | HR |
| ACC-F2 | Fa0/23 | 80 | Printer |
| ACC-F2 | Fa0/24 | 99 | AP |
| ACC-F3 | Fa0/1–8 | 10 | Executive |
| ACC-F3 | Fa0/9–22 | 50 | IT |
| ACC-F3 | Fa0/23 | 80 | Printer |
| ACC-F3 | Fa0/24 | 99 | AP |
| ACC-SRV | Fa0/1–3 | 70 | Internal servers |
| ACC-SRV | Fa0/4 | 99 | WLC (provisional) |
| SW-DMZ | Fa0/1 | 200 | Web server |
| SW-DMZ | Gi0/1 | 200 | FW1 DMZ connection |

**Expected result:**

- Required VLANs exist on the appropriate switches.
- Departmental access ports belong to their assigned VLANs.
- Unused access ports are assigned to VLAN 999 and administratively shut down.
- SW-DMZ connects the web server and firewall DMZ interface through VLAN 200.

**Recorded result:** VLAN configuration and access-port assignments were completed.

## 4. Trunk Verification

**Command:**

```cisco
show interfaces trunk
```

### Trunk configuration

The configured trunk links use:

| Parameter | Configuration |
|---|---|
| Encapsulation | IEEE 802.1Q |
| Native VLAN | 999 |
| DTP negotiation | Disabled |
| Unused native VLAN | 999 |

The DS1–DS2 EtherChannel trunk allows:

```text
10,20,30,40,50,60,70,80,90,99-100
```

VLAN 999 is intentionally excluded from the allowed VLAN list.

**Expected result:**

- Configured trunk interfaces operate in trunking mode.
- Native VLAN is 999.
- Required VLANs are allowed across the trunks.
- VLAN 999 is not included in the allowed VLAN list.
- DTP negotiation is disabled on configured trunks.

**Recorded result:** Trunk configuration and Layer 2 verification were completed.

## 5. EtherChannel Verification

**Command:**

```cisco
show etherchannel summary
```

### DS1–DS2 EtherChannel

| Parameter | Actual configuration |
|---|---|
| Port-channel | Po1 |
| Member interface 1 | Gi1/0/23 |
| Member interface 2 | Gi1/0/24 |
| Protocol | Static (`-`) |
| Mode | On |
| Native VLAN | 999 |

### Recorded verification status

The EtherChannel summary showed:

```text
Po1(SU)
Gi1/0/23(P)
Gi1/0/24(P)
```

Flags:

- `S` – Layer 2 port-channel.
- `U` – Port-channel in use.
- `P` – Interface successfully bundled into the port-channel.

**Expected result:**

- Po1 operates as a Layer 2 EtherChannel.
- Both physical interfaces are bundled.
- The port-channel is operational.

**Recorded result:** EtherChannel successfully operated using static mode.

### Implementation note

LACP was initially attempted, but Packet Tracer produced VLAN-mask compatibility errors and suspended member ports.

Static EtherChannel mode (`channel-group 1 mode on`) was selected instead. Both member interfaces subsequently joined Po1 successfully.

## 6. Spanning Tree Protocol Verification

**Command:**

```cisco
show spanning-tree root
```

### STP configuration

Rapid PVST+ was enabled on all seven Layer 2 switches.

The distribution switches were assigned primary root responsibilities as follows:

| VLAN | VLAN Name | Primary Root Switch |
|---|---|---|
| 10 | Executive | DS1 |
| 20 | Administration | DS2 |
| 30 | Finance | DS1 |
| 40 | HR | DS2 |
| 50 | IT | DS1 |
| 60 | Retail Banking | DS2 |
| 70 | Servers | DS1 |
| 80 | Printers | DS2 |
| 90 | Corp-WiFi | DS1 |
| 99 | Net-Mgmt | DS1 |
| 100 | Guest-WiFi | DS2 |

**Expected result:**

- Rapid PVST+ is enabled.
- DS1 is the intended primary root for its assigned VLANs.
- DS2 is the intended primary root for its assigned VLANs.
- STP maintains a loop-free Layer 2 topology.

**Recorded result:** STP root distribution was configured and Layer 2 verification was completed.

## 7. Additional Layer 2 Security Checks

The following configurations were implemented:

| Security feature | Implementation |
|---|---|
| VTP | Transparent mode |
| DTP | Disabled on configured trunks |
| Native VLAN | VLAN 999 |
| PortFast | Enabled on endpoint access ports |
| BPDU Guard | Enabled on endpoint access ports |
| Unused ports | Assigned to VLAN 999 and shut down |

## 8. Test Summary

| Test Category | Result |
|---|---|
| VLAN creation | Completed |
| Access-port assignments | Completed |
| Trunk configuration | Completed |
| Native VLAN configuration | Completed |
| DTP disabled | Completed |
| EtherChannel | Operational |
| Rapid PVST+ | Configured |
| STP root distribution | Configured |
| PortFast and BPDU Guard | Configured |
| Unused-port shutdown | Configured |

## 9. Conclusion

The Day 3 Layer 2 implementation established the switching foundation of the Regional Bank Headquarters Enterprise Network.

Departmental VLANs, access-port assignments, 802.1Q trunking, static EtherChannel, Rapid PVST+, and Layer 2 security controls were implemented.

The DS1–DS2 EtherChannel was successfully established using static mode after LACP compatibility issues in Packet Tracer.

The Layer 2 implementation provides the foundation for the upcoming Layer 3 configuration, including inter-VLAN routing, gateway redundancy, and network connectivity testing.