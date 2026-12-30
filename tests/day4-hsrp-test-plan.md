# Day 4 – HSRP Gateway Redundancy Test Plan

## 1. Test Overview

**Project:** Regional Bank Headquarters Enterprise Network

**Testing Phase:** Day 4 – Layer 3 and HSRP Implementation

**Devices Under Test:**
- DS1 – Primary Distribution Switch 1
- DS2 – Primary Distribution Switch 2

**Technology:** HSRP Version 2

**Purpose:**

Verify that HSRP provides redundant default gateways for the eleven internal VLANs and that the Standby distribution switch can take over gateway responsibilities when the Active gateway becomes unavailable.

The test plan also verifies gateway recovery and the intended Active/Standby distribution.

## 2. Test Environment

The following configuration was implemented before testing:

- Eleven internal VLANs configured on DS1 and DS2.
- Layer 3 routing enabled on both distribution switches.
- Eleven SVIs configured on each distribution switch.
- HSRP version 2 enabled on all eleven VLANs.
- HSRP group numbers match VLAN IDs.
- Intended Active switches use priority 110 with preemption enabled.
- Standby switches use priority 100.
- The DS1–DS2 EtherChannel is operational.

### 2.1 Expected HSRP Roles

| VLAN | Department | Expected Active | Expected Standby | Virtual IP |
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

## 3. Test Cases

### Test Case 01 – SVI and Layer 3 Verification

**Objective:** Verify that all eleven SVIs are configured and operational on both distribution switches.

**Commands:**

```cisco
show ip interface brief
show ip route
```

**Expected Results:**
- All eleven configured SVIs are `up/up`.
- IP addresses match the addressing plan.
- Both switches have IP routing enabled.
- Connected and local routes are present for the configured VLAN subnets.

**Actual Result:**

Both DS1 and DS2 were verified to have eleven operational SVIs with the correct IP addresses. Their routing tables contained the expected connected and local routes.

**Status: PASS**

---

### Test Case 02 – HSRP Configuration Verification

**Objective:** Verify that HSRP version 2 is configured correctly across all eleven internal VLANs.

**Commands:**

```cisco
show standby brief
```

**Expected Results:**
- HSRP version 2 is configured.
- Group numbers match VLAN IDs.
- Virtual IP addresses match the addressing plan.
- Intended Active switches have priority 110 and preemption enabled.
- Standby switches have priority 100.

**Actual Result:**

The HSRP configuration was verified on both DS1 and DS2. All eleven groups converged to their intended Active and Standby roles.

**Status: PASS**

---

### Test Case 03 – VLAN 10 HSRP Failover

**Objective:** Verify that DS2 automatically becomes Active when the VLAN 10 SVI on DS1 becomes unavailable.

**Initial State:**

| Switch | VLAN 10 State | Priority |
|---|---|---:|
| DS1 | Active | 110 |
| DS2 | Standby | 100 |

**Procedure:**

On DS1:

```cisco
configure terminal
interface vlan 10
shutdown
end
```

On DS2:

```cisco
show standby brief
```

**Expected Results:**
- DS1 stops acting as the Active gateway for VLAN 10.
- DS2 transitions from Standby to Active.
- The virtual gateway remains `10.10.2.33`.

**Actual Result:**

DS2 successfully transitioned to the Active state after the VLAN 10 SVI on DS1 was disabled.

The DS2 verification output showed:

- VLAN 10 state: Active.
- Active switch: DS2 (local).
- Virtual IP: `10.10.2.33`.

The virtual gateway address remained unchanged.

**Status: PASS**

**Note:** This test simulated an SVI-level failure, not a complete distribution-switch outage.

---

### Test Case 04 – VLAN 10 HSRP Recovery and Preemption

**Objective:** Verify that DS1 reclaims the Active role after its VLAN 10 SVI is restored.

**Procedure:**

On DS1:

```cisco
configure terminal
interface vlan 10
no shutdown
end
```

On both switches:

```cisco
show standby brief
```

**Expected Results:**
- DS1 returns to the Active state.
- DS2 returns to the Standby state.
- The virtual IP remains `10.10.2.33`.
- DS1 reclaims the Active role because of its higher priority and preemption setting.

**Actual Result:**

After restoring the VLAN 10 SVI, DS1 returned to Active and DS2 returned to Standby.

The verification output confirmed that DS1 had reclaimed the Active role.

