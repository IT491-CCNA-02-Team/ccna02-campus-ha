# CCNA-02 — EtherChannel configuration

## Port-channel design

|Channel|Ends|Protocol|Type|Members|VLANs|
|-|-|-|-|-|-|
|Po1|DIST-1 ↔ DIST-2|LACP active/active|Layer 3|Fa0/1–2 each|Routed 172.16.254.0/30|
|Po3|DIST-1 ↔ ACC-3|LACP active/active|Layer 2|DIST-1 Fa0/6–7; ACC-3 Fa0/1–2|30,40,99,999; native 999|
|Po4|DIST-2 ↔ ACC-4|PAgP desirable/desirable|Layer 2|DIST-2 Fa0/7–8; ACC-4 Fa0/2–3|20,40,99,999; native 999|

## Why LACP is our production choice

LACP is the IEEE open standard (802.3ad, now 802.1AX), so it works between switches from any vendor and is what we would deploy in production. PAgP is Cisco proprietary and only works between Cisco devices. We used LACP for two of our three bundles (Po1 and Po3) and PAgP for one (Po4) so the project covers both protocols, lets us compare them, and gives us a bundle for the T-06 deliberate mismatch test.

| | LACP | PAgP |
|-|-|-|
|Standard|IEEE open standard|Cisco proprietary|
|Works with other vendors|Yes|No|
|Modes|active (starts negotiation), passive (waits)|desirable (starts negotiation), auto (waits)|
|Bundle forms when|at least one side is active|at least one side is desirable|
|Used on|Po1, Po3|Po4|

T-06 showed the risk of the waiting modes: with PAgP set to auto on both ends of Po4, neither side started negotiation, so the bundle never formed (SD) and the member ports ran on their own (I). Setting one end back to desirable fixed it. LACP has the same trap with passive on both ends.

## DIST-1

The 3560 distribution switches need `switchport trunk encapsulation dot1q` before `switchport mode trunk`; the 2960 access switches only support 802.1Q and do not take that command.

```cisco
en
conf t
interface port-channel 1
description TO-DIST-2_Po1
no switchport
ip address 172.16.254.1 255.255.255.252
no shutdown
exit
interface range fa0/1 - 2
description TO-DIST-2_Po1
no ip address
no switchport
channel-group 1 mode active
no shutdown
exit
interface range fa0/6 - 7
description TO-ACC-3_Po3
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk native vlan 999
switchport trunk allowed vlan 30,40,99,999
channel-group 3 mode active
no shutdown
exit
interface port-channel 3
description TO-ACC-3_Po3
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk native vlan 999
switchport trunk allowed vlan 30,40,99,999
no shutdown
exit
end
copy running-config startup-config

```

## DIST-2


```cisco
en
conf t
interface port-channel 1
 description TO-DIST-1_Po1
 no switchport
 ip address 172.16.254.2 255.255.255.252
 no shutdown
exit


interface range fa0/1 - 2
 description TO-DIST-1_Po1
 no ip address
 no switchport
 channel-group 1 mode active
 no shutdown
exit


interface range fa0/7 - 8
 description TO-ACC-4_Po4
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 20,40,99,999
 channel-group 4 mode desirable
 no shutdown
exit


interface port-channel 4
 description TO-ACC-4_Po4
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 20,40,99,999
 no shutdown
exit


end
copy running-config startup-config
```

## ACC-3

```cisco
en
conf t
interface range fa0/1 - 2
description TO-DIST-1_Po3
switchport mode trunk
switchport trunk native vlan 999
switchport trunk allowed vlan 30,40,99,999
channel-group 3 mode active
no shutdown
exit


interface port-channel 3
description TO-DIST-1_Po3
switchport mode trunk
switchport trunk native vlan 999
switchport trunk allowed vlan 30,40,99,999
no shutdown
exit


end
copy running-config startup-config

```

## ACC-4

```cisco
en
conf t
interface range fa0/2 - 3
 description TO-DIST-2_Po4
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 20,40,99,999
 channel-group 4 mode desirable
 no shutdown
exit


interface port-channel 4
 description TO-DIST-2_Po4
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 20,40,99,999
 no shutdown
exit


end
copy running-config startup-config
```

