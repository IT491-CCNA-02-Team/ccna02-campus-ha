# Blocked-Port Predictions (Week 2) — predict BEFORE building

For each VLAN, predict the role/state of every access-switch uplink bundle.
After Week 4, fill in observed values. Any mismatch needs a root-cause explanation (test T-03).

| VLAN | Switch | Port | To | Predicted role | Predicted state | Observed role | Observed state | Match? |
|---|---|---|---|---|---|---|---|---|
| 10 | ACC-1 | Po11 | DIST-1 | | | | | |
| 10 | ACC-1 | Po21 | DIST-2 | | | | | |
| 10 | ACC-2 | Po12 | DIST-1 | | | | | |
| 10 | ACC-2 | Po22 | DIST-2 | | | | | |
| 10 | ACC-3 | Po13 | DIST-1 | | | | | |
| 10 | ACC-3 | Po23 | DIST-2 | | | | | |
| 10 | ACC-4 | Po14 | DIST-1 | | | | | |
| 10 | ACC-4 | Po24 | DIST-2 | | | | | |
| 20 | ACC-1 | Po11 | DIST-1 | | | | | |
| 20 | ACC-1 | Po21 | DIST-2 | | | | | |
| 20 | ACC-2 | Po12 | DIST-1 | | | | | |
| 20 | ACC-2 | Po22 | DIST-2 | | | | | |
| 20 | ACC-3 | Po13 | DIST-1 | | | | | |
| 20 | ACC-3 | Po23 | DIST-2 | | | | | |
| 20 | ACC-4 | Po14 | DIST-1 | | | | | |
| 20 | ACC-4 | Po24 | DIST-2 | | | | | |
| 30 | ACC-1 | Po11 | DIST-1 | | | | | |
| 30 | ACC-1 | Po21 | DIST-2 | | | | | |
| 30 | ACC-2 | Po12 | DIST-1 | | | | | |
| 30 | ACC-2 | Po22 | DIST-2 | | | | | |
| 30 | ACC-3 | Po13 | DIST-1 | | | | | |
| 30 | ACC-3 | Po23 | DIST-2 | | | | | |
| 30 | ACC-4 | Po14 | DIST-1 | | | | | |
| 30 | ACC-4 | Po24 | DIST-2 | | | | | |
| 40 | ACC-1 | Po11 | DIST-1 | | | | | |
| 40 | ACC-1 | Po21 | DIST-2 | | | | | |
| 40 | ACC-2 | Po12 | DIST-1 | | | | | |
| 40 | ACC-2 | Po22 | DIST-2 | | | | | |
| 40 | ACC-3 | Po13 | DIST-1 | | | | | |
| 40 | ACC-3 | Po23 | DIST-2 | | | | | |
| 40 | ACC-4 | Po14 | DIST-1 | | | | | |
| 40 | ACC-4 | Po24 | DIST-2 | | | | | |
| 99 | ACC-1 | Po11 | DIST-1 | | | | | |
| 99 | ACC-1 | Po21 | DIST-2 | | | | | |
| 99 | ACC-2 | Po12 | DIST-1 | | | | | |
| 99 | ACC-2 | Po22 | DIST-2 | | | | | |
| 99 | ACC-3 | Po13 | DIST-1 | | | | | |
| 99 | ACC-3 | Po23 | DIST-2 | | | | | |
| 99 | ACC-4 | Po14 | DIST-1 | | | | | |
| 99 | ACC-4 | Po24 | DIST-2 | | | | | |
