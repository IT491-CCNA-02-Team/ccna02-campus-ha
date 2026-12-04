# DHCP Configuration

End devices get their addresses automatically. R-EDGE is the central DHCP server, and DIST-1 and DIST-2 are DHCP relay agents (`ip helper-address`). Both distribution switches relay, so DHCP keeps working if either one fails.

## Addressing

| VLAN | Name | Network | Gateway (HSRP virtual IP) | Excluded (static) | DHCP range |
|---|---|---|---|---|---|
| 10 | FACULTY | 172.16.10.0/24 | 172.16.10.1 | .1 to .99 | .100 to .254 |
| 20 | STUDENT-LAB | 172.16.20.0/24 | 172.16.20.1 | .1 to .99 | .100 to .254 |
| 30 | ADMIN | 172.16.30.0/24 | 172.16.30.1 | .1 to .99 | .100 to .254 |
| 40 | LIBRARY | 172.16.40.0/24 | 172.16.40.1 | .1 to .99 | .100 to .254 |
| 99 | MGMT | 172.16.99.0/24 | 172.16.99.1 | No DHCP pool (static management) | |
| 999 | NATIVE-UNUSED | Not addressed | | No DHCP pool (carries no user traffic) | |

- .1 is the HSRP virtual gateway, .2 is DIST-1, .3 is DIST-2.
- .1 to .99 are excluded from DHCP for gateways, switches, servers, and other static devices.
- .100 to .254 are handed out by DHCP: 155 addresses per VLAN.

## End devices

| Device | Switch | VLAN | Addressing |
|---|---|---|---|
| SRV-01 | ACC-1 | 10 | Static 172.16.10.10, gateway 172.16.10.1 |
| PC-V10-01 | ACC-1 | 10 | DHCP |
| PC-V10-02 | ACC-1 | 10 | DHCP |
| PC-V20-01 | ACC-1 | 20 | DHCP |
| PC-V10-03 | ACC-2 | 10 | DHCP |
| PC-V30-01 | ACC-2 | 30 | DHCP |
| PC-V30-02 | ACC-2 | 30 | DHCP |
| PC-V30-03 | ACC-3 | 30 | DHCP |
| PC-V40-01 | ACC-3 | 40 | DHCP |
| PC-V40-02 | ACC-3 | 40 | DHCP |
| SRV-02 | ACC-4 | 40 | Static 172.16.40.10, gateway 172.16.40.1 |
| PC-V20-02 | ACC-4 | 20 | DHCP |
| PC-V20-03 | ACC-4 | 20 | DHCP |
| PC-V40-03 | ACC-4 | 40 | DHCP |

The servers are static because the convergence matrix uses them as fixed ping targets.

## R-EDGE (DHCP server)

```
service dhcp
ip dhcp excluded-address 172.16.10.1 172.16.10.99
ip dhcp excluded-address 172.16.20.1 172.16.20.99
ip dhcp excluded-address 172.16.30.1 172.16.30.99
ip dhcp excluded-address 172.16.40.1 172.16.40.99
!
ip dhcp pool FACULTY
 network 172.16.10.0 255.255.255.0
 default-router 172.16.10.1
!
ip dhcp pool STUDENT-LAB
 network 172.16.20.0 255.255.255.0
 default-router 172.16.20.1
!
ip dhcp pool ADMIN
 network 172.16.30.0 255.255.255.0
 default-router 172.16.30.1
!
ip dhcp pool LIBRARY
 network 172.16.40.0 255.255.255.0
 default-router 172.16.40.1
```

## DIST-1 (relay to R-EDGE Gig0/0/0)

```
interface vlan 10
 ip helper-address 172.16.255.2
interface vlan 20
 ip helper-address 172.16.255.2
interface vlan 30
 ip helper-address 172.16.255.2
interface vlan 40
 ip helper-address 172.16.255.2
```

## DIST-2 (relay to R-EDGE Gig0/0/1)

```
interface vlan 10
 ip helper-address 172.16.255.6
interface vlan 20
 ip helper-address 172.16.255.6
interface vlan 30
 ip helper-address 172.16.255.6
interface vlan 40
 ip helper-address 172.16.255.6
```

All three devices are saved with `copy running-config startup-config`.

## Verification

- `show ip dhcp binding` on R-EDGE lists 12 leases, 3 in each of VLANs 10, 20, 30, and 40.
- `ipconfig` on each PC shows an address in its VLAN's .100 to .254 range with gateway .1.
- During failover tests, each PC keeps its lease. If DIST-1 or its router link is down, DIST-2 still relays new requests through 172.16.255.6.
