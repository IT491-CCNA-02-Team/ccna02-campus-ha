# Blocked-Port Predictions (US-01) — predicted BEFORE building

Author: Adam Soto · Oct 10, 2026 · Status: **awaiting sponsor approval**

These predict the **Sprint 2 state** (priorities configured, before EtherChannel bundling).
After the Sprint 2 build, fill in the observed columns. Any mismatch needs a root-cause explanation (test T-03).
Post-bundle predictions (Po13, Po24) will be redone in Sprint 3 before the EtherChannel build.

## Inputs used

**Bridge MACs** (from `show spanning-tree` in the .pkt):

| Rank | Switch | MAC |
|---|---|---|
| 1 (lowest) | ACC-3 | 0005.5EC9.310B |
| 2 | ACC-2 | 000C.85B5.09B6 |
| 3 | ACC-1 | 0030.F25B.1626 |
| 4 (highest) | ACC-4 | 00D0.5877.51C9 |

**Rules applied:** all links FastEthernet (cost 19) · tie-breakers in order: lowest cost → lowest neighbor bridge ID → lowest neighbor port number · ports on the root bridge are always designated.

## Summary

| VLAN | Root | Predicted blocked ports |
|---|---|---|
| 10 | DIST-1 | DIST-2 Fa0/4 |
| 20 | DIST-2 | DIST-1 Fa0/8 · ACC-4 Fa0/3 |
| 30 | DIST-1 | ACC-3 Fa0/2 · DIST-2 Fa0/5 |
| 40 | DIST-2 | DIST-1 Fa0/7 · DIST-1 Fa0/8 · ACC-4 Fa0/3 |
| 99 / 999 | DIST-1 | ACC-3 Fa0/2 · DIST-2 Fa0/4, Fa0/5, Fa0/7, Fa0/8 |

## Detail per VLAN

### VLAN 10 — root DIST-1 (ACC-1, ACC-2)

| Switch | Port (toward) | Predicted role | Predicted state | Observed role | Observed state | Match? |
|---|---|---|---|---|---|---|
| DIST-1 | Fa0/4 (ACC-1) | Designated | FWD | | | |
| DIST-1 | Fa0/5 (ACC-2) | Designated | FWD | | | |
| ACC-1 | Fa0/1 (DIST-1) | Root | FWD | | | |
| ACC-1 | Fa0/2 (DIST-2) | Designated | FWD | | | |
| ACC-2 | Fa0/1 (DIST-1) | Root | FWD | | | |
| ACC-2 | Fa0/2 (DIST-2) | Designated | FWD | | | |
| DIST-2 | Fa0/5 (ACC-2) | Root | FWD | | | |
| DIST-2 | Fa0/4 (ACC-1) | Alternate | **BLK** | | | |

Why: DIST-2's two paths tie at 38; ACC-2's MAC is lower than ACC-1's.

### VLAN 20 — root DIST-2 (ACC-1, ACC-4)

| Switch | Port (toward) | Predicted role | Predicted state | Observed role | Observed state | Match? |
|---|---|---|---|---|---|---|
| DIST-2 | Fa0/4 (ACC-1) | Designated | FWD | | | |
| DIST-2 | Fa0/7 (ACC-4) | Designated | FWD | | | |
| DIST-2 | Fa0/8 (ACC-4) | Designated | FWD | | | |
| ACC-1 | Fa0/2 (DIST-2) | Root | FWD | | | |
| ACC-1 | Fa0/1 (DIST-1) | Designated | FWD | | | |
| ACC-4 | Fa0/2 (DIST-2 Fa0/7) | Root | FWD | | | |
| ACC-4 | Fa0/3 (DIST-2 Fa0/8) | Alternate | **BLK** | | | |
| ACC-4 | Fa0/1 (DIST-1) | Designated | FWD | | | |
| DIST-1 | Fa0/4 (ACC-1) | Root | FWD | | | |
| DIST-1 | Fa0/8 (ACC-4) | Alternate | **BLK** | | | |

Why: ACC-4's parallel cables tie-break on neighbor port (Fa0/7 < Fa0/8). DIST-1's tie at 38 goes to ACC-1 (lower MAC than ACC-4).

### VLAN 30 — root DIST-1 (ACC-2, ACC-3)

