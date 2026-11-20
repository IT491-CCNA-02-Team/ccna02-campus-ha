# Appendix F Test Plan: Definition of Done

Signed off by the Test & QA Lead. A test that can't pass is documented as a known limitation
with root-cause analysis (an honest, analysed failure scores higher than a hidden one).

| ID | Test | Feature owner | Run by | Status | Evidence | Notes |
|---|---|---|---|---|---|---|
| T-01 | VLANs and trunks on every switch | EtherChannel lead | QA | Pass (Nov 20) | `evidence/T-01_<switch>_qa-vlans-trunks.txt` (all six) | VLANs 10, 20, 30, 40, 99, 999 active on all six switches; native VLAN 999 and allowed VLAN lists match `design/root-hsrp-table.md`; ACC-3 and ACC-4 uplinks show as Po3 and Po4 |
| T-02 | Root bridge identity per VLAN vs. design | PM | QA | Pass (Nov 20) | `evidence/T-02_<switch>_qa-root-summary.txt` (DIST-1, DIST-2) | DIST-1 is root for FACULTY (10), ADMIN (30), MGMT (99), NATIVE-UNUSED (999); DIST-2 is root for STUDENT-LAB (20), LIBRARY (40) |
| T-03 | Observed vs. predicted blocked ports | PM | QA | Pass (Sprint 2, verified by evidence review) | `evidence/T-02-03_<switch>_spanning-tree.txt` (all six) | Verified all six Sprint 2 captures against `design/blocked-port-predictions.md`; all roots, port roles, and blocked ports match (including post-fix VLAN 99 on ACC-4 Fa0/3 / DIST-2 Fa0/8) |
| T-04 | All EtherChannel bundles formed | EtherChannel lead | QA | Pass (Nov 5) | `evidence/T-04_<switch>_qa-etherchannel-summary.txt` (DIST-1, DIST-2, ACC-3, ACC-4) | Po1 (RU), Po3 (SU), Po4 (SU), every member (P) |
| T-05 | STP sees each bundle as one link | EtherChannel lead | QA | Pass (Nov 5) | `evidence/T-05_<switch>_qa-spanning-tree-bundled.txt` (all six) | Po3 and Po4 appear as single STP ports (cost 12). Every role matches the Sprint 3 bundled predictions in design/blocked-port-predictions.md |
| T-06 | Deliberate EtherChannel mismatch diagnosed | EtherChannel lead | EtherChannel lead | Open | `evidence/T-06_*` | |
| T-07 | HSRP active/standby per VLAN | FHR lead | QA | Pass (Nov 20) | `evidence/T-07_<switch>_qa-standby-brief.txt` (DIST-1, DIST-2) | Active matches the STP root on all five VLANs: DIST-1 Active for 10, 30, 99 and DIST-2 Active for 20, 40, each with the other as Standby. Preempt (P) set on every group; observed priorities 105 (Active) / 100 (Standby); virtual IPs 172.16.<VLAN>.1 agree on both switches |
| T-08 | Traffic path: misaligned vs. aligned | FHR lead | FHR lead | Open | `evidence/T-08_*` | |
| T-09 | HSRP active failure + preemptive restore | FHR lead | QA | Open | `evidence/T-09_*` | |
| T-10 | Tracked uplink failure | FHR lead | QA | Open | `evidence/T-10_*` | |
| T-11 | Each access uplink failed in turn | PM | QA | Open | `evidence/T-11_*` | |
| T-12 | EtherChannel member failure | EtherChannel lead | QA | Open | `evidence/T-12_*` | |
| T-13 | BPDU Guard trigger + recovery | Docs lead | QA | Open | `evidence/T-13_*` | |
| T-14 | Root Guard trigger | Docs lead | QA | Open | `evidence/T-14_*` | |
| T-15 | Full convergence matrix, 3 runs each | QA lead | QA | Open | `design/convergence-matrix.md` | |

Evidence files are in `evidence/`, named `T-xx_<device>_<what>`. Files with `qa-` in the name are the Test and QA Lead's independent captures.