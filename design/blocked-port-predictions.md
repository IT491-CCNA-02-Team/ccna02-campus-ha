# Blocked-Port Predictions (US-01): predicted before building, verified Oct 26

Author: Adam Soto, Oct 10, 2026. Status: predictions approved with the signed scope; observed results filled in Oct 26, 2026 (US-03, tests T-02 and T-03).

These predict the **Sprint 2 state** (priorities configured, before EtherChannel bundling).
Observed columns come from `show spanning-tree` on all six switches after Rapid PVST+ and root priorities were configured (files `evidence/T-02-03_<switch>_spanning-tree.txt`). Any mismatch needs a root-cause explanation (test T-03).
Post-bundle predictions (Po13, Po24) were redone in Sprint 3 before the EtherChannel build; see the Sprint 3 section below.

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
Independent verification of T-02 and T-03 by the Test and QA Lead: Pass (Nov 20), see design/test-plan.md.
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

ACC-3 Fa0/2 blocks only because it is a parallel cable to DIST-1. After Po13 (and Po24 on ACC-4) are bundled, STP sees one logical link and these blocks should disappear. Predictions for the bundled state were redone before the EtherChannel build (Sprint 3 section below).

---

# Sprint 3: bundled topology (US-04), predicted before the EtherChannel build, verified in T-05

Author: Adam Soto, Nov 1, 2026. Status: predicted before Po13 and Po24 were built.

**Note:** Po13 and Po24 were renumbered to Po3 and Po4 during the build (Packet Tracer 2960s only accept channel-group 1 to 6). The links and member ports are the same, and this section keeps the original names as written. See "Port-channel numbering change" in the root README. Observed columns were filled in by Joshua Ciffer (Test and QA Lead) on Nov 5, 2026, from `show spanning-tree` on all six switches after the build (`evidence/T-05_<switch>_qa-spanning-tree-bundled.txt`).

**T-05 result: PASS.** Every root, port role, and blocked port matched the prediction in every VLAN. Packet Tracer reported a cost of 12 for Po3 and Po4, as predicted. DIST-1 and DIST-2 Fa0/1 and Fa0/2 no longer appear in spanning tree, and no parallel-link role flips were seen.

**Observation:** Po1 still appears in `show spanning-tree` under VLAN 1 (Desg FWD) even though `show etherchannel summary` shows it as Layer 3 (RU) and pings across it succeed. VLAN 1 is unused, so this has no effect on the design. It is recorded as a Packet Tracer display quirk.

## What changes when the links are bundled

- **Po13** (DIST-1 Fa0/6-7 to ACC-3 Fa0/1-2) and **Po24** (DIST-2 Fa0/7-8 to ACC-4 Fa0/2-3) each become one logical link to spanning tree.
- **Path cost:** a 2-link FastEthernet port-channel (200 Mbps) uses a short-method cost of **12**, compared to 19 for a single FastEthernet link. All other access uplinks stay at 19.
- **Po1** (DIST-1 to DIST-2 Fa0/1-2) becomes a Layer 3 routed link. DIST-1 and DIST-2 Fa0/1 and Fa0/2 should no longer appear in `show spanning-tree` output.
- **Parallel-cable blocks disappear.** ACC-3 Fa0/2, ACC-4 Fa0/3 and DIST-1 Fa0/7 no longer block, because each pair is now one link. This should also remove the role flips recorded in T-03.

**Rules applied:** same as Sprint 2. Lowest root path cost first, then lowest neighbor bridge ID, then lowest neighbor port. On a link between two non-root switches, the switch with the lower cost to the root gets the designated port, and the other end blocks.

## Summary

| VLAN | Root | Sprint 2 blocked ports | Predicted blocked ports (bundled) | Decided by | Observed |
|---|---|---|---|---|---|
| 10 | DIST-1 | DIST-2 Fa0/4 | DIST-2 Fa0/4 | MAC tie-break (unchanged, no bundles in VLAN 10) | Match |
| 20 | DIST-2 | DIST-1 Fa0/8, ACC-4 Fa0/3 | DIST-1 Fa0/4 | Cost (31 vs 38), previously MAC | Match |
| 30 | DIST-1 | ACC-3 Fa0/2, DIST-2 Fa0/5 | DIST-2 Fa0/5 | Cost (31 vs 38), previously MAC | Match |
| 40 | DIST-2 | DIST-1 Fa0/7, DIST-1 Fa0/8, ACC-4 Fa0/3 | DIST-1 Fa0/8 | MAC tie-break (31 vs 31) | Match |
| 99 / 999 | DIST-1 | ACC-3 Fa0/2, DIST-2 Fa0/4, Fa0/5, Fa0/7, Fa0/8 | DIST-2 Fa0/4, Fa0/5, Po24 | MAC tie-break (31 vs 31) | Match |

