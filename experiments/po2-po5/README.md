# Extension: extra LACP bundles Po2 and Po5

**Status: optional extension beyond the signed scope.** The scope is fully met by the final network, `High-Availability Campus.pkt` in the repo root (the Nov 24 tested build). Po2 and Po5 were built afterward to explore how the design grows, and this folder keeps that work, its test results and what we learned as input for the next phase.

## What changed

Prabhjot added two Layer 2 LACP bundles on Nov 30, 2026:

| Bundle | Ends | Members |
|---|---|---|
| Po2 | DIST-2 to ACC-1 | DIST-2 Fa0/4 + Fa0/9, ACC-1 Fa0/2-3 |
| Po5 | DIST-1 to ACC-2 | DIST-1 Fa0/5 + Fa0/9, ACC-2 Fa0/1 + Fa0/3 |

The scope requires LACP, PAgP and Layer 3 bundles to each appear somewhere. The final design already has all three (Po3, Po4, Po1), so Po2 and Po5 were optional.

## Why it stays an extension for now

- It changes the spanning tree, so about 42 test runs in the final matrix would need redoing.
- Results compared with the final build:

| Scenario | Final build | Po2/Po5 build |
|---|---|---|
| C-01 ACC-1 Fa0/1 | 0, 1, 1 | 6, 5, 6 |
| C-06 ACC-3 Fa0/3 | 6, 6, 6 (Dec 4 rerun) | 6, 6, 6 |
| C-08 ACC-4 Po4 | 6, 6, 6 (Dec 4 rerun) | 6, 6, 6 |
| C-04, C-05, C-07, C-09, C-15, C-16 | see main matrix | 0 to 1 |
| C-11, C-12 whole switch down | 8 | 8, 8, 8 and 8, 8, 9 |

C-01 is the clear difference: the same PC lost 0 to 1 pings on the final build and 5 to 6 with Po2/Po5. Once C-06 and C-08 were rerun on the final build from the correct PCs (Dec 4), they lost the same 6 as here, so the extra bundles did not slow those two.

- It exposed a Packet Tracer behavior we call **stale root path cost**: when one member of a bundle fails, the access switch raises its cost to 19, but the distribution switch on the far side keeps its old cost and root port. Seen on Po3 (C-09), Po2 (C-15) and Po5 (C-16). See `predictions-po2-po5.md`.

The cause of the slower C-01 recovery is not confirmed. Stale root path cost also appears on the final build (C-09 rerun, Dec 4), so that behavior comes from Packet Tracer, not from Po2/Po5.

## Caveat

C-05 to C-08 here used the matrix's old PC labels ("PC6 (matrix)", "PC9 (matrix)"), which after Nov 18 could point at PCs on other switches, so it is not certain which PC each run used. The final build's C-05, C-06, C-08 and C-09 were rerun from the correct PCs on Dec 4; C-05 there lost 5 to 6, so the 0 recorded here for C-05 most likely came from a PC on another switch.

## Files

| File | What it is |
|---|---|
| `High-Availability Campus (Po2-Po5).pkt` | The Po2/Po5 topology, as it was on main Dec 2 |
| `Po2-Po5-LACP-configuration.pdf` | Configuration steps (Prabhjot) |
| `predictions-po2-po5.md` | Spanning tree predictions for this topology (Adam) |
| `evidence/C-01` to `C-08` | Reruns on this topology (Prabhjot, Dec 2) |
| `evidence/C-09`, `C-15`, `C-16` | Bundle member failures (Dec 2) |
| `evidence/C-11`, `C-12` | Whole distribution switch failures (Marco, Dec 3) |

## Future work

Adding more bundles is a reasonable next step on real hardware, where we would expect member failures and path costs to follow the IEEE 802.1w rules more closely than Packet Tracer does. It would need fresh predictions and a full matrix rerun, which is exactly what this extension showed.
