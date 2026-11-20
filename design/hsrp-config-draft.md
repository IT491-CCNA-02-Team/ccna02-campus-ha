Updated Nov 2026 to match the configured network.

# HSRP Configuration Draft — Final Implemented Settings

The preferred HSRP active gateway matches the Rapid-PVST root: DIST-1 for VLANs 10, 30, and 99; DIST-2 for VLANs 20 and 40. Both switches use the default standby priority of 100 where no `standby ... priority` command is present. The tracked Gi0/1 interface uses Packet Tracer’s default decrement of 10.

## DIST-1

```cisco
conf t
interface Vlan10
 standby 10 ip 172.16.10.1
 standby 10 priority 105
 standby 10 preempt
 standby 10 track GigabitEthernet0/1
 exit
interface Vlan20
 standby 20 ip 172.16.20.1
 standby 20 preempt
 standby 20 track GigabitEthernet0/1
 exit
interface Vlan30
 standby 30 ip 172.16.30.1
 standby 30 priority 105
 standby 30 preempt
 standby 30 track GigabitEthernet0/1
 exit
interface Vlan40
 standby 40 ip 172.16.40.1
 standby 40 preempt
 standby 40 track GigabitEthernet0/1
 exit
interface Vlan99
 standby 99 ip 172.16.99.1
 standby 99 priority 105
 standby 99 preempt
 standby 99 track GigabitEthernet0/1
 exit
end
```

## DIST-2

```cisco
conf t
interface Vlan10
 standby 10 ip 172.16.10.1
 standby 10 preempt
 standby 10 track GigabitEthernet0/1
 exit
interface Vlan20
 standby 20 ip 172.16.20.1
 standby 20 priority 105
 standby 20 preempt
 standby 20 track GigabitEthernet0/1
 exit
interface Vlan30
 standby 30 ip 172.16.30.1
 standby 30 preempt
 standby 30 track GigabitEthernet0/1
 exit
interface Vlan40
 standby 40 ip 172.16.40.1
 standby 40 priority 105
 standby 40 preempt
 standby 40 track GigabitEthernet0/1
 exit
interface Vlan99
 standby 99 ip 172.16.99.1
 standby 99 preempt
 standby 99 track GigabitEthernet0/1
 exit
end
```

These commands reproduce the HSRP portions of the final running configurations; the SVI interface addresses and DHCP relay settings are documented elsewhere in the full switch configurations. VLAN 999 has no HSRP group.