**Tie-breaks that changed:** VLANs 20 and 30 are now decided by path cost instead of MAC. In VLAN 20, DIST-1's root port moves from Fa0/4 (toward ACC-1) to Fa0/8 (toward ACC-4), so the blocked port moves to the opposite cable.

**Tie-breaks that remain:** VLANs 10, 40, 99 and 999 are still decided by MAC. In VLANs 40, 99 and 999 the two bundles cancel each other out (12 + 19 either way), so ACC-3 wins on its lower MAC. Removing these would require manual port-cost tuning, which is outside the project scope. Root elections are still never decided by MAC.

**Sensitivity:** these predictions hold for any port-channel cost below 19. If Packet Tracer reports a cost other than 12, the roles and blocked ports should not change; only the cost values do.

## Detail per VLAN

### VLAN 10: root DIST-1 (ACC-1, ACC-2), unchanged

| Switch | Port (toward) | Predicted role | Predicted state | Observed role | Observed state | Match? |
|---|---|---|---|---|---|---|
| DIST-1 | Fa0/4 (ACC-1) | Designated | FWD | Designated | FWD | Yes |
| DIST-1 | Fa0/5 (ACC-2) | Designated | FWD | Designated | FWD | Yes |
| ACC-1 | Fa0/1 (DIST-1) | Root | FWD | Root | FWD | Yes |
| ACC-1 | Fa0/2 (DIST-2) | Designated | FWD | Designated | FWD | Yes |
| ACC-2 | Fa0/1 (DIST-1) | Root | FWD | Root | FWD | Yes |
| ACC-2 | Fa0/2 (DIST-2) | Designated | FWD | Designated | FWD | Yes |
| DIST-2 | Fa0/5 (ACC-2) | Root | FWD | Root | FWD | Yes |
| DIST-2 | Fa0/4 (ACC-1) | Alternate | **BLK** | Alternate | **BLK** | Yes |

Why: neither ACC-1 nor ACC-2 is bundled. DIST-2's two paths still tie at 38, and ACC-2's MAC is lower than ACC-1's.

### VLAN 20: root DIST-2 (ACC-1, ACC-4)

| Switch | Port (toward) | Predicted role | Predicted state | Observed role | Observed state | Match? |
|---|---|---|---|---|---|---|
| DIST-2 | Fa0/4 (ACC-1) | Designated | FWD | Designated | FWD | Yes |
| DIST-2 | Po24 (ACC-4) | Designated | FWD | Designated | FWD | Yes |
| ACC-1 | Fa0/2 (DIST-2) | Root | FWD | Root | FWD | Yes |
| ACC-1 | Fa0/1 (DIST-1) | Designated | FWD | Designated | FWD | Yes |
| ACC-4 | Po24 (DIST-2) | Root | FWD | Root | FWD | Yes |
| ACC-4 | Fa0/1 (DIST-1) | Designated | FWD | Designated | FWD | Yes |
| DIST-1 | Fa0/8 (ACC-4) | Root | FWD | Root | FWD | Yes |
| DIST-1 | Fa0/4 (ACC-1) | Alternate | **BLK** | Alternate | **BLK** | Yes |

Why: DIST-1 reaches DIST-2 through ACC-4 for 31 (19 + Po24 at 12) and through ACC-1 for 38. ACC-4 wins on cost. On the ACC-1 link, ACC-1 (19) is closer to the root than DIST-1 (31), so DIST-1 Fa0/4 blocks.

### VLAN 30: root DIST-1 (ACC-2, ACC-3)

