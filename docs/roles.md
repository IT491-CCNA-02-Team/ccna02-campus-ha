# Team Roles (5 members)

Roles describe **accountability, not exclusive ownership.** Everyone configures devices, everyone
commits, and everyone must be able to explain any part of the build at the final presentation
(the panel asks individuals at random).

| Role | Owns | Key tests |
|---|---|---|
| **PM & Spanning Tree Owner** — Adam | Per-VLAN root placement and priorities; Week 2 blocked-port prediction; sponsor relationship and design review; master .pkt integration; weekly meeting; PM progress reports | T-02, T-03 |
| **EtherChannel & Trunking Lead** | LACP, PAgP and Layer 3 bundles; trunks, native VLAN 999, allowed-VLAN pruning; deliberate misconfiguration exercise; parameter-consistency checklist | T-01, T-04, T-05, T-06 |
| **First-Hop Redundancy Lead** | HSRP priority, preemption, interface tracking for every VLAN; misaligned vs. aligned traffic path evidence | T-07, T-08 |
| **Access Protection & Documentation Lead** | PortFast, BPDU Guard, Root Guard and their trigger tests; err-disabled recovery procedure; physical + per-VLAN logical diagrams; lead author of final report; exported configs | T-13, T-14 |
| **Test & QA Lead** | Runs and signs off the Appendix F test plan; convergence matrix (3 runs per scenario); evidence archive; QA/data analysis for midterm, final paper and final presentation | T-09 to T-12, T-15 |

## Cross-training (Week 5, mandatory)
Each member diagnoses a fault introduced by another member. Rotation is set by the PM.
