# Root & HSRP Assignment Table — SOURCE OF TRUTH

Status: **DRAFT — pending sponsor design review (Week 2)**
Any change here must be committed before (or with) the matching change in the .pkt.

| VLAN | Name | Subnet | STP primary | Priority | STP secondary | Priority | HSRP active | Active pri | Standby pri | VIP | Preempt | Track / decrement |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 10 | FACULTY | 172.16.10.0/24 | DIST-1 | | DIST-2 | | DIST-1 | | | | Yes | |
| 20 | STUDENT-LAB | 172.16.20.0/24 | DIST-2 | | DIST-1 | | DIST-2 | | | | Yes | |
| 30 | ADMIN | 172.16.30.0/24 | DIST-1 | | DIST-2 | | DIST-1 | | | | Yes | |
| 40 | LIBRARY | 172.16.40.0/24 | DIST-2 | | DIST-1 | | DIST-2 | | | | Yes | |
| 99 | MGMT | 172.16.99.0/24 | DIST-1 | | DIST-2 | | DIST-1 | | | | Yes | |
| 999 | NATIVE-UNUSED | — | n/a | | n/a | | n/a | | | | | |

**Rule:** HSRP active must equal the STP primary root for every VLAN in the final configuration.