| Switch | Port (toward) | Predicted role | Predicted state | Observed role | Observed state | Match? |
|---|---|---|---|---|---|---|
| DIST-1 | Fa0/5 (ACC-2) | Designated | FWD | | | |
| DIST-1 | Fa0/6 (ACC-3) | Designated | FWD | | | |
| DIST-1 | Fa0/7 (ACC-3) | Designated | FWD | | | |
| ACC-2 | Fa0/1 (DIST-1) | Root | FWD | | | |
| ACC-2 | Fa0/2 (DIST-2) | Designated | FWD | | | |
| ACC-3 | Fa0/1 (DIST-1 Fa0/6) | Root | FWD | | | |
| ACC-3 | Fa0/2 (DIST-1 Fa0/7) | Alternate | **BLK** | | | |
| ACC-3 | Fa0/3 (DIST-2) | Designated | FWD | | | |
| DIST-2 | Fa0/6 (ACC-3) | Root | FWD | | | |
| DIST-2 | Fa0/5 (ACC-2) | Alternate | **BLK** | | | |

Why: DIST-2's tie at 38 goes to ACC-3 (0005… < 000C…). ACC-3's parallel cables tie-break on neighbor port (Fa0/6 < Fa0/7).

### VLAN 40 — root DIST-2 (ACC-3, ACC-4)

| Switch | Port (toward) | Predicted role | Predicted state | Observed role | Observed state | Match? |
|---|---|---|---|---|---|---|
| DIST-2 | Fa0/6 (ACC-3) | Designated | FWD | | | |
| DIST-2 | Fa0/7 (ACC-4) | Designated | FWD | | | |
| DIST-2 | Fa0/8 (ACC-4) | Designated | FWD | | | |
| ACC-3 | Fa0/3 (DIST-2) | Root | FWD | | | |
| ACC-3 | Fa0/1 (DIST-1) | Designated | FWD | | | |
| ACC-3 | Fa0/2 (DIST-1) | Designated | FWD | | | |
| ACC-4 | Fa0/2 (DIST-2 Fa0/7) | Root | FWD | | | |
| ACC-4 | Fa0/3 (DIST-2 Fa0/8) | Alternate | **BLK** | | | |
| ACC-4 | Fa0/1 (DIST-1) | Designated | FWD | | | |
| DIST-1 | Fa0/6 (ACC-3 Fa0/1) | Root | FWD | | | |
| DIST-1 | Fa0/7 (ACC-3 Fa0/2) | Alternate | **BLK** | | | |
| DIST-1 | Fa0/8 (ACC-4) | Alternate | **BLK** | | | |

Why: DIST-1's tie at 38 goes to ACC-3 (lower MAC), then ACC-3's Fa0/1 beats its Fa0/2.

### VLANs 99 and 999 — root DIST-1 (all four access switches)

| Switch | Port (toward) | Predicted role | Predicted state | Observed role | Observed state | Match? |
|---|---|---|---|---|---|---|
| DIST-1 | Fa0/4–Fa0/8 (all access) | Designated | FWD | | | |
| ACC-1 | Fa0/1 (DIST-1) | Root | FWD | | | |
| ACC-1 | Fa0/2 (DIST-2) | Designated | FWD | | | |
| ACC-2 | Fa0/1 (DIST-1) | Root | FWD | | | |
| ACC-2 | Fa0/2 (DIST-2) | Designated | FWD | | | |
| ACC-3 | Fa0/1 (DIST-1 Fa0/6) | Root | FWD | | | |
| ACC-3 | Fa0/2 (DIST-1 Fa0/7) | Alternate | **BLK** | | | |
| ACC-3 | Fa0/3 (DIST-2) | Designated | FWD | | | |
| ACC-4 | Fa0/1 (DIST-1) | Root | FWD | | | |
| ACC-4 | Fa0/2, Fa0/3 (DIST-2) | Designated | FWD | | | |
| DIST-2 | Fa0/6 (ACC-3) | Root | FWD | | | |
| DIST-2 | Fa0/4, Fa0/5, Fa0/7, Fa0/8 | Alternate | **BLK** | | | |

Why: DIST-2 can reach the root through any access switch at 38; ACC-3 has the lowest MAC.
