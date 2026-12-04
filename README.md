# CCNA-02: High-Availability Campus Network

NJIT Capstone, Fall 2026, Cisco Track. We built a campus network in Packet Tracer where every backup link is planned on purpose, and proved it recovers on its own when something breaks.

Sponsor: Richard Thompson · PM: Adam Soto

## Team
| Name | Role | GitHub |
|---|---|---|
| Adam Soto | Project Manager & Spanning Tree | Adam-H-Soto |
| Prabhjot Singh | EtherChannel & Trunking | ps2253 |
| Marco Chanalata | First-Hop Redundancy (HSRP) | marcochanalata |
| Kevin Patel | Access Protection & Documentation | KevinPatel483 |
| Joshua Ciffer | Test & QA | joshua-ciffer |

## What's where
| Location | What goes here |
|---|---|
| `High-Availability Campus.pkt` | The network itself |
| `design/` | Our plans: root table, predictions, port map, naming, test plan |
| `configs/` | A text copy of each switch's and the router's settings, annotated |
| `diagrams/` | Pictures of the network |
| `evidence/` | CLI captures and screenshots proving each test passed |
| `image.png` | Our first topology screenshot (Oct 8), kept as a record of where the build started. It predates the bundles and uses the old device names |
| `experiments/` | Extensions beyond the signed scope. `po2-po5/`: two extra LACP bundles, built and tested as a next step for the design |

## Rules
1. **Pull before you start, push when you finish.**
2. **One person edits the .pkt at a time.** Post in Discord when you start and when you're done. Packet Tracer files can't be merged.
3. **Work on your own branch,** then open a pull request. Once it's reviewed, it goes into `main`.
4. **Commit at the end of every session,** so a mistake costs a rollback, not a rebuild.
5. **If you change a setting in the .pkt, update `design/root-hsrp-table.md` too.** That table is our source of truth.
6. **Commit messages:** `[area] what you did`, e.g. `[stp] set root priorities on DIST-1`

## Port-channel numbering change (Sprint 3)

During the Sprint 3 EtherChannel build, we found that the Packet Tracer 2960 access switches only accept channel-group numbers 1 to 6. The two Layer 2 bundles were renumbered. The links, member ports, and settings did not change, only the number.

| Before Sprint 3 build | From Sprint 3 build onward | Link | Member ports |
|---|---|---|---|
| Po1 | Po1 (unchanged) | DIST-1 to DIST-2, Layer 3 | Fa0/1-2 on both |
| Po13 | Po3 | DIST-1 to ACC-3, LACP | DIST-1 Fa0/6-7, ACC-3 Fa0/1-2 |
| Po24 | Po4 | DIST-2 to ACC-4, PAgP | DIST-2 Fa0/7-8, ACC-4 Fa0/2-3 |

Documents written before the build (Sprint 1 to 3 design notes, blocked-port predictions, Sprint 2 evidence) keep the original names as a historical record. Use this table to match them. The design files (root-hsrp-table.md, port-map.md, naming-convention.md, EtherChannel-Checklist.md, convergence-matrix.md) and all evidence from the Sprint 3 build onward use Po3 and Po4.

## Device names (Dec 4)

On Dec 4 the devices in the .pkt were renamed to match `design/naming-convention.md`, and interface descriptions were added. Only names and descriptions changed, plus removing an empty, unused `router rip` line from R-EDGE (routing protocols are out of scope); no setting that affects spanning tree, EtherChannel, HSRP or DHCP changed. Evidence from before Dec 4 uses the old names. Use this table to match them.

| Old name | New name | Where |
|---|---|---|
| Distribution SW1, Distribution SW2 | DIST-1, DIST-2 | |
| Access SW1 to Access SW4 | ACC-1 to ACC-4 | |
| Upstream router | R-EDGE | |
| Rogue switch | ROGUE-SW | test device |
| Server-1, Server-2 | SRV-01, SRV-02 | ACC-1 Fa0/10, ACC-4 Fa0/10 |
| PC1, PC2, PC3 | PC-V10-01, PC-V10-02, PC-V20-01 | ACC-1 Fa0/11-13 |
| PC4, PC5, PC6 | PC-V10-03, PC-V30-01, PC-V30-02 | ACC-2 Fa0/11-13 |
| PC7, PC8, PC9 | PC-V30-03, PC-V40-01, PC-V40-02 | ACC-3 Fa0/11-13 |
| PC10, PC11, PC12 | PC-V20-02, PC-V20-03, PC-V40-03 | ACC-4 Fa0/11-13 |

The PC labels above are the ones used from about Nov 18 onward. Before that the file used different labels (for example PC6 was on ACC-3), which is why four convergence rows were rerun on Dec 4. See `design/convergence-matrix.md`.

