# Day 4 – Layer 3 Implementation: SVIs and HSRP Gateway Redundancy

## 1. Overview

Day 4 focused on implementing Layer 3 functionality on the two distribution switches (DS1 and DS2) of the Regional Bank Headquarters Enterprise Network.

The main objectives were:

- Enable inter-VLAN routing on both distribution switches.
- Configure Switch Virtual Interfaces (SVIs) for the eleven internal VLANs.
- Assign the planned IP addresses to the distribution switch SVIs.
- Configure HSRP version 2 for default gateway redundancy.
- Distribute active gateway responsibilities between DS1 and DS2.
- Verify HSRP operation and perform a controlled failover and recovery test.

## 2. Layer 3 Configuration

IP routing was enabled on both distribution switches using:

```cisco
ip routing
```

Eleven SVIs were configured on each distribution switch.

All configured SVIs were verified as operational (`up/up`) during implementation.

### 2.1 SVI Addressing

| VLAN | Department / Network | Virtual Gateway | DS1 SVI | DS2 SVI |
|---|---|---|---|---|
| 10 | Executive | 10.10.2.33 | 10.10.2.34 | 10.10.2.35 |
| 20 | Administration | 10.10.1.129 | 10.10.1.130 | 10.10.1.131 |
| 30 | Finance | 10.10.1.65 | 10.10.1.66 | 10.10.1.67 |
| 40 | HR | 10.10.1.225 | 10.10.1.226 | 10.10.1.227 |
| 50 | IT | 10.10.1.161 | 10.10.1.162 | 10.10.1.163 |
| 60 | Retail Banking | 10.10.0.129 | 10.10.0.130 | 10.10.0.131 |
| 70 | Servers | 10.10.2.1 | 10.10.2.2 | 10.10.2.3 |
| 80 | Printers | 10.10.2.49 | 10.10.2.50 | 10.10.2.51 |
| 90 | Corporate Wi-Fi | 10.10.0.1 | 10.10.0.2 | 10.10.0.3 |
| 99 | Network Management | 10.10.1.193 | 10.10.1.194 | 10.10.1.195 |
| 100 | Guest Wi-Fi | 10.10.1.1 | 10.10.1.2 | 10.10.1.3 |

Each VLAN uses its first usable IP address as the HSRP virtual gateway.

VLAN 200 (DMZ) is excluded from the distribution-switch SVI configuration because its default gateway will be provided by the firewall.

## 3. HSRP Version 2 Configuration

HSRP version 2 was configured on all eleven internal VLAN interfaces.

The HSRP group number matches the corresponding VLAN ID.

The gateway redundancy design uses:

- Priority 110 on the intended Active distribution switch.
- Priority 100 on the Standby distribution switch.
- HSRP preemption enabled on the intended Active switch.
- The same virtual IP address on both switches for each VLAN.

### 3.1 Active and Standby Distribution

| VLAN | Department | Active Switch | Standby Switch | Virtual Gateway |
|---|---|---|---|---|
| 10 | Executive | DS1 | DS2 | 10.10.2.33 |
| 20 | Administration | DS2 | DS1 | 10.10.1.129 |
| 30 | Finance | DS1 | DS2 | 10.10.1.65 |
| 40 | HR | DS2 | DS1 | 10.10.1.225 |
| 50 | IT | DS1 | DS2 | 10.10.1.161 |
| 60 | Retail Banking | DS2 | DS1 | 10.10.0.129 |
| 70 | Servers | DS1 | DS2 | 10.10.2.1 |
| 80 | Printers | DS2 | DS1 | 10.10.2.49 |
| 90 | Corporate Wi-Fi | DS1 | DS2 | 10.10.0.1 |
| 99 | Network Management | DS1 | DS2 | 10.10.1.193 |
| 100 | Guest Wi-Fi | DS2 | DS1 | 10.10.1.1 |

This distribution balances gateway responsibilities across the two distribution switches.

The intended HSRP Active roles also align with the STP root bridge assignments configured during Day 3.

## 4. Verification Results

The following commands were used to verify the Layer 3 and HSRP configuration:

```cisco
show ip interface brief
show ip route
show standby brief
show etherchannel summary
show interfaces trunk
```

### 4.1 SVI Verification

**Result: PASS**

- Eleven SVIs configured on DS1.
- Eleven SVIs configured on DS2.
- All eleven SVIs on each switch were verified as `up/up`.
- IP addresses matched the addressing plan.
- Both switches had IP routing enabled.
- Connected and local routes appeared in their respective routing tables.

### 4.2 HSRP Verification

**Result: PASS**

The `show standby brief` command was used on both distribution switches.

Verification confirmed:

