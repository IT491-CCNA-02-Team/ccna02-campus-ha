# CCNA-02 — High-Availability Campus Access Layer

NJIT YWCC Capstone · Fall 2026 · Cisco / Network Engineering Track
**Sponsor:** Richard Thompson · **Project Manager:** Adam

Rapid PVST+ engineering, EtherChannel aggregation (LACP, PAgP, Layer 3), and HSRP first-hop
redundancy, built and validated in Cisco Packet Tracer. Every redundancy decision is made
deliberately, predicted in advance, and proven by failure testing.

## Team
| Name | Role | GitHub |
|---|---|---|
| Adam | Project Manager & Spanning Tree Owner | https://github.com/Adam-H-Soto |
| Prabhjot | EtherChannel & Trunking Lead | https://github.com/ps2253 |
| | First-Hop Redundancy Lead | |
| | Access Protection & Documentation Lead | |
| | Test & QA Lead | |

Full role descriptions: [`docs/roles.md`](docs/roles.md)

## Links
- Team Google Drive (drafts, reports, slides, recordings): _paste link_
- Packet Tracer version used by all members: **_fill in at kickoff_**

## Repo layout
| Folder | What goes here | Custodian |
|---|---|---|
| `pkt/` | Master `.pkt` file — one editor at a time (see CONTRIBUTING.md) | PM |
| `configs/` | Exported running-configs, one annotated `.txt` per device | Docs lead |
| `diagrams/` | Physical diagram + one logical diagram per VLAN | Docs lead |
| `docs/design/` | Root/HSRP table (source of truth), predictions, naming convention | PM |
| `docs/testing/` | Appendix F test plan and results | QA lead |
| `evidence/T-xx/` | CLI captures for each acceptance test | QA lead |
| `docs/meeting-notes/` | Agendas, minutes, attendance log | PM |
| `reports/` | Final exported versions of reports and slides | PM |

Final deliverables (D1–D9) are listed in [`docs/deliverables.md`](docs/deliverables.md).
