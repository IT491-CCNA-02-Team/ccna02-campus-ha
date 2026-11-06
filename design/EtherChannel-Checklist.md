# EtherChannel Checklist

Author: Prabhjot Singh. Every value here must match design/root-hsrp-table.md.

Po3 and Po4 were planned as Po13 and Po24. They were renumbered during the Sprint 3 build because Packet Tracer 2960s only accept channel-group 1 to 6. See the root README.

## 1. EtherChannel design

| Parameter | Po1 | Po3 | Po4 |
|---|---|---|---|
| Devices | DIST-1 / DIST-2 | DIST-1 / ACC-3 | DIST-2 / ACC-4 |
| Department / role | Distribution transit | Administration + Library | Student Labs + Library |
| Protocol | LACP | LACP | PAgP |
| Negotiation | Active / Active | Active / Active | Desirable / Desirable |
| Type | Layer 3 routed | Layer 2 trunk | Layer 2 trunk |
| Port-channel ID | 1 | 3 | 4 |
| Native VLAN | N/A | 999 | 999 |
| Allowed VLANs | N/A | 30, 40, 99, 999 | 20, 40, 99, 999 |
| IP addresses | DIST-1: 172.16.254.1/30, DIST-2: 172.16.254.2/30 | None (Layer 2) | None (Layer 2) |
| Spanning tree | Not applicable | Rapid PVST+ | Rapid PVST+ |

## 2. Physical member connections

| Bundle | Device A / port | Device B / port | Cable |
|---|---|---|---|
| Po1 | DIST-1 Fa0/1 | DIST-2 Fa0/1 | Copper cross-over |
| Po1 | DIST-1 Fa0/2 | DIST-2 Fa0/2 | Copper cross-over |
| Po3 | DIST-1 Fa0/6 | ACC-3 Fa0/1 | Copper cross-over |
| Po3 | DIST-1 Fa0/7 | ACC-3 Fa0/2 | Copper cross-over |
| Po4 | DIST-2 Fa0/7 | ACC-4 Fa0/2 | Copper cross-over |
| Po4 | DIST-2 Fa0/8 | ACC-4 Fa0/3 | Copper cross-over |

## 3. Po1 routed transit subnet

| Network | DIST-1 / Port-channel1 | DIST-2 / Port-channel1 |
|---|---|---|
| 172.16.254.0/30 | 172.16.254.1/30 | 172.16.254.2/30 |

Po1 uses routed interfaces (no switchport).

## 4. VLAN and gateway design consistency

| VLAN | Department | Access placement | STP root = HSRP active |
|---|---|---|---|
| 10 | Faculty | ACC-1 and ACC-2 | DIST-1 |
| 20 | Student Labs | ACC-1 and ACC-4 | DIST-2 |
| 30 | Administration | ACC-2 and ACC-3 | DIST-1 |
| 40 | Library / Shared Services | ACC-3 and ACC-4 | DIST-2 |
| 99 | Switch management | All access switches | DIST-1 |
| 999 | Unused native | Trunk native VLAN | DIST-1 (STP only, no HSRP group) |

## 5. Before bundling, check on both ends of each bundle

- Same speed and duplex on every member port
- Same trunk mode, native VLAN, and allowed-VLAN list on every member port
- Matching protocol (LACP with LACP, PAgP with PAgP) and a mode pair that negotiates
- Verify with `show etherchannel summary`: Layer 2 bundles show (SU), Po1 shows (RU), and every member shows (P)
