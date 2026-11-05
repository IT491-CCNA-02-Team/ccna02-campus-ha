Appendix F Test Plan — Definition of Done

Signed off by the Test & QA Lead. A test that can't pass is documented as a known limitation with root-cause analysis (an honest, analysed failure scores higher than a hidden one).

ID	Test	Feature owner	Run by	Status	Evidence	Notes
T-01	VLANs and trunks on every switch	EtherChannel lead	QA	☐	evidence/T-01	
T-02	Root bridge identity per VLAN vs. design	PM	QA	☐	evidence/T-02	
T-03	Observed vs. predicted blocked ports	PM	QA	☐	evidence/T-03	
T-04	All EtherChannel bundles formed	EtherChannel lead	QA	☑ Pass	evidence/T-04_DIST-1_qa-etherchannel-summary.txt, evidence/T-04_DIST-2_qa-etherchannel-summary.txt, evidence/T-04_ACC-3_qa-etherchannel-summary.txt, evidence/T-04_ACC-4_qa-etherchannel-summary.txt	All bundles formed; Po1 (RU), Po3 (SU), Po4 (SU); all member ports bundled (P).
T-05	STP sees each bundle as one link	EtherChannel lead	QA	☑ Pass	evidence/T-05_DIST-1_qa-spanning-tree-bundled.txt, evidence/T-05_DIST-2_qa-spanning-tree-bundled.txt, evidence/T-05_ACC-1_qa-spanning-tree-bundled.txt, evidence/T-05_ACC-2_qa-spanning-tree-bundled.txt, evidence/T-05_ACC-3_qa-spanning-tree-bundled.txt, evidence/T-05_ACC-4_qa-spanning-tree-bundled.txt	All six switches verified. Po13 and Po24 appear as single logical STP entries. Root bridges, port roles and states match Adam's Sprint 3 bundled-topology predictions across VLANs 10, 20, 30, 40, 99 and 999. No mismatches reported.
T-06	Deliberate EtherChannel mismatch diagnosed	EtherChannel lead	EtherChannel lead	☐	evidence/T-06	
T-07	HSRP active/standby per VLAN	FHR lead	QA	☐	evidence/T-07	
T-08	Traffic path: misaligned vs. aligned	FHR lead	FHR lead	☐	evidence/T-08	
T-09	HSRP active failure + preemptive restore	FHR lead	QA	☐	evidence/T-09	
T-10	Tracked uplink failure	FHR lead	QA	☐	evidence/T-10	
T-11	Each access uplink failed in turn	PM	QA	☐	evidence/T-11	
T-12	EtherChannel member failure	EtherChannel lead	QA	☐	evidence/T-12	
T-13	BPDU Guard trigger + recovery	Docs lead	QA	☐	evidence/T-13	
T-14	Root Guard trigger	Docs lead	QA	☐	evidence/T-14	
T-15	Full convergence matrix, 3 runs each	QA lead	QA	☐	docs/testing/convergence-matrix.md