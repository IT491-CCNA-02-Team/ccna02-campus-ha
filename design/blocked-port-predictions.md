# Blocked-Port Predictions (US-01): predicted before building, verified Oct 26

Author: Adam Soto, Oct 10, 2026. Status: predictions approved with the signed scope; observed results filled in Oct 26, 2026 (US-03, tests T-02 and T-03).

These predict the **Sprint 2 state** (priorities configured, before EtherChannel bundling).
Observed columns come from `show spanning-tree` on all six switches after Rapid PVST+ and root priorities were configured (files `evidence/T-02-03_<switch>_spanning-tree.txt`). Any mismatch needs a root-cause explanation (test T-03).
Post-bundle predictions (Po13, Po24) will be redone in Sprint 3 before the EtherChannel build.

## Inputs used

**Bridge MACs** (from `show spanning-tree` in the .pkt):

| Rank | Switch | MAC |
|---|---|---|
| 1 (lowest) | ACC-3 | 0005.5EC9.310B |
| 2 | ACC-2 | 000C.85B5.09B6 |
| 3 | ACC-1 | 0030.F25B.1626 |
| 4 (highest) | ACC-4 | 00D0.5877.51C9 |

**Rules applied:** all links FastEthernet (cost 19). Tie-breakers in order: lowest cost, then lowest neighbor bridge ID, then lowest neighbor port number. Ports on the root bridge are always designated.

## Result

PASS on the configurer's check (Adam, Oct 26). Every root and every blocked port matched the prediction on all six switches.
Independent verification of T-02 and T-03 by the Test and QA Lead is still pending, per design/test-plan.md.
One divergence was seen during rollout (VLAN 99 on the ACC-4 Fa0/3 to DIST-2 Fa0/8 link) and was fixed; see Divergences at the end.

## Summary

| VLAN | Root | Predicted blocked ports | Observed |
|---|---|---|---|
| 10 | DIST-1 | DIST-2 Fa0/4 | Match |
| 20 | DIST-2 | DIST-1 Fa0/8, ACC-4 Fa0/3 | Match |
| 30 | DIST-1 | ACC-3 Fa0/2, DIST-2 Fa0/5 | Match |
| 40 | DIST-2 | DIST-1 Fa0/7, DIST-1 Fa0/8, ACC-4 Fa0/3 | Match |
| 99 / 999 | DIST-1 | ACC-3 Fa0/2, DIST-2 Fa0/4, Fa0/5, Fa0/7, Fa0/8 | Match after fix (VLAN 99) |

## Detail per VLAN

### VLAN 10: root DIST-1 (ACC-1, ACC-2)

| Switch | Port (toward) | Predicted role | Predicted state | Observed role | Observed state | Match? |
|---|---|---|---|---|---|---|
| DIST-1 | Fa0/4 (ACC-1) | Designated | FWD | Designated | FWD | Yes |
| DIST-1 | Fa0/5 (ACC-2) | Designated | FWD | Designated | FWD | Yes |
| ACC-1 | Fa0/1 (DIST-1) | Root | FWD | Root | FWD | Yes |
| ACC-1 | Fa0/2 (DIST-2) | Designated | FWD | Designated | FWD | Yes |
| ACC-2 | Fa0/1 (DIST-1) | Root | FWD | Root | FWD | Yes |
| ACC-2 | Fa0/2 (DIST-2) | Designated | FWD | Designated | FWD | Yes |
| DIST-2 | Fa0/5 (ACC-2) | Root | FWD | Root | FWD | Yes |
| DIST-2 | Fa0/4 (ACC-1) | Alternate | **BLK** | Alternate | BLK | Yes |

Why: DIST-2's two paths tie at 38; ACC-2's MAC is lower than ACC-1's.

### VLAN 20: root DIST-2 (ACC-1, ACC-4)

