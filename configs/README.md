# Configs

One file per device (for example, `DIST-1.txt`) so graders can read our setup without opening Packet Tracer.

- Exported from the final Packet Tracer file (`High-Availability Campus.pkt`) on Dec 4, 2026, with `show running-config`.
- Running config equals startup config on every device.
- Lines starting with `! NOTE` are our annotations. They explain the spanning tree priorities, HSRP priority, preempt and tracking, trunk allowed lists, EtherChannel modes, DHCP relay, and the access-port guards. Because they start with `!`, each file can still be pasted into IOS.
- `ROGUE-SW` is not exported: it runs factory defaults and exists only to trigger BPDU Guard (T-13) and Root Guard (T-14).
- `DHCP-configuration.md` covers the DHCP server and relay design. `CCNA02_EtherChannel_Configuration.md` covers the bundles.