- HSRP version 2 configuration.
- Correct virtual gateway addresses.
- Correct HSRP group numbers.
- Correct Active and Standby assignments.
- Priority 110 on intended Active switches.
- Preemption enabled on intended Active switches.

All eleven HSRP groups converged to their intended Active/Standby roles.

### 4.3 STP and EtherChannel Verification

**Result: PASS**

The previously configured Layer 2 infrastructure remained operational during Day 4 verification.

- Rapid PVST+ was configured.
- STP root assignments matched the intended distribution.
- The DS1–DS2 EtherChannel remained operational.
- Port-channel 1 was verified as `Po1(SU)`.
- Both member interfaces were verified as bundled (`P`).
- Trunk native VLAN and allowed VLAN settings were verified.

The EtherChannel uses static mode (`channel-group 1 mode on`) because LACP attempts in Packet Tracer resulted in compatibility errors and suspended member ports.

Static EtherChannel does not negotiate link membership, so production deployment should prefer LACP where supported and compatible.

## 5. HSRP Failover and Recovery Test

### 5.1 Test Objective

Verify that DS2 automatically assumes the Active gateway role when DS1's VLAN 10 SVI becomes unavailable, and that DS1 reclaims the Active role after recovery.

### 5.2 Initial State

Before the test:

| Switch | VLAN 10 State | Priority |
|---|---|---|
| DS1 | Active | 110 |
| DS2 | Standby | 100 |

Virtual gateway: `10.10.2.33`

### 5.3 Failure Simulation

The VLAN 10 SVI on DS1 was temporarily disabled:

```cisco
configure terminal
interface vlan 10
shutdown
end
```

This simulated an individual VLAN gateway interface failure rather than a complete distribution-switch failure.

### 5.4 Failover Result

**Result: PASS**

After the DS1 VLAN 10 SVI was disabled, DS2 transitioned to the Active state.

The observed DS2 output showed:

- VLAN 10 state: Active.
- Active router: local (DS2).
- Virtual IP: `10.10.2.33`.

The virtual gateway address remained unchanged.

### 5.5 Recovery Simulation

The VLAN 10 SVI on DS1 was restored:

```cisco
configure terminal
interface vlan 10
no shutdown
end
```

After recovery and HSRP convergence, verification showed:

| Switch | VLAN 10 State |
|---|---|
| DS1 | Active |
| DS2 | Standby |

**Result: PASS**

DS1 reclaimed the Active role because it had the higher priority (110) and preemption enabled.

The test demonstrated that HSRP failover and preemption-based recovery were functioning as intended.

### 5.6 Test Limitations

This was an SVI-level failure simulation, not a complete distribution-switch outage.

No end-user PCs were connected to the topology during this test.

Therefore:

- Client-to-gateway connectivity was not tested.
- End-to-end traffic continuity was not verified.
- Full-switch failure and recovery were not tested.

## 6. Outstanding Tests

The following tests remain for later implementation phases:

| Test | Status |
|---|---|
| VLAN 10 HSRP failover | PASS |
| VLAN 10 HSRP recovery | PASS |
| Client-to-default-gateway connectivity | NOT RUN |
| Inter-VLAN communication | NOT RUN |
| End-to-end connectivity | NOT RUN |
| Full distribution-switch failure test | NOT RUN |
| HSRP failover for remaining VLANs | NOT RUN |

These tests require additional endpoint configuration and/or controlled failure testing.

## 7. Configuration Backups

The following configuration backups are maintained in the repository:

```text
configs/
├── DS1-day4.txt
└── DS2-day4.txt
```

The backups contain the Day 4 running configurations of the two distribution switches.

## 8. Day 4 Deliverables

| Deliverable | Status |
|---|---|
| Layer 3 routing enabled on DS1 and DS2 | Completed |
| Eleven SVIs configured on DS1 | Completed |
| Eleven SVIs configured on DS2 | Completed |
| HSRP version 2 configured | Completed |
| Active/Standby distribution verified | Completed |
| VLAN 10 failover test | Completed |
| VLAN 10 recovery test | Completed |
| Configuration backups | To be maintained in repository |
| Client connectivity tests | Pending |

## 9. Conclusion

Day 4 successfully implemented Layer 3 gateway functionality and first-hop redundancy for the Regional Bank Headquarters Enterprise Network.

Both distribution switches now provide redundant virtual gateways for eleven internal VLANs using HSRP version 2.

The VLAN 10 failover and recovery test demonstrated that the standby distribution switch can take over gateway responsibilities and that the preferred Active switch can reclaim its role after recovery.

The project is ready to proceed to the next implementation phase, while client connectivity and broader redundancy testing remain outstanding.