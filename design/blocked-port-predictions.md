# Blocked-Port Predictions (US-01): predicted before building, verified Oct 26

Author: Adam Soto, Oct 10, 2026. Status: Sprint 2 predictions approved with the signed scope; observed results recorded Oct 26, 2026 (US-03, tests T-02 and T-03).

These predict the **Sprint 2 state** (priorities configured, before EtherChannel bundling). Observed columns come from `show spanning-tree` on all six switches after Rapid PVST+ and root priorities were configured (files `evidence/T-02-03_<switch>_spanning-tree.txt`). Any mismatch requires a root-cause explanation (test T-03).

Post-bundle predictions are documented separately in the Sprint 3 section below.

## Inputs used

**Bridge MACs** (from `show spanning-tree` in the .pkt):

| Rank | Switch | MAC |
| --- | --- | --- |
| 1 (lowest) | ACC-3 | 0005.5EC9.310B |
| 2 | ACC-2 | 000C.85B5.09B6 |
| 3 | ACC-1 | 0030.F25B.1626 |
| 4 (highest) | ACC-4 | 00D0.5877.51C9 |

**Rules applied:** all links FastEthernet (cost 19). Tie-breakers in order: lowest root path cost, then lowest neighbor bridge ID, then lowest neighbor port ID. Ports on the root bridge are always designated.

## Sprint 2 result

**PASS on the configurer's check (Adam, Oct 26).** Every root and every predicted blocked port matched the observed result on all six switches.

Independent verification of T-02 and T-03 by the Test and QA Lead is still pending, per `design/test-plan.md`.

One divergence was observed during rollout (VLAN 99 on the ACC-4 Fa0/3 to DIST-2 Fa0/8 link) and fixed; see Divergences below.

## Sprint 2 summary

| VLAN | Root | Predicted blocked ports | Observed |
| --- | --- | --- | --- |
| 10 | DIST-1 | DIST-2 Fa0/4 | Match |
| 20 | DIST-2 | DIST-1 Fa0/8, ACC-4 Fa0/3 | Match |
| 30 | DIST-1 | ACC-3 Fa0/2, DIST-2 Fa0/5 | Match |
| 40 | DIST-2 | DIST-1 Fa0/7, DIST-1 Fa0/8, ACC-4 Fa0/3 | Match |
| 99 / 999 | DIST-1 | ACC-3 Fa0/2, DIST-2 Fa0/4, Fa0/5, Fa0/7, Fa0/8 | Match after VLAN 99 fix |

## Sprint 2 detail per VLAN

### VLAN 10: root DIST-1 (ACC-1, ACC-2)

| Switch | Port (toward) | Predicted role | Predicted state | Observed role | Observed state | Match? |
| --- | --- | --- | --- | --- | --- | --- |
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
| --- | --- | --- | --- | --- | --- | --- |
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

Why: ACC-4's parallel cables tie-break on neighbor port (Fa0/7 \< Fa0/8). DIST-1's two paths tie at 38; ACC-1 wins because its MAC is lower than ACC-4's.

### VLAN 30: root DIST-1 (ACC-2, ACC-3)

| Switch | Port (toward) | Predicted role | Predicted state | Observed role | Observed state | Match? |
| --- | --- | --- | --- | --- | --- | --- |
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

Why: DIST-2's two paths tie at 38; ACC-3 wins because its bridge MAC (0005) is lower than ACC-2's (000C). ACC-3's parallel cables tie-break on neighbor port (Fa0/6 \< Fa0/7).

### VLAN 40: root DIST-2 (ACC-3, ACC-4)

| Switch | Port (toward) | Predicted role | Predicted state | Observed role | Observed state | Match? |
| --- | --- | --- | --- | --- | --- | --- |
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

Why: DIST-1's two paths tie at 38; ACC-3 wins because its MAC is lower than ACC-4's. ACC-3's Fa0/1 is selected over Fa0/2 on the parallel links. DIST-1 Fa0/7 and Fa0/8 are alternate because their neighboring access switches have lower root path costs.

### VLANs 99 and 999: root DIST-1 (all four access switches)

