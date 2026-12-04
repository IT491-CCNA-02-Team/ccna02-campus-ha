# Root & HSRP Assignment Table — SOURCE OF TRUTH

Status: **STP design complete (Adam, Oct 10, 2026). HSRP design complete (Marco, Oct 13, 2026). Approved by the sponsor with the signed scope. STP priorities configured and verified Oct 26, 2026 (US-03).**

## Spanning tree priorities (Rapid PVST+)

| VLAN | Name | Subnet | STP primary | Priority | STP secondary | Priority |
|---|---|---|---|---|---|---|
| 10 | FACULTY | 172.16.10.0/24 | DIST-1 | 20480 | DIST-2 | 24576 |
| 20 | STUDENT-LAB | 172.16.20.0/24 | DIST-2 | 20480 | DIST-1 | 24576 |
| 30 | ADMIN | 172.16.30.0/24 | DIST-1 | 20480 | DIST-2 | 24576 |
| 40 | LIBRARY | 172.16.40.0/24 | DIST-2 | 20480 | DIST-1 | 24576 |
| 99 | MGMT | 172.16.99.0/24 | DIST-1 | 20480 | DIST-2 | 24576 |
| 999 | NATIVE-UNUSED | — | DIST-1 | 20480 | DIST-2 | 24576 |

- Access switches (ACC-1 to ACC-4) stay at the default **32768** and can never win.
- **28672 is reserved** for a future tertiary root (Appendix H stretch goal: third distribution switch).
- Rule: **no root election is ever decided by MAC address.** Every role has its own priority.
- `show spanning-tree` displays priority + VLAN number (e.g. 20480 on VLAN 10 shows as 20490).

### Why the VLANs are split this way

- **Both switches carry traffic.** With every VLAN rooted on one switch, the other would sit idle and its uplinks would block. Splitting the roots means DIST-1 forwards for VLANs 10 and 30 while DIST-2 forwards for 20 and 40, so both distribution switches and both uplinks from each access switch are in use.
- **Balanced by access switch, not just by count.** Every access switch carries one VLAN rooted on each distribution switch (ACC-1: 10 and 20, ACC-2: 10 and 30, ACC-3: 30 and 40, ACC-4: 20 and 40), so each one uses both of its uplinks in normal operation.
- **Management stays on the primary.** VLAN 99 (MGMT) and VLAN 999 (native, no hosts) are rooted on DIST-1 with the first two user VLANs. They carry almost no traffic, so they do not unbalance the split.
- **Either switch can carry everything.** Each switch is secondary for the other's VLANs, so if one fails the other becomes root and HSRP active for all of them (C-11 and C-12).
- **The gateway follows the root.** HSRP active is set to the same switch as the STP root for each VLAN (see the rule below), so traffic never detours to reach its gateway (T-08).

## HSRP

| VLAN | HSRP active (= STP root) | Group | Virtual IP | Active priority | Standby priority | Preempt | Tracked interface / decrement |
|---|---|---|---|---|---|---|---|
| 10 | DIST-1 |10|172.16.10.1| 105 | 100 | Yes | Gi0/1 / 10 |
| 20 | DIST-2 |20|172.16.20.1| 105 | 100 | Yes | Gi0/1 / 10 |
| 30 | DIST-1 |30|172.16.30.1| 105 | 100 | Yes | Gi0/1 / 10 |
| 40 | DIST-2 |40|172.16.40.1| 105 | 100 | Yes | Gi0/1 / 10 |
| 99 | DIST-1 |99|172.16.99.1| 105 | 100 | Yes | Gi0/1 / 10 |

**Tracking change (Nov 10, 2026):** the design originally used active priority 110 with a tracking decrement of 20. Packet Tracer only accepts `standby <group> track GigabitEthernet0/1` with no decrement, so the decrement is always the default of 10. With 110, a failed uplink would drop the active switch to 100, tying the standby, and the tie would go to the higher IP (DIST-2), so failover would not work for VLANs 20 and 40. The active priority was lowered to 105: a failed uplink drops it to 95, below the standby's 100, so the standby takes over in every VLAN.

**Rule:** the HSRP active router must equal the STP primary root for every VLAN in the final configuration. VLAN 999 carries no traffic and has no HSRP group.

**Real interface IPs:** DIST-1 uses .2 and DIST-2 uses .3 in every VLAN subnet (for example 172.16.10.2 and 172.16.10.3). The .1 address is the shared virtual gateway.

**Router uplinks (tracked interfaces):**

| Link | Subnet | Distribution side | Router side |
|---|---|---|---|
| DIST-1 to router | 172.16.255.0/30 | Gi0/1 = .1 | Gig0/0/0 = .2 |
| DIST-2 to router | 172.16.255.4/30 | Gi0/1 = .5 | Gig0/0/1 = .6 |

**Distribution interconnect (Layer 3, not tracked):**

| Link | Subnet | DIST-1 side | DIST-2 side |
|---|---|---|---|
| DIST-1 to DIST-2 (Po1, LACP) | 172.16.254.0/30 | Po1 = .1 | Po1 = .2 |

## VLAN placement

| Access switch | VLANs | Server |
|---|---|---|
| ACC-1 | 10, 20 | SRV-01 (VLAN 10) |
| ACC-2 | 10, 30 | — |
| ACC-3 | 30, 40 | — |
| ACC-4 | 20, 40 | SRV-02 (VLAN 40) |

VLANs 99 and 999 are on all four access switches. Each department VLAN spans two access switches so that every VLAN forms a loop (the DIST-1 ↔ DIST-2 link is Layer 3 and invisible to spanning tree).

## Trunk allowed-VLAN lists

| Trunks to | Allowed VLANs | Native |
|---|---|---|
| ACC-1 | 10, 20, 99, 999 | 999 |
| ACC-2 | 10, 30, 99, 999 | 999 |
| ACC-3 (incl. Po3) | 30, 40, 99, 999 | 999 |
| ACC-4 (incl. Po4) | 20, 40, 99, 999 | 999 |

## Static routes

| Device | Destination network | Subnet mask | Next hop | Purpose |
|---|---|---|---|---|
| R-EDGE | 172.16.0.0 | 255.255.0.0 | 172.16.255.1 (DIST-1) | Route traffic toward campus VLANs through DIST-1 |
| R-EDGE | 172.16.0.0 | 255.255.0.0 | 172.16.255.5 (DIST-2) | Route traffic toward campus VLANs through DIST-2 |
| DIST-1 | 0.0.0.0 | 0.0.0.0 | 172.16.255.2 (R-EDGE) | Forward traffic for unknown destinations to R-EDGE |
| DIST-2 | 0.0.0.0 | 0.0.0.0 | 172.16.255.6 (R-EDGE) | Forward traffic for unknown destinations to R-EDGE |

R-EDGE uses two equal-cost static routes to the campus
network (172.16.0.0/16). Each distribution switch uses
a default static route pointing to its directly connected
R-EDGE interface.