| Switch | Port (toward) | Predicted role | Predicted state | Observed role | Observed state | Match? |
|---|---|---|---|---|---|---|
| DIST-2 | Fa0/4 (ACC-1) | Designated | FWD | Designated | FWD | Yes |
| DIST-2 | Fa0/7 (ACC-4) | Designated | FWD | Designated | FWD | Yes |
| DIST-2 | Fa0/8 (ACC-4) | Designated | FWD | Designated | FWD | Yes |
| ACC-1 | Fa0/2 (DIST-2) | Root | FWD | Root | FWD | Yes |
| ACC-1 | Fa0/1 (DIST-1) | Designated | FWD | Designated | FWD | Yes |
| ACC-4 | Fa0/2 (DIST-2 Fa0/7) | Root | FWD | Root | FWD | Yes |
| ACC-4 | Fa0/3 (DIST-2 Fa0/8) | Alternate | **BLK** | Alternate | BLK | Yes |
| ACC-4 | Fa0/1 (DIST-1) | Designated | FWD | Designated | FWD | Yes |
| DIST-1 | Fa0/4 (ACC-1) | Root | FWD | Root | FWD | Yes |
| DIST-1 | Fa0/8 (ACC-4) | Alternate | **BLK** | Alternate | BLK | Yes |

Why: ACC-4's parallel cables tie-break on neighbor port (Fa0/7 < Fa0/8). DIST-1's tie at 38 goes to ACC-1 (lower MAC than ACC-4).

### VLAN 30: root DIST-1 (ACC-2, ACC-3)

| Switch | Port (toward) | Predicted role | Predicted state | Observed role | Observed state | Match? |
|---|---|---|---|---|---|---|
| DIST-1 | Fa0/5 (ACC-2) | Designated | FWD | Designated | FWD | Yes |
| DIST-1 | Fa0/6 (ACC-3) | Designated | FWD | Designated | FWD | Yes |
| DIST-1 | Fa0/7 (ACC-3) | Designated | FWD | Designated | FWD | Yes |
| ACC-2 | Fa0/1 (DIST-1) | Root | FWD | Root | FWD | Yes |
| ACC-2 | Fa0/2 (DIST-2) | Designated | FWD | Designated | FWD | Yes |
| ACC-3 | Fa0/1 (DIST-1 Fa0/6) | Root | FWD | Root | FWD | Yes |
| ACC-3 | Fa0/2 (DIST-1 Fa0/7) | Alternate | **BLK** | Alternate | BLK | Yes |
| ACC-3 | Fa0/3 (DIST-2) | Designated | FWD | Designated | FWD | Yes |
| DIST-2 | Fa0/6 (ACC-3) | Root | FWD | Root | FWD | Yes |
| DIST-2 | Fa0/5 (ACC-2) | Alternate | **BLK** | Alternate | BLK | Yes |

Why: DIST-2's tie at 38 goes to ACC-3 (0005 < 000C). ACC-3's parallel cables tie-break on neighbor port (Fa0/6 < Fa0/7).

### VLAN 40: root DIST-2 (ACC-3, ACC-4)

| Switch | Port (toward) | Predicted role | Predicted state | Observed role | Observed state | Match? |
|---|---|---|---|---|---|---|
| DIST-2 | Fa0/6 (ACC-3) | Designated | FWD | Designated | FWD | Yes |
| DIST-2 | Fa0/7 (ACC-4) | Designated | FWD | Designated | FWD | Yes |
| DIST-2 | Fa0/8 (ACC-4) | Designated | FWD | Designated | FWD | Yes |
| ACC-3 | Fa0/3 (DIST-2) | Root | FWD | Root | FWD | Yes |
| ACC-3 | Fa0/1 (DIST-1) | Designated | FWD | Designated | FWD | Yes |
| ACC-3 | Fa0/2 (DIST-1) | Designated | FWD | Designated | FWD | Yes |
| ACC-4 | Fa0/2 (DIST-2 Fa0/7) | Root | FWD | Root | FWD | Yes |
| ACC-4 | Fa0/3 (DIST-2 Fa0/8) | Alternate | **BLK** | Alternate | BLK | Yes |
| ACC-4 | Fa0/1 (DIST-1) | Designated | FWD | Designated | FWD | Yes |
| DIST-1 | Fa0/6 (ACC-3 Fa0/1) | Root | FWD | Root | FWD | Yes |
| DIST-1 | Fa0/7 (ACC-3 Fa0/2) | Alternate | **BLK** | Alternate | BLK | Yes |
| DIST-1 | Fa0/8 (ACC-4) | Alternate | **BLK** | Alternate | BLK | Yes |