During convergence, DS2 briefly displayed the HSRP `Speak` state for VLAN 30 before transitioning to `Standby`.

The following state-change message was observed:

```text
%HSRP-6-STATECHANGE: Vlan30 Grp 30 state Speak -> Standby
```

**Status: PASS**

---

### Test Case 05 – HSRP Failover for Remaining VLANs

**Objective:** Verify that the remaining ten VLANs also perform failover and recovery correctly.

**Procedure:**

Perform controlled failover testing on the remaining VLANs, one at a time, while observing the HSRP state on both switches.

**Expected Results:**
- The Standby switch becomes Active when the Active SVI becomes unavailable.
- The virtual IP remains unchanged.
- The original Active switch reclaims its role after recovery and preemption.

**Actual Result:**

Not yet tested.

**Status: NOT RUN**

---

### Test Case 06 – Client-to-Default-Gateway Connectivity

**Objective:** Verify that connected endpoints can reach their respective HSRP virtual gateways.

**Procedure:**

Connect a PC to an appropriate access port, configure its IP address and subnet mask, and use the corresponding HSRP virtual IP as its default gateway.

Example for VLAN 10:

```text
IP Address:      10.10.2.36
Subnet Mask:     255.255.255.240
Default Gateway: 10.10.2.33
```

Then run:

```text
ping 10.10.2.33
```

**Expected Results:**
- The PC receives or uses a valid address in its VLAN subnet.
- The PC successfully reaches the HSRP virtual gateway.

**Actual Result:**

No PCs are currently connected to the topology. Client-to-gateway connectivity has not been tested.

**Status: NOT RUN**

---

### Test Case 07 – Inter-VLAN Connectivity

**Objective:** Verify communication between permitted endpoints in different VLANs.

**Procedure:**

Connect and configure endpoints in at least two different VLANs. Test communication using ping.

**Expected Results:**
- Inter-VLAN routing works through the distribution switches.
- Communication follows the configured routing and security policies.

**Actual Result:**

No PCs are currently connected, and inter-VLAN endpoint communication has not been tested.

**Status: NOT RUN**

---

### Test Case 08 – Full Distribution-Switch Failure

**Objective:** Evaluate gateway redundancy during a complete distribution-switch outage.

**Procedure:**

After saving a separate Packet Tracer checkpoint, simulate a complete DS1 or DS2 outage and observe HSRP role changes across the affected VLANs.

**Expected Results:**
- The surviving distribution switch assumes Active gateway roles for affected VLANs where it has operational SVIs and Layer 2 connectivity.
- Virtual gateway addresses remain unchanged.
- Gateway roles recover appropriately after the failed switch returns.

**Actual Result:**

A complete distribution-switch failure has not been tested.

**Status: NOT RUN**

## 4. Test Summary

| Test ID | Test Description | Status |
|---|---|---|
| TC-01 | SVI and Layer 3 verification | PASS |
| TC-02 | HSRP configuration verification | PASS |
| TC-03 | VLAN 10 HSRP failover | PASS |
| TC-04 | VLAN 10 HSRP recovery and preemption | PASS |
| TC-05 | Remaining VLAN failover tests | NOT RUN |
| TC-06 | Client-to-default-gateway connectivity | NOT RUN |
| TC-07 | Inter-VLAN connectivity | NOT RUN |
| TC-08 | Full distribution-switch failure | NOT RUN |

## 5. Testing Limitations

The following limitations apply to the current test results:

1. Failover and recovery were demonstrated for VLAN 10 using an SVI shutdown and restoration.
2. A complete physical or logical distribution-switch outage has not been tested.
3. No endpoint PCs are connected to the topology yet.
4. Client connectivity and end-to-end traffic continuity have not been verified.
5. Failover testing for the remaining VLANs is pending.

A successful HSRP state transition confirms gateway redundancy at the HSRP control-plane level. It does not independently prove that end-user traffic can pass successfully.

## 6. Conclusion

The Day 4 testing confirmed that both distribution switches have correctly configured Layer 3 interfaces and HSRP version 2 gateway redundancy for eleven internal VLANs.

The VLAN 10 failover and recovery test successfully demonstrated that DS2 can take over gateway responsibilities when DS1's VLAN 10 SVI becomes unavailable, and that DS1 reclaims the Active role after recovery because of its higher priority and preemption configuration.

Further testing is required to verify failover on the remaining VLANs, endpoint connectivity, inter-VLAN communication, and complete distribution-switch failure scenarios.