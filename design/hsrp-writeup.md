# HSRP Design and Development Write-up

## Design

Our campus uses Hot Standby Router Protocol (HSRP) on DIST-1 and DIST-2 so hosts can keep the same default gateway if one distribution switch becomes unavailable. HSRP group numbers match their VLAN numbers: 10 (FACULTY), 20 (STUDENT-LAB), 30 (ADMIN), 40 (LIBRARY), and 99 (MGMT). Each group uses the `.1` virtual IP in its `172.16.<VLAN>.0/24` subnet. DIST-1 uses `.2` and DIST-2 uses `.3` as their real switched virtual interface (SVI) addresses. For example, VLAN 10 has virtual gateway `172.16.10.1`, DIST-1 `172.16.10.2`, and DIST-2 `172.16.10.3`. VLAN 999 has no HSRP group.

The preferred active gateway matches the Rapid-PVST root: DIST-1 for VLANs 10, 30, and 99; DIST-2 for VLANs 20 and 40. Keeping the gateway and spanning-tree root together reduces unnecessary Layer 2 forwarding across the campus. The distribution switches use STP priority 20480 for their primary VLANs and 24576 for their secondary VLANs.

## Priorities, preempt, and tracking

The preferred active switch has HSRP priority **105**, while its peer uses the default priority **100**. The higher priority makes the intended gateway win when both switches are healthy. `standby <group> preempt` lets that switch reclaim the active role after recovering, instead of leaving the backup active indefinitely.

Both switches track their router-facing `GigabitEthernet0/1` interface with `standby <group> track GigabitEthernet0/1`. If that uplink goes down, Packet Tracer applies the default **10-point** decrement, lowering the preferred active priority from 105 to 95. The peer at 100 can then become active.

## Misaligned vs aligned test (T-08)

T-08 compared a deliberately misaligned gateway and STP-root arrangement with the corrected alignment. For the VLAN 10 test path, the documented comparison showed **three switch hops** in the misaligned case versus **one switch hop** after alignment. The annotated Packet Tracer screenshots show the forwarding-path comparison; they should be interpreted as evidence of this specific simulation, not as a guarantee for every traffic flow.

![Figure 1. T-08 misaligned VLAN 10 path, annotated in Packet Tracer.](../evidence/T-08_misaligned-path.png)

![Figure 2. T-08 aligned VLAN 10 path, annotated in Packet Tracer.](../evidence/T-08_aligned-path.png)

## Tracking finding

Our original design specified priority 110 and a tracking decrement of 20, but this Packet Tracer implementation would not accept a decrement argument. Its supported command uses no number and defaults to a decrement of 10. With priority 110, losing the uplink would produce a 100-to-100 tie; the higher interface IP would favor DIST-2, preventing the intended takeover for VLANs 20 and 40. Changing the preferred active priority to 105 makes the failed-uplink priority 95, below the backup's 100.

The November 10 preliminary T-10 check (`evidence/T-10_DIST-2_tracking-fix-check.txt`) confirmed that shutting DIST-2 Gi0/1 allowed DIST-1 to become active for VLANs 20 and 40. Restoring the interface allowed DIST-2 to preempt and regain both groups. This check was separate from the later formal QA runs. The change is also recorded in `design/root-hsrp-table.md`.

## On real hardware

On Cisco hardware supporting an explicit decrement, I would keep the original priority of 110 and configure `standby <group> track GigabitEthernet0/1 20`. I would then verify failover and recovery using `show standby brief` and controlled uplink shutdown tests.
