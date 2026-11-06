# CCNA-02 — EtherChannel configuration

## Port-channel design

|Channel|Ends|Protocol|Type|Members|VLANs|
|-|-|-|-|-|-|
|Po1|DIST-1 ↔ DIST-2|LACP active/active|Layer 3|Fa0/1–2 each|Routed 172.16.254.0/30|
|Po3|DIST-1 ↔ ACC-3|LACP active/active|Layer 2|DIST-1 Fa0/6–7; ACC-3 Fa0/1–2|30,40,99,999; native 999|
|Po4|DIST-2 ↔ ACC-4|PAgP desirable/desirable|Layer 2|DIST-2 Fa0/7–8; ACC-4 Fa0/2–3|20,40,99,999; native 999|

## DIST-1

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
switchport mode trunk
switchport trunk native vlan 999
switchport trunk allowed vlan 30,40,99,999
channel-group 3 mode active
no shutdown
exit
interface port-channel 3
description TO-ACC-3_Po3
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
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 20,40,99,999
 channel-group 4 mode desirable
 no shutdown
exit


interface port-channel 4
 description TO-ACC-4_Po4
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

