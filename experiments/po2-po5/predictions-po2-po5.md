# Predictions: Po2/Po5 topology (Dec 2 rerun)

Predicted before testing, Dec 2, 2026. Adds Po2 (DIST-2 Fa0/4 + Fa0/9 to ACC-1 Fa0/2-3, LACP) and Po5 (DIST-1 Fa0/5 + Fa0/9 to ACC-2 Fa0/1 + Fa0/3, LACP) to the topology tested through Nov 24. Everything else (priorities, HSRP, Po1, Po3, Po4) is unchanged.

Same method and rules as design/blocked-port-predictions.md: port-channel cost 12, FastEthernet cost 19, a bundle with one member down costs 19. Ties go to the lowest sender bridge ID (ACC-3 < ACC-2 < ACC-1 < ACC-4). Device names are the convention names, with the matrix's original (Nov 13) PC label in parentheses; see the root README for how labels changed.

## Baseline (T-03, T-05)

| VLAN | Root | Root ports | Blocked | Change from Nov 24 |
|---|---|---|---|---|
| 10 | DIST-1 | ACC-1 Fa0/1 (19), ACC-2 Po5 (12), DIST-2 Fa0/5 via ACC-2 (31) | DIST-2 Po2 | Same link blocks, now as Po2 instead of Fa0/4. DIST-2 cost 38 to 31 |
| 20 | DIST-2 | ACC-1 Po2 (12), ACC-4 Po4 (12), DIST-1 Fa0/4 via ACC-1 (31) | DIST-1 Fa0/8 | DIST-1 root port moves from Fa0/8 to Fa0/4: new tie at 31, ACC-1 beats ACC-4 |
| 30 | DIST-1 | ACC-2 Po5 (12), ACC-3 Po3 (12), DIST-2 Fa0/6 via ACC-3 (31) | DIST-2 Fa0/5 | Tie at 31 now, ACC-3 wins, so no change |
| 40 | DIST-2 | ACC-3 Fa0/3 (19), ACC-4 Po4 (12), DIST-1 Po3 via ACC-3 (31) | DIST-1 Fa0/8 | None (ACC-1 and ACC-2 don't carry VLAN 40) |
| 99 / 999 | DIST-1 | ACC-1 Fa0/1, ACC-2 Po5, ACC-3 Po3, ACC-4 Fa0/1, DIST-2 Fa0/6 via ACC-3 (31) | DIST-2 Fa0/5, Po2, Po4 | Four-way tie at 31, ACC-3 wins. Po2 replaces Fa0/4 |

Already confirmed by Prabhjot's Po2/Po5 PDF: DIST-1 forwards VLAN 20 on Fa0/4 and only 99 and 999 on Fa0/8; DIST-2 forwards only VLAN 20 on Po2 and only VLAN 10 on Fa0/5.

## Failure scenarios

| ID | Failed element | Test PC | Ping target | Predicted recovery path |
|---|---|---|---|---|
| C-01 | ACC-1 Fa0/1 (to DIST-1) | PC-V10-01 (PC1) | 172.16.10.1 | VLAN 10: ACC-1 root port moves to Po2. Path ACC-1 Po2 to DIST-2, DIST-2 Fa0/5 to ACC-2 Fa0/2, ACC-2 Po5 to DIST-1. Cost 19 to 43. DIST-2 Po2 goes from blocked to forwarding. VLANs 99/999: same path, cost 43. VLAN 20: DIST-1 root port moves from Fa0/4 to Fa0/8 (cost stays 31), Fa0/8 unblocks. Expect 0 to 2 lost |
| C-02 | ACC-1 Po2 (whole bundle, to DIST-2) | PC-V20-01 (PC3) | 172.16.20.1 | VLAN 20: ACC-1 root port moves from Po2 to Fa0/1. Path ACC-1 Fa0/1 to DIST-1 Fa0/4, DIST-1 Fa0/8 to ACC-4 Fa0/1, ACC-4 Po4 to DIST-2. Cost 12 to 50. DIST-1 root port moves from Fa0/4 to Fa0/8, which unblocks. VLANs 10, 99, 999: no change (Po2 was already blocked). Expect 0 to 2 lost |
| C-03 | ACC-2 Po5 (whole bundle, to DIST-1) | PC-V30-01 (PC5) | 172.16.30.1 | VLAN 30: ACC-2 root port moves from Po5 to Fa0/2. Path ACC-2 Fa0/2 to DIST-2 Fa0/5, DIST-2 Fa0/6 to ACC-3 Fa0/3, ACC-3 Po3 to DIST-1. Cost 12 to 50. DIST-2 Fa0/5 unblocks. VLANs 99/999: same path. VLAN 10: ACC-2 root port moves to Fa0/2 (cost 50) and DIST-2 root port moves from Fa0/5 to Po2 (31). DIST-2 Po2 unblocks. Expect 0 to 2 lost |
| C-04 | ACC-2 Fa0/2 (to DIST-2) | PC-V10-03 (PC4) | 172.16.10.3 (DIST-2 VLAN 10 address) | ACC-2 not affected (root port stays Po5). VLAN 10: DIST-2 root port moves from Fa0/5 to Po2, cost stays 31. Path DIST-2 Po2 to ACC-1, ACC-1 Fa0/1 to DIST-1. DIST-2 Po2 unblocks. VLANs 30, 99, 999: no root port change (Fa0/5 was already blocked). Expect 0 to 2 lost |
| C-05 | ACC-3 Po3 (whole bundle, to DIST-1) | PC-V30-03 (PC6) | 172.16.30.1 | VLAN 30: ACC-3 root port moves from Po3 to Fa0/3. Path ACC-3 Fa0/3 to DIST-2 Fa0/6, DIST-2 Fa0/5 to ACC-2 Fa0/2, ACC-2 Po5 to DIST-1. Cost 12 to 50. DIST-2 root port moves from Fa0/6 to Fa0/5 (cost stays 31), Fa0/5 unblocks. VLANs 99/999: same. VLAN 40: DIST-1 root port moves from Po3 to Fa0/8 (31), Fa0/8 unblocks. Expect 0 to 2 lost |
| C-06 | ACC-3 Fa0/3 (to DIST-2) | PC-V40-01 (PC7) | 172.16.40.1 | VLAN 40: ACC-3 root port moves from Fa0/3 to Po3. Path ACC-3 Po3 to DIST-1, DIST-1 Fa0/8 to ACC-4 Fa0/1, ACC-4 Po4 to DIST-2. Cost 19 to 43. DIST-1 root port moves from Po3 to Fa0/8, which unblocks. VLANs 30, 99, 999: DIST-2 root port moves from Fa0/6 to Fa0/5 (cost stays 31), Fa0/5 unblocks. Expect 0 to 2 lost |
| C-07 | ACC-4 Fa0/1 (to DIST-1) | PC-V20-02 (PC9) | 172.16.20.2 (DIST-1 VLAN 20 address) | VLAN 20: no root port change. DIST-1 now reaches VLAN 20 through Fa0/4 (via ACC-1), not Fa0/8, so this test should lose 0 pings. VLANs 99/999: ACC-4 root port moves from Fa0/1 to Po4, cost 19 to 43, DIST-2 Po4 unblocks. Expect 0 lost |
| C-08 | ACC-4 Po4 (whole bundle, to DIST-2) | PC-V20-02 (PC9) | 172.16.20.1 | VLAN 20: ACC-4 root port moves from Po4 to Fa0/1. Path ACC-4 Fa0/1 to DIST-1 Fa0/8, DIST-1 Fa0/4 to ACC-1 Fa0/1, ACC-1 Po2 to DIST-2. Cost 12 to 50. DIST-1 Fa0/8 unblocks. VLAN 40: ACC-4 root port moves to Fa0/1, path ACC-4 Fa0/1 to DIST-1 Fa0/8, DIST-1 Po3 to ACC-3, ACC-3 Fa0/3 to DIST-2, cost 50. VLANs 99/999: no root port change. Expect 0 to 2 lost |
| C-09 | DIST-1 Fa0/6 (one member of Po3) | PC-V30-03 (PC6) | 172.16.30.1 | Po3 stays up on Fa0/7, cost 12 to 19. VLAN 40: DIST-1 root port moves from Po3 to Fa0/8 (31), Po3 blocks for VLAN 40 (same as Nov 24). New with Po5: VLANs 30, 99, 999: DIST-2 root port moves from Fa0/6 to Fa0/5 (via ACC-2, 31 beats 38 via ACC-3), Fa0/6 blocks. ACC-3 keeps Po3 as root port (cost 19). On Nov 24, Packet Tracer did not move a similar DIST-2 root port when theory said it would, so record what `show spanning-tree vlan 30` on DIST-2 actually shows. Expect 0 lost |
| C-10 | DIST-1 Fa0/1 (one member of Po1) | PC-V10-01 (PC1) | 172.16.254.2 | Unchanged from Nov 24: Layer 3, no spanning tree change. No rerun needed |
| C-11 | All of DIST-1 | PC-V10-01 (PC1) | 172.16.10.1 | DIST-2 becomes root for 10, 30, 99, 999 and HSRP active for 10, 30, 99. Access root ports: ACC-1 Po2, ACC-2 Fa0/2, ACC-3 Fa0/3, ACC-4 Po4. VLANs 20 and 40 not affected. Expect about 8 lost (HSRP hold timer), as on Nov 24 |
| C-12 | All of DIST-2 | PC-V20-02 (PC9) | 172.16.20.1 | DIST-1 becomes root for 20 and 40 and HSRP active for 20 and 40. Access root ports: ACC-1 Fa0/1, ACC-2 Po5, ACC-3 Po3, ACC-4 Fa0/1. VLANs 10, 30, 99, 999 not affected. Expect about 8 lost, as on Nov 24 |
| C-13 | All of DIST-1, then restore | PC-V10-01 (PC1) | 172.16.255.6 | Failover same as C-11. Restore: DIST-1 reclaims root and preempts back to HSRP active (105 beats 100). Count failover and restore separately. Expect 3 to 4 lost on failover, about 1 on restore, as on Nov 24 |
| C-14 | DIST-1 Gi0/1 (to R-EDGE) | PC-V10-01 (PC1) | 172.16.255.6 | No spanning tree change. Tracking drops DIST-1 to 95, DIST-2 (100) becomes active for 10, 30, 99. New path to the gateway: ACC-1 Fa0/1 to DIST-1 Fa0/4, DIST-1 Po5 to ACC-2, ACC-2 Fa0/2 to DIST-2 Fa0/5. Restore preempts back. Expect 1 to 3 lost, as on Nov 24 |
| C-15 (new) | DIST-2 Fa0/9 (one member of Po2) | PC-V20-01 (PC3) | 172.16.20.2 (DIST-1 VLAN 20 address) | Po2 stays up on Fa0/4, cost 12 to 19. VLAN 20: DIST-1 root port moves from Fa0/4 to Fa0/8 (via ACC-4, 31 beats 38), Fa0/4 blocks for VLAN 20. The target crosses that change: PC3's path to DIST-1 becomes ACC-1 Po2 to DIST-2, DIST-2 Po4 to ACC-4, ACC-4 Fa0/1 to DIST-1. VLANs 10, 99, 999: no change. Expect 0 to 2 lost |
| C-16 (new) | DIST-1 Fa0/9 (one member of Po5) | PC-V10-03 (PC4) | 172.16.10.3 (DIST-2 VLAN 10 address) | Po5 stays up on Fa0/5, cost 12 to 19. VLAN 10: DIST-2 root port moves from Fa0/5 to Po2 (via ACC-1, 31 beats 38), Fa0/5 blocks for VLAN 10. The target crosses that change: PC4's path to DIST-2 becomes ACC-2 Po5 to DIST-1, DIST-1 Fa0/4 to ACC-1, ACC-1 Po2 to DIST-2. VLANs 30, 99, 999: no root port change. Expect 0 to 2 lost |

## Notes for testers

- Whole-bundle failures (C-02, C-03, C-05, C-08): `shutdown` on the port-channel interface on the access switch.
- C-10 is the only scenario not rerun. C-09 is rerun because Po5 adds a new prediction (DIST-2 VLAN 30/99).
- Expected losses are a guide from the Nov 24 results, not a pass/fail line. "Matches?" is about the recovery path.
