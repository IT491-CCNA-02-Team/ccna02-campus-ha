HSRP Configuration for Sprint 3. 

HSRP active: VLAN 10, 30, 99. Standby: VLAN 20, 40.

\---------DIST-1-------------

conf t

interface vlan 10

&#x09;standby 10 ip 172.16.10.1

&#x09;standby 10 priority 110

&#x09;standby 10 preempt

&#x09;standby 10 track GigabitEthernet0/1 20

&#x09;exit

interface vlan 20

&#x09;standby 20 ip 172.16.20.1

&#x09;standby 20 priority 100

&#x09;standby 20 preempt

&#x09;standby 20 track GigabitEthernet0/1  20

&#x09;exit

interface vlan 30

&#x09;standby 30 ip 172.16.30.1

&#x09;standby 30 priority 110

&#x09;standby 30 preempt

&#x09;standby 30 track GigabitEthernet0/1 20

&#x09;exit

interface vlan 40

&#x09;standby 40 ip 172.16.40.1

&#x09;standby 40 priority 100

&#x09;standby 40 preempt

&#x09;standby 40 track GigabitEthernet0/1 20

&#x09;exit

interface vlan 99

&#x09;standby 99 ip 172.16.99.1

&#x09;standby 99 priority 110

&#x09;standby 99 preempt

&#x09;standby 99 track GigabitEthernet0/1 20

&#x09;exit

end

\-------------DIST-1---------------------







HSRP active: VLAN 20, 40. Standby: VLAN 10,30,99

\-------------DIST-2---------------------



conf t

interface vlan 10

&#x09;standby 10 ip 172.16.10.1

&#x09;standby 10 priority 100

&#x09;standby 10 preempt 

&#x09;standby 10 track GigabitEthernet0/1 20

&#x09;exit

interface vlan 20

&#x09;standby 20 ip 172.16.20.1

&#x09;standby 20 priority 110

&#x09;standby 20 preempt

&#x09;standby 20 track GigabitEthernet0/1 20

&#x09;exit

interface vlan 30

&#x09;standby 30 ip 172.16.30.1

&#x09;standby 30 priority 100

&#x09;standby 30 preempt

&#x09;standby 30 track GigabitEthernet0/1 20

&#x09;exit

interface vlan 40

&#x09;standby 40 ip 172.16.40.1

&#x09;standby 40 priority 110

&#x09;standby 40 preempt

&#x09;standby 40 track GigabitEthernet0/1 20	

&#x09;exit

interface vlan 99	

&#x09;standby 99 ip 172.16.99.1

&#x09;standby 99 priority 100

&#x09;standby 99 preempt

&#x09;standby 99 track GigabitEthernet0/1 20	

&#x09;exit

end

\-----------DIST-2----------------

