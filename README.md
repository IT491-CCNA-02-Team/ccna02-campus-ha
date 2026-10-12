# CCNA-02: High-Availability Campus Network

NJIT Capstone, Fall 2026, Cisco Track. We're building a campus network in Packet Tracer where every backup link is planned on purpose, and proving it recovers on its own when something breaks.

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
| `configs/` | A text copy of each switch's settings |
| `diagrams/` | Pictures of the network |
| `evidence/` | Screenshots proving each test passed |

## Rules
1. **Pull before you start, push when you finish.**
2. **One person edits the .pkt at a time.** Post in Discord when you start and when you're done. Packet Tracer files can't be merged.
3. **Work on your own branch,** then open a pull request. Once it's reviewed, it goes into `main`.
4. **Commit at the end of every session,** so a mistake costs a rollback, not a rebuild.
5. **If you change a setting in the .pkt, update `design/root-hsrp-table.md` too.** That table is our source of truth.
6. **Commit messages:** `[area] what you did`, e.g. `[stp] set root priorities on DIST-1`