Why: DIST-1's tie at 38 goes to ACC-3 (lower MAC), then ACC-3's Fa0/1 beats its Fa0/2.

### VLANs 99 and 999: root DIST-1 (all four access switches)

| Switch | Port (toward) | Predicted role | Predicted state | Observed role | Observed state | Match? |
|---|---|---|---|---|---|---|
| DIST-1 | Fa0/4 to Fa0/8 (all access) | Designated | FWD | Designated | FWD | Yes |
| ACC-1 | Fa0/1 (DIST-1) | Root | FWD | Root | FWD | Yes |
| ACC-1 | Fa0/2 (DIST-2) | Designated | FWD | Designated | FWD | Yes |
| ACC-2 | Fa0/1 (DIST-1) | Root | FWD | Root | FWD | Yes |
| ACC-2 | Fa0/2 (DIST-2) | Designated | FWD | Designated | FWD | Yes |
| ACC-3 | Fa0/1 (DIST-1 Fa0/6) | Root | FWD | Root | FWD | Yes |
| ACC-3 | Fa0/2 (DIST-1 Fa0/7) | Alternate | **BLK** | Alternate | BLK | Yes |
| ACC-3 | Fa0/3 (DIST-2) | Designated | FWD | Designated | FWD | Yes |
| ACC-4 | Fa0/1 (DIST-1) | Root | FWD | Root | FWD | Yes |
| ACC-4 | Fa0/2, Fa0/3 (DIST-2) | Designated | FWD | Designated | FWD | Yes (VLAN 99 after fix, see Divergences) |
| DIST-2 | Fa0/6 (ACC-3) | Root | FWD | Root | FWD | Yes |
| DIST-2 | Fa0/4, Fa0/5, Fa0/7, Fa0/8 | Alternate | **BLK** | Alternate | BLK | Yes (VLAN 99 after fix, see Divergences) |

Why: DIST-2 can reach the root through any access switch at 38; ACC-3 has the lowest MAC.

## Divergences (test T-03)

**VLAN 99, ACC-4 Fa0/3 to DIST-2 Fa0/8**

Predicted: ACC-4 Fa0/3 Designated FWD, DIST-2 Fa0/8 Alternate BLK.

Observed first: the roles were reversed (ACC-4 Fa0/3 Altn BLK, DIST-2 Fa0/8 Desg FWD). VLAN 999 on the same cable matched.

Root cause: leftover state from the rollout. DIST-1 and DIST-2 were moved to Rapid PVST+ before the access switches, so for a short time links ran in mixed mode. Allowed-VLAN lists matched on both ends, which ruled out configuration. No loop existed, because one end was always blocking.

Fix: `shutdown` / `no shutdown` on ACC-4 Fa0/3. Rechecked both ends: ACC-4 Fa0/3 Desg FWD, DIST-2 Fa0/8 Altn BLK.

Lesson: set the STP mode on every switch before tuning priorities.

Evidence: `evidence/T-03_ACC-4_VLAN99_divergence-before-fix.txt`, `evidence/T-02-03_ACC-4_spanning-tree.txt`, `evidence/T-02-03_DIST-2_spanning-tree.txt` (recheck at the end).

## Note for Sprint 3

ACC-3 Fa0/2 blocks only because it is a parallel cable to DIST-1. After Po13 (and Po24 on ACC-4) are bundled, STP sees one logical link and these blocks should disappear. Predictions for the bundled state will be redone before the EtherChannel build.