| Switch | Port (toward) | Predicted role | Predicted state | Observed role | Observed state | Match? |
|---|---|---|---|---|---|---|
| DIST-1 | Fa0/5 (ACC-2) | Designated | FWD | Designated | FWD | Yes |
| DIST-1 | Po13 (ACC-3) | Designated | FWD | Designated | FWD | Yes |
| ACC-2 | Fa0/1 (DIST-1) | Root | FWD | Root | FWD | Yes |
| ACC-2 | Fa0/2 (DIST-2) | Designated | FWD | Designated | FWD | Yes |
| ACC-3 | Po13 (DIST-1) | Root | FWD | Root | FWD | Yes |
| ACC-3 | Fa0/3 (DIST-2) | Designated | FWD | Designated | FWD | Yes |
| DIST-2 | Fa0/6 (ACC-3) | Root | FWD | Root | FWD | Yes |
| DIST-2 | Fa0/5 (ACC-2) | Alternate | **BLK** | Alternate | **BLK** | Yes |

Why: DIST-2 reaches DIST-1 through ACC-3 for 31 (19 + Po13 at 12) and through ACC-2 for 38. ACC-3 wins on cost, so the MAC is no longer needed. On the ACC-2 link, ACC-2 (19) is closer to the root than DIST-2 (31), so DIST-2 Fa0/5 blocks.

### VLAN 40: root DIST-2 (ACC-3, ACC-4)

| Switch | Port (toward) | Predicted role | Predicted state | Observed role | Observed state | Match? |
|---|---|---|---|---|---|---|
| DIST-2 | Fa0/6 (ACC-3) | Designated | FWD | Designated | FWD | Yes |
| DIST-2 | Po24 (ACC-4) | Designated | FWD | Designated | FWD | Yes |
| ACC-3 | Fa0/3 (DIST-2) | Root | FWD | Root | FWD | Yes |
| ACC-3 | Po13 (DIST-1) | Designated | FWD | Designated | FWD | Yes |
| ACC-4 | Po24 (DIST-2) | Root | FWD | Root | FWD | Yes |
| ACC-4 | Fa0/1 (DIST-1) | Designated | FWD | Designated | FWD | Yes |
| DIST-1 | Po13 (ACC-3) | Root | FWD | Root | FWD | Yes |
| DIST-1 | Fa0/8 (ACC-4) | Alternate | **BLK** | Alternate | **BLK** | Yes |

Why: DIST-1's two paths tie at 31 (Po13 at 12 + 19 through ACC-3, or 19 + Po24 at 12 through ACC-4). ACC-3 wins on lower MAC (0005 < 00D0). On the ACC-4 link, ACC-4 (12) is closer to the root than DIST-1 (31), so DIST-1 Fa0/8 blocks.

### VLANs 99 and 999: root DIST-1 (all four access switches)

| Switch | Port (toward) | Predicted role | Predicted state | Observed role | Observed state | Match? |
|---|---|---|---|---|---|---|
| DIST-1 | Fa0/4, Fa0/5, Fa0/8, Po13 (all access) | Designated | FWD | Designated | FWD | Yes |
| ACC-1 | Fa0/1 (DIST-1) | Root | FWD | Root | FWD | Yes |
| ACC-1 | Fa0/2 (DIST-2) | Designated | FWD | Designated | FWD | Yes |
| ACC-2 | Fa0/1 (DIST-1) | Root | FWD | Root | FWD | Yes |
| ACC-2 | Fa0/2 (DIST-2) | Designated | FWD | Designated | FWD | Yes |
| ACC-3 | Po13 (DIST-1) | Root | FWD | Root | FWD | Yes |
| ACC-3 | Fa0/3 (DIST-2) | Designated | FWD | Designated | FWD | Yes |
| ACC-4 | Fa0/1 (DIST-1) | Root | FWD | Root | FWD | Yes |
| ACC-4 | Po24 (DIST-2) | Designated | FWD | Designated | FWD | Yes |
| DIST-2 | Fa0/6 (ACC-3) | Root | FWD | Root | FWD | Yes |
| DIST-2 | Fa0/4, Fa0/5, Po24 | Alternate | **BLK** | Alternate | **BLK** | Yes |

Why: DIST-2's four paths cost 38 (ACC-1), 38 (ACC-2), 31 (ACC-3) and 31 (ACC-4). ACC-3 and ACC-4 tie, and ACC-3 wins on lower MAC. Every access switch reaches DIST-1 for 19 or less (ACC-4 uses its direct Fa0/1, not Po24), which is lower than DIST-2's 31, so all three of DIST-2's other ports block.