| Switch | Port (toward) | Predicted role | Predicted state | Observed role | Observed state | Match? |
| --- | --- | --- | --- | --- | --- | --- |
| DIST-1 | Fa0/4 to Fa0/8 (all access) | Designated | FWD | Designated | FWD | Yes |
| ACC-1 | Fa0/1 (DIST-1) | Root | FWD | Root | FWD | Yes |
| ACC-1 | Fa0/2 (DIST-2) | Designated | FWD | Designated | FWD | Yes |
| ACC-2 | Fa0/1 (DIST-1) | Root | FWD | Root | FWD | Yes |
| ACC-2 | Fa0/2 (DIST-2) | Designated | FWD | Designated | FWD | Yes |
| ACC-3 | Fa0/1 (DIST-1 Fa0/6) | Root | FWD | Root | FWD | Yes |
| ACC-3 | Fa0/2 (DIST-1 Fa0/7) | Alternate | **BLK** | Alternate | BLK | Yes |
| ACC-3 | Fa0/3 (DIST-2) | Designated | FWD | Designated | FWD | Yes |
| ACC-4 | Fa0/1 (DIST-1) | Root | FWD | Root | FWD | Yes |
| ACC-4 | Fa0/2, Fa0/3 (DIST-2) | Designated | FWD | Designated | FWD | Yes (VLAN 99 after fix; see Divergences) |
| DIST-2 | Fa0/6 (ACC-3) | Root | FWD | Root | FWD | Yes |
| DIST-2 | Fa0/4, Fa0/5, Fa0/7, Fa0/8 | Alternate | **BLK** | Alternate | BLK | Yes (VLAN 99 after fix; see Divergences) |

Why: DIST-2 can reach the root through any access switch at a cost of 38. ACC-3 has the lowest MAC, so DIST-2 selects the path through ACC-3 as its root port. Its other listed ports are alternate and block.

## Divergences (test T-03)

**VLAN 99, ACC-4 Fa0/3 to DIST-2 Fa0/8**

Predicted: ACC-4 Fa0/3 Designated FWD; DIST-2 Fa0/8 Alternate BLK.

Observed first: the roles were reversed (ACC-4 Fa0/3 Altn BLK; DIST-2 Fa0/8 Desg FWD). VLAN 999 on the same cable matched.

Root cause: leftover state from the rollout. DIST-1 and DIST-2 were moved to Rapid PVST+ before the access switches, so for a short time links ran in mixed mode. Allowed-VLAN lists matched on both ends, which ruled out a configuration mismatch. No loop existed because one end was always blocking.

Fix: `shutdown` / `no shutdown` on ACC-4 Fa0/3. Rechecked both ends: ACC-4 Fa0/3 Desg FWD; DIST-2 Fa0/8 Altn BLK.

Lesson: set the STP mode on every switch before tuning priorities.

Evidence: `evidence/T-03_ACC-4_VLAN99_divergence-before-fix.txt`, `evidence/T-02-03_ACC-4_spanning-tree.txt`, `evidence/T-02-03_DIST-2_spanning-tree.txt` (recheck at the end).

## Note for Sprint 3

ACC-3 Fa0/2, ACC-4 Fa0/3 and DIST-1 Fa0/7 block in Sprint 2 because they are members of parallel physical links. Once the corresponding links are bundled, spanning tree sees one logical port-channel instead of two independent links. The Sprint 3 predictions below describe the expected post-bundle state.

---

# Sprint 3: bundled topology (US-04), predicted before the EtherChannel build

Author: Adam Soto, Nov 1, 2026. Status: predictions recorded before the EtherChannel build; T-05 observed results pending independent verification.

**Port-channel numbering note:** Po13 and Po24 were the original planned names. During the build, Packet Tracer 2960 switches only accepted channel-group numbers 1 to 6, so the bundles were configured as **Po3 and Po4**. The member links are unchanged. This section uses the actual names Po3 and Po4. See "Port-channel numbering change" in the root README.

Observed columns are marked **Pending T-05** because no post-build `show spanning-tree` evidence has been supplied here. These are predictions, not verified results.

## What changes when the links are bundled

