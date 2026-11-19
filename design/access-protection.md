# SCRUM-31: Access Switch Protection

## Objective
Configure PortFast, BPDU Guard, and Root Guard on the four access switches (ACC-1, ACC-2, ACC-3, and ACC-4) in the High-Availability Campus network.

## PortFast
PortFast was enabled on the PC-facing access ports to allow connected devices to begin forwarding traffic quickly.

## BPDU Guard
BPDU Guard was enabled on the PC-facing ports to protect against unexpected switches sending BPDUs.

## Root Guard
Root Guard was configured on FastEthernet0/24 of each access switch to prevent a downstream switch from becoming the STP root bridge.

## Switch Configuration Summary

| Switch | PortFast and BPDU Guard | Root Guard |
|---|---|---|
| ACC-1 | Fa0/10–Fa0/13 | Fa0/24 |
| ACC-2 | Fa0/11–Fa0/13 | Fa0/24 |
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

Root Guard is configured on ACC-1 Fa0/24 because this port is intended for a downstream switch, and Root Guard prevents that switch from becoming the STP root bridge. Root Guard is not configured on the distribution downlinks because those links provide the access switches' paths toward the legitimate root bridge, and blocking them could disrupt connectivity.