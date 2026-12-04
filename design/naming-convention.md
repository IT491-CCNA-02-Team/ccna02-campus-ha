# Naming Convention - Final

## Devices
| Name | Device | Role |
|---|---|---|
| DIST-1, DIST-2 | Catalyst 3560 | Distribution pair / STP roots / HSRP pair |
| ACC-1 … ACC-4 | Catalyst 2960 | Access switches, dual-homed |
| ROGUE-SW | Catalyst 2960 | BPDU Guard / Root Guard test device |
| R-EDGE | ISR 4331 | Upstream router, HSRP tracked target |
| PC-V<vlan>-<nn> | PC | e.g. PC-V10-01 |
| SRV-01, SRV-02 | Server | Ping / traffic targets |

## Port-channels (number = access switch; Po1 = distribution pair)
| Po | Link | Type |
|---|---|---|
| Po1 | DIST-1 ↔ DIST-2 | Layer 3 (LACP) |
| Po3 | DIST-1 ↔ ACC-3 | Layer 2 (LACP) |
| Po4 | DIST-2 ↔ ACC-4 | Layer 2 (PAgP) |

Po3 and Po4 were Po13 and Po24 before the Sprint 3 build. Packet Tracer 2960s only accept channel-group 1 to 6. See the root README.

## Interface descriptions
`TO-<neighbor>_<Po or port>`, e.g. `TO-DIST-1_Po3`, `TO-PC-V10-01`, `TO-R-EDGE_UPLINK`. On a single cable, the port is the neighbor's port (DIST-1 Fa0/4 is `TO-ACC-1_Fa0/1`). Ports reserved for tests are named for their job instead: `TEST-BPDUGUARD` (ACC-2 Fa0/20) and `DOWNSTREAM-ROOTGUARD` (Fa0/24 on every access switch).

## VLANs
| ID | Name |
|---|---|
| 10 | FACULTY |
| 20 | STUDENT-LAB |
| 30 | ADMIN |
| 40 | LIBRARY |
| 99 | MGMT |
| 999 | NATIVE-UNUSED |

## Uplink Cabling (Confirmed October 10, 2026)

The access switches use FastEthernet connections to the distribution switches.

- ACC-1: Fa0/1 to DIST-1, Fa0/2 to DIST-2.
- ACC-2: Fa0/1 to DIST-1, Fa0/2 to DIST-2.
- ACC-3: Fa0/1 and Fa0/2 to DIST-1, Fa0/3 to DIST-2.
- ACC-4: Fa0/1 to DIST-1, Fa0/2 and Fa0/3 to DIST-2.

See design/port-map.md for the exact distribution-side ports.