- **Po3** (DIST-1 Fa0/6-7 to ACC-3 Fa0/1-2) and **Po4** (DIST-2 Fa0/7-8 to ACC-4 Fa0/2-3) each become one logical link to spanning tree.
- **Path cost:** a two-link FastEthernet port-channel (200 Mbps) is expected to use short-method cost **12**, compared with 19 for a single FastEthernet link. All other access uplinks remain at 19.
- **Po1** (DIST-1 to DIST-2 Fa0/1-2) becomes a Layer 3 routed link. DIST-1 and DIST-2 Fa0/1 and Fa0/2 should no longer appear as spanning-tree ports.
- **Parallel-cable blocks disappear.** ACC-3 Fa0/2, ACC-4 Fa0/3 and DIST-1 Fa0/7 no longer appear as separate blocked ports because each pair is represented by one logical port-channel. This removes the parallel-link role flips recorded in T-03.

**Rules applied:** same as Sprint 2. Lowest root path cost first, then lowest neighbor bridge ID, then lowest neighbor port ID. On a link between two non-root switches, the switch with the lower root path cost gets the designated port, and the other end becomes alternate/blocking.

## Sprint 3 summary: predicted state

| VLAN | Root | Sprint 2 blocked ports | Predicted blocked ports (bundled) | Decided by | Observed |
| --- | --- | --- | --- | --- | --- |
| 10 | DIST-1 | DIST-2 Fa0/4 | DIST-2 Fa0/4 | MAC tie-break (unchanged; no bundles in VLAN 10) | Pending T-05 |
| 20 | DIST-2 | DIST-1 Fa0/8, ACC-4 Fa0/3 | DIST-1 Fa0/4 | Cost (31 vs 38), replacing the Sprint 2 MAC tie-break | Pending T-05 |
| 30 | DIST-1 | ACC-3 Fa0/2, DIST-2 Fa0/5 | DIST-2 Fa0/5 | Cost (31 vs 38), replacing the Sprint 2 MAC tie-break | Pending T-05 |
| 40 | DIST-2 | DIST-1 Fa0/7, DIST-1 Fa0/8, ACC-4 Fa0/3 | DIST-1 Fa0/8 | MAC tie-break (31 vs 31) | Pending T-05 |
| 99 / 999 | DIST-1 | ACC-3 Fa0/2, DIST-2 Fa0/4, Fa0/5, Fa0/7, Fa0/8 | DIST-2 Fa0/4, Fa0/5, Po4 | MAC tie-break (31 vs 31) | Pending T-05 |

**Tie-breaks that change:** VLANs 20 and 30 are now decided by root path cost instead of MAC. In VLAN 20, DIST-1's root port moves from Fa0/4 (toward ACC-1) to Fa0/8 (toward ACC-4), so the blocked port moves to DIST-1 Fa0/4. In VLAN 30, DIST-2 reaches DIST-1 through ACC-3 at cost 31 instead of through ACC-2 at cost 38, so DIST-2 Fa0/5 blocks.

**Tie-breaks that remain:** VLANs 10, 40, 99 and 999 remain dependent on bridge-ID tie-breaks. In VLANs 40, 99 and 999, the two bundles produce equal total path costs (12 + 19 = 31 in either direction), so ACC-3 wins on its lower MAC. Removing these remaining blocks would require manual port-cost tuning, which is outside the project scope. Root elections are still determined by bridge priority and MAC address, not by path cost.

**Sensitivity:** these predictions assume the port-channel cost is 12. If Packet Tracer reports a different cost below 19, the predicted roles and blocked ports should remain unchanged where the comparison is between a bundled path and a single FastEthernet path. Equal-cost comparisons must be recalculated if the reported costs differ.

## Sprint 3 detail per VLAN

### VLAN 10: root DIST-1 (ACC-1, ACC-2), unchanged

