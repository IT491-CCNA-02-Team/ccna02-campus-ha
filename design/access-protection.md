# SCRUM-31: Access Switch Protection

## Objective
Configure PortFast, BPDU Guard, and Root Guard on the four access switches (ACC-1, ACC-2, ACC-3, and ACC-4) in the High-Availability Campus network.

## PortFast
PortFast was enabled on the PC-facing access ports to allow connected devices to begin forwarding traffic quickly.

## BPDU Guard
BPDU Guard was enabled on the PC-facing ports to protect against unexpected switches sending BPDUs.

## BPDU Guard test port
ACC-2 FastEthernet0/20 (description TEST-BPDUGUARD, VLAN 10) has PortFast and BPDU Guard and no device attached. It is the port the rogue switch is connected to for the BPDU Guard trigger test (T-13).

## Root Guard
Root Guard was configured on FastEthernet0/24 of each access switch to prevent a downstream switch from becoming the STP root bridge.

## Switch Configuration Summary

| Switch | PortFast and BPDU Guard | Root Guard |
|---|---|---|
| ACC-1 | Fa0/10–Fa0/13 | Fa0/24 |
| ACC-2 | Fa0/11–Fa0/13, plus Fa0/20 (TEST-BPDUGUARD) | Fa0/24 |
| ACC-3 | Fa0/11–Fa0/13 | Fa0/24 |
| ACC-4 | Fa0/10–Fa0/13 | Fa0/24 |

## Verification
The configurations were verified using `show running-config` on all four access switches.

On ACC-1, `show spanning-tree` confirmed that the PC-facing ports were forwarding. Packet Tracer displayed the link type as P2p instead of P2p Edge, even though PortFast was configured.

## Configuration Backup
The running configurations were saved to startup configuration. The updated Packet Tracer project was saved locally.

The following configuration files were exported:

- ACC-1.txt
- ACC-2.txt
- ACC-3.txt
- ACC-4.txt

## Testing
BPDU Guard and Root Guard testing with the rogue switch is covered separately under SCRUM-32.

Root Guard is configured on Fa0/24 of each access switch because that port is reserved for a downstream switch; ACC-1 Fa0/24 is the one used for the Root Guard trigger test (T-14), and Root Guard prevents that switch from becoming the STP root bridge. Root Guard is not configured on the distribution downlinks because those links provide the access switches' paths toward the legitimate root bridge, and blocking them could disrupt connectivity.


## Recovery procedure

### BPDU Guard recovery (T-13)

During T-13, ROGUE-SW was connected to ACC-2 FastEthernet0/20. BPDU Guard detected a BPDU and placed the port into the err-disabled state.

To recover the port:

1. Disconnect the rogue switch from ACC-2 Fa0/20.
2. Open the ACC-2 CLI and enter:

```text
enable
configure terminal
interface fa0/20
shutdown
no shutdown
end
show interfaces fa0/20
```

3. Confirm that Fa0/20 is no longer err-disabled.

In Packet Tracer, the interface showed `down (disabled)` after recovery because the cable was disconnected. The err-disabled condition was cleared.

### Root Guard recovery (T-14)

During T-14, ROGUE-SW was connected to ACC-1 FastEthernet0/24 with VLAN 10 spanning-tree priority set to 0.

ACC-1 displayed the Root Guard message and reported that Fa0/24 moved to the root-inconsistent state.

To recover the port:

1. Disconnect the rogue switch from ACC-1 Fa0/24.
2. Open the ACC-1 CLI and enter:

```text
enable
show spanning-tree vlan 10
```

3. Verify that Fa0/24 is no longer shown in the root-inconsistent state.

After disconnecting the rogue switch, Packet Tracer showed Fa0/24 going down and disappearing from the VLAN 10 spanning-tree interface table. No manual shutdown/no shutdown was required.

**Packet Tracer observation:** During T-14, the console reported `Moved to root-inconsistent state`, but `show spanning-tree vlan 10` displayed `Desg LIS` instead of `BKN ROOT_Inc`.

DIST-1 remained the root bridge for VLAN 10 during both tests.

### Evidence

- `evidence/T-13_ACC-2_bpduguard-trigger.txt`
- `evidence/T-14_ACC-1_rootguard-trigger.txt`
- `evidence/T-13-14_rogue-connected.png`

All tests were performed using a personal Packet Tracer test copy. The master `High-Availability Campus.pkt` was not modified.
