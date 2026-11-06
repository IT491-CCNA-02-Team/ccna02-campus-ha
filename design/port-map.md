# Physical Port Map

Confirmed Oct 10, 2026 with `show cdp neighbors` on DIST-1, DIST-2, ACC-1 and ACC-2 (Prabhjot's topology file).
Switch-to-switch links are FastEthernet. Router uplinks are Gigabit.

| Link | Access side | Distribution side | Notes |
|---|---|---|---|
| ACC-1 ↔ DIST-1 | Fa0/1 | DIST-1 Fa0/4 | |
| ACC-1 ↔ DIST-2 | Fa0/2 | DIST-2 Fa0/4 | |
| ACC-2 ↔ DIST-1 | Fa0/1 | DIST-1 Fa0/5 | |
| ACC-2 ↔ DIST-2 | Fa0/2 | DIST-2 Fa0/5 | |
| ACC-3 ↔ DIST-1 (×2) | Fa0/1, Fa0/2 | DIST-1 Fa0/6, Fa0/7 | Po3 (LACP), built Sprint 3 |
| ACC-3 ↔ DIST-2 | Fa0/3 | DIST-2 Fa0/6 | |
| ACC-4 ↔ DIST-1 | Fa0/1 | DIST-1 Fa0/8 | |
| ACC-4 ↔ DIST-2 (×2) | Fa0/2, Fa0/3 | DIST-2 Fa0/7, Fa0/8 | Po4 (PAgP), built Sprint 3 |
| DIST-1 ↔ DIST-2 (×2) | - | Fa0/1–Fa0/1, Fa0/2–Fa0/2 | Po1 (Layer 3, LACP), built Sprint 3 |
| DIST-1 to router | - | DIST-1 Gi0/1 | Router Gig0/0/0, routed uplink, HSRP tracked |
| DIST-2 to router | - | DIST-2 Gi0/1 | Router Gig0/0/1, routed uplink, HSRP tracked |

Hostnames were set during the Sprint 2 base build and follow design/naming-convention.md.