| Switch | Port (toward) | Predicted role | Predicted state | Observed role | Observed state | Match? |
| --- | --- | --- | --- | --- | --- | --- |
| DIST-1 | Fa0/4 (ACC-1) | Designated | FWD | Pending T-05 | Pending T-05 | Pending |
| DIST-1 | Fa0/5 (ACC-2) | Designated | FWD | Pending T-05 | Pending T-05 | Pending |
| ACC-1 | Fa0/1 (DIST-1) | Root | FWD | Pending T-05 | Pending T-05 | Pending |
| ACC-1 | Fa0/2 (DIST-2) | Designated | FWD | Pending T-05 | Pending T-05 | Pending |
| ACC-2 | Fa0/1 (DIST-1) | Root | FWD | Pending T-05 | Pending T-05 | Pending |
| ACC-2 | Fa0/2 (DIST-2) | Designated | FWD | Pending T-05 | Pending T-05 | Pending |
| DIST-2 | Fa0/5 (ACC-2) | Root | FWD | Pending T-05 | Pending T-05 | Pending |
| DIST-2 | Fa0/4 (ACC-1) | Alternate | **BLK** | Pending T-05 | Pending T-05 | Pending |

Why: neither ACC-1 nor ACC-2 is bundled. DIST-2's two paths still tie at 38, and ACC-2's MAC is lower than ACC-1's.

### VLAN 20: root DIST-2 (ACC-1, ACC-4)

| Switch | Port (toward) | Predicted role | Predicted state | Observed role | Observed state | Match? |
| --- | --- | --- | --- | --- | --- | --- |
| DIST-2 | Fa0/4 (ACC-1) | Designated | FWD | Pending T-05 | Pending T-05 | Pending |
| DIST-2 | Po4 (ACC-4) | Designated | FWD | Pending T-05 | Pending T-05 | Pending |
| ACC-1 | Fa0/2 (DIST-2) | Root | FWD | Pending T-05 | Pending T-05 | Pending |
| ACC-1 | Fa0/1 (DIST-1) | Designated | FWD | Pending T-05 | Pending T-05 | Pending |
| ACC-4 | Po4 (DIST-2) | Root | FWD | Pending T-05 | Pending T-05 | Pending |
| ACC-4 | Fa0/1 (DIST-1) | Designated | FWD | Pending T-05 | Pending T-05 | Pending |
| DIST-1 | Fa0/8 (ACC-4) | Root | FWD | Pending T-05 | Pending T-05 | Pending |
| DIST-1 | Fa0/4 (ACC-1) | Alternate | **BLK** | Pending T-05 | Pending T-05 | Pending |

Why: DIST-1 reaches DIST-2 through ACC-4 for 31 (19 + Po4 at 12) and through ACC-1 for 38. ACC-4 wins on cost. On the ACC-1 link, ACC-1 (19) is closer to the root than DIST-1 (31), so DIST-1 Fa0/4 blocks.

### VLAN 30: root DIST-1 (ACC-2, ACC-3)

| Switch | Port (toward) | Predicted role | Predicted state | Observed role | Observed state | Match? |
| --- | --- | --- | --- | --- | --- | --- |
| DIST-1 | Fa0/5 (ACC-2) | Designated | FWD | Pending T-05 | Pending T-05 | Pending |
| DIST-1 | Po3 (ACC-3) | Designated | FWD | Pending T-05 | Pending T-05 | Pending |
| ACC-2 | Fa0/1 (DIST-1) | Root | FWD | Pending T-05 | Pending T-05 | Pending |
| ACC-2 | Fa0/2 (DIST-2) | Designated | FWD | Pending T-05 | Pending T-05 | Pending |
| ACC-3 | Po3 (DIST-1) | Root | FWD | Pending T-05 | Pending T-05 | Pending |
| ACC-3 | Fa0/3 (DIST-2) | Designated | FWD | Pending T-05 | Pending T-05 | Pending |
| DIST-2 | Fa0/6 (ACC-3) | Root | FWD | Pending T-05 | Pending T-05 | Pending |
| DIST-2 | Fa0/5 (ACC-2) | Alternate | **BLK** | Pending T-05 | Pending T-05 | Pending |

Why: DIST-2 reaches DIST-1 through ACC-3 for 31 (19 + Po3 at 12) and through ACC-2 for 38. ACC-3 wins on cost, so the MAC is no longer needed. On the ACC-2 link, ACC-2 (19) is closer to the root than DIST-2 (31), so DIST-2 Fa0/5 blocks.

### VLAN 40: root DIST-2 (ACC-3, ACC-4)

