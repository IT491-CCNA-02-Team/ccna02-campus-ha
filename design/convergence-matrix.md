# Convergence Test Matrix (T-15)

All figures are Packet Tracer simulation timings. Report the range, not the best case.

## Test method

1. Open the current main .pkt from GitHub, not an older personal copy (older copies are missing the static routes and fail the C-10, C-13, and C-14 targets). Switch to Realtime mode and wait until every link light is green.
2. On the test PC, open Desktop > Command Prompt and run `ping -t <target>` using the row's Ping target.
3. Let 5 replies through. One or two timeouts at the very start are ARP warm-up; do not count them.
4. Fail the element in the Failed element column. For an interface, use `shutdown` on the listed interface. For a whole switch (C-11, C-12, C-13), the 3560 in Packet Tracer has no power button, so use `enable` then `reload` on that switch. If asked to save, answer `no` (the startup-config is already correct), then press Enter to confirm. The switch drops all links, reboots, and comes back on its own; this reboot is the restore for C-13. The Fast Forward Time button speeds up the boot. After boot, HSRP shows "Speak" for about 10 seconds before settling; that is normal.
5. Count the "Request timed out" lines until replies resume. That count is the lost pings for the run.
6. Restore the element (`no shutdown`, or wait for the reloaded switch to finish booting). For C-13 and C-14, count the restore lost pings separately from the failover lost pings.
7. Wait until replies are steady and all link lights are green, then repeat. Do 3 runs per row.
8. Record lost pings per run in your own evidence file. Only Joshua fills in the Run, Range, and Matches? columns below.

All figures are Packet Tracer simulation results. Port-channel cost is 12 and FastEthernet cost is 19. "Cost" in the predictions is the switch's root path cost.

## Matrix

| ID | Scenario | Failed element | Test | Test PC (PT name) | Ping target | Predicted recovery path | Run 1 | Run 2 | Run 3 | Range | Matches? |
|---|---|---|---|---|---|---|---|---|---|---|---|
| C-01 | Uplink failure | ACC-1 Fa0/1 (to DIST-1) | T-11 | PC1 (VLAN 10) | 172.16.10.1 | VLAN 10: ACC-1 root port moves from Fa0/1 to Fa0/2. Path ACC-1 Fa0/2 to DIST-2 Fa0/4, DIST-2 Fa0/5 to ACC-2 Fa0/2, ACC-2 Fa0/1 to DIST-1 Fa0/5. Cost 19 to 57. DIST-2 Fa0/4 goes from blocked to forwarding. VLANs 99 and 999: ACC-1 root port moves to Fa0/2. Path ACC-1 Fa0/2 to DIST-2 Fa0/4, DIST-2 Fa0/6 to ACC-3 Fa0/3, ACC-3 Po3 to DIST-1 Po3. Cost 19 to 50. DIST-2 Fa0/4 goes from blocked to forwarding. VLAN 20: no change. | | | | | |
| C-02 | Uplink failure | ACC-1 Fa0/2 (to DIST-2) | T-11 | PC3 (VLAN 20) | 172.16.20.1 | VLAN 20: ACC-1 root port moves from Fa0/2 to Fa0/1. Path ACC-1 Fa0/1 to DIST-1 Fa0/4, DIST-1 Fa0/8 to ACC-4 Fa0/1, ACC-4 Po4 to DIST-2 Po4. Cost 19 to 50. DIST-1 Fa0/4 goes from blocked to forwarding. VLANs 10, 99, 999: no change (link was already blocked at DIST-2 Fa0/4). | | | | | |
| C-03 | Uplink failure | ACC-2 Fa0/1 (to DIST-1) | T-11 | PC5 (VLAN 30) | 172.16.30.1 | VLAN 30: ACC-2 root port moves from Fa0/1 to Fa0/2. Path ACC-2 Fa0/2 to DIST-2 Fa0/5, DIST-2 Fa0/6 to ACC-3 Fa0/3, ACC-3 Po3 to DIST-1 Po3. Cost 19 to 50. DIST-2 Fa0/5 goes from blocked to forwarding. VLANs 99 and 999: same path and cost as VLAN 30. VLAN 10: ACC-2 root port moves to Fa0/2 and DIST-2 root port moves from Fa0/5 to Fa0/4. Path ACC-2 Fa0/2 to DIST-2 Fa0/5, DIST-2 Fa0/4 to ACC-1 Fa0/2, ACC-1 Fa0/1 to DIST-1 Fa0/4. Cost 19 to 57. DIST-2 Fa0/4 goes from blocked to forwarding. | | | | | |
| C-04 | Uplink failure | ACC-2 Fa0/2 (to DIST-2) | T-11 | PC4 (VLAN 10) | 172.16.10.3 (DIST-2 VLAN 10 address) | ACC-2 not affected: its root port stays Fa0/1 for all VLANs, so users pinging 172.16.10.1 should see no loss. Target is DIST-2's own address so the test crosses the path that changes. VLAN 10: DIST-2 root port moves from Fa0/5 to Fa0/4. Path DIST-2 Fa0/4 to ACC-1 Fa0/2, ACC-1 Fa0/1 to DIST-1 Fa0/4. DIST-2 cost stays 38. DIST-2 Fa0/4 goes from blocked to forwarding. VLANs 30, 99, 999: no change (link was already blocked at DIST-2 Fa0/5). | | | | | |
| C-05 | Uplink failure | ACC-3 Po3 (Fa0/1-2, to DIST-1) | T-11 | PC6 (VLAN 30) | 172.16.30.1 | VLAN 30: ACC-3 root port moves from Po3 to Fa0/3