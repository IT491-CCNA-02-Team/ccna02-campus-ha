# Naming Convention (DRAFT — adopt at kickoff 9/29)

## Devices
| Name | Device | Role |
|---|---|---|
| DIST-1, DIST-2 | Catalyst 3560 | Distribution pair / STP roots / HSRP pair |
| ACC-1 … ACC-4 | Catalyst 2960 | Access switches, dual-homed |
| ROGUE-SW | Catalyst 2960 | BPDU Guard / Root Guard test device |
| R-EDGE | ISR 4331 | Upstream router, HSRP tracked target |
| PC-V<vlan>-<nn> | PC | e.g. PC-V10-01 |
| SRV-01, SRV-02 | Server | Ping / traffic targets |

## Port-channels (number = link)
| Po | Link | Type |
|---|---|---|
| Po1 | DIST-1 ↔ DIST-2 | Layer 3 EtherChannel |
| Po11–Po14 | DIST-1 ↔ ACC-1…ACC-4 | L2 (LACP unless noted) |
| Po21–Po24 | DIST-2 ↔ ACC-1…ACC-4 | L2 (LACP unless noted; ≥1 PAgP) |

## Interface descriptions
`TO-<neighbor>_<Po or port>`, e.g. `TO-DIST-1_Po11`, `TO-PC-V10-01`, `TO-R-EDGE_UPLINK`

## VLANs
| ID | Name |
|---|---|
| 10 | FACULTY |
| 20 | STUDENT-LAB |
| 30 | ADMIN |
| 40 | LIBRARY |
| 99 | MGMT |
| 999 | NATIVE-UNUSED |

## Proposed uplink cabling (keeps STP costs symmetric)
Every access switch: Fa0/21–22 → DIST-1, Fa0/23–24 → DIST-2 (all FastEthernet).
The 2960 has only two Gigabit ports; mixing Gig and Fast uplinks would skew STP path costs.