| Switch | Port (toward) | Predicted role | Predicted state | Observed role | Observed state | Match? |
| --- | --- | --- | --- | --- | --- | --- |
| DIST-2 | Fa0/6 (ACC-3) | Designated | FWD | Pending T-05 | Pending T-05 | Pending |
| DIST-2 | Po4 (ACC-4) | Designated | FWD | Pending T-05 | Pending T-05 | Pending |
| ACC-3 | Fa0/3 (DIST-2) | Root | FWD | Pending T-05 | Pending T-05 | Pending |
| ACC-3 | Po3 (DIST-1) | Designated | FWD | Pending T-05 | Pending T-05 | Pending |
| ACC-4 | Po4 (DIST-2) | Root | FWD | Pending T-05 | Pending T-05 | Pending |
| ACC-4 | Fa0/1 (DIST-1) | Designated | FWD | Pending T-05 | Pending T-05 | Pending |
| DIST-1 | Po3 (ACC-3) | Root | FWD | Pending T-05 | Pending T-05 | Pending |
| DIST-1 | Fa0/8 (ACC-4) | Alternate | **BLK** | Pending T-05 | Pending T-05 | Pending |

Why: DIST-1's two paths tie at 31 (Po3 at 12 + 19 through ACC-3, or 19 + Po4 at 12 through ACC-4). ACC-3 wins on lower MAC (0005 \< 00D0). On the ACC-4 link, ACC-4 (12) is closer to the root than DIST-1 (31), so DIST-1 Fa0/8 blocks.

### VLANs 99 and 999: root DIST-1 (all four access switches)

| Switch | Port (toward) | Predicted role | Predicted state | Observed role | Observed state | Match? |
| --- | --- | --- | --- | --- | --- | --- |
| DIST-1 | Fa0/4, Fa0/5, Fa0/8, Po3 (all access) | Designated | FWD | Pending T-05 | Pending T-05 | Pending |
| ACC-1 | Fa0/1 (DIST-1) | Root | FWD | Pending T-05 | Pending T-05 | Pending |
| ACC-1 | Fa0/2 (DIST-2) | Designated | FWD | Pending T-05 | Pending T-05 | Pending |
| ACC-2 | Fa0/1 (DIST-1) | Root | FWD | Pending T-05 | Pending T-05 | Pending |
| ACC-2 | Fa0/2 (DIST-2) | Designated | FWD | Pending T-05 | Pending T-05 | Pending |
| ACC-3 | Po3 (DIST-1) | Root | FWD | Pending T-05 | Pending T-05 | Pending |
| ACC-3 | Fa0/3 (DIST-2) | Designated | FWD | Pending T-05 | Pending T-05 | Pending |
| ACC-4 | Fa0/1 (DIST-1) | Root | FWD | Pending T-05 | Pending T-05 | Pending |
| ACC-4 | Po4 (DIST-2) | Designated | FWD | Pending T-05 | Pending T-05 | Pending |
| DIST-2 | Fa0/6 (ACC-3) | Root | FWD | Pending T-05 | Pending T-05 | Pending |
| DIST-2 | Fa0/4, Fa0/5, Po4 | Alternate | **BLK** | Pending T-05 | Pending T-05 | Pending |

Why: DIST-2's four paths cost 38 (ACC-1), 38 (ACC-2), 31 (ACC-3) and 31 (ACC-4). ACC-3 and ACC-4 tie at 31, and ACC-3 wins on its lower MAC. Every access switch reaches DIST-1 at a cost of 19 or less (ACC-4 uses its direct Fa0/1, not Po4), which is lower than DIST-2's cost of 31. Therefore, DIST-2's other three ports (Fa0/4, Fa0/5 and Po4) are alternate and blocking.

## Sprint 3 verification checklist (T-05)

The Test and QA Lead should replace each **Pending T-05** entry with the actual role, state and match result from the post-build `show spanning-tree` output.

Evidence to capture:

- `show spanning-tree vlan 10`
- `show spanning-tree vlan 20`
- `show spanning-tree vlan 30`
- `show spanning-tree vlan 40`
- `show spanning-tree vlan 99`
- `show spanning-tree vlan 999`

Capture output from all six switches and retain the files with the T-05 evidence. Confirm the actual port-channel names and costs (`show etherchannel summary` and `show spanning-tree`) before comparing observations with these predictions.