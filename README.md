📌 Topology
<img width="1920" height="1032" alt="Screenshot 2025-09-06 224244" src="https://github.com/user-attachments/assets/ffc74221-f749-4ff2-badd-c46c1211cac4" />

🎯 Objectives

Configure VLANs for IT and HR departments.

Implement OSPF routing between HQ and Branch.

Apply ACLs to restrict ICMP from IT VLAN to the WEP Server.

Configure HSRP for Internet redundancy (Active/Standby).

Demonstrate Static Default and Static Floating Routes.

Simulate attacker machine for security testing (e.g., MACOF).

🖥️ Network Details
VLANs

IT VLAN 10: 192.168.10.0/24

HR VLAN 20: 192.168.20.0/24

Branch Network

WEP Server: 10.1.1.10

DNS Server: 8.8.8.8

Private Server: 100.100.100.100

WAN

HQ ↔ Branch OSPF Link: 172.16.2.0/30

HSRP Virtual IP: 42.2.2.3

⚙️ Key Configurations
🔹 OSPF
router ospf 10
 network 192.168.10.0 0.0.0.255 area 0
 network 192.168.20.0 0.0.0.255 area 0
 network 172.16.2.0 0.0.0.3 area 0

🔹 ACL
ip access-list extended 101
 deny icmp 192.168.10.0 0.0.0.255 host 10.1.1.10 echo
 permit ip any any
!
interface GigabitEthernet0/0/1
 ip access-group 101 out

🔹 HSRP
interface GigabitEthernet0/0
 standby 1 ip 42.2.2.3
 standby 1 priority 110
 standby 1 preempt

🔍 Verification Commands
Routing
show ip route
show ip route ospf
show ip protocols

Interfaces
show ip interface brief
show running-config

OSPF Neighbors
show ip ospf neighbor

ACLs
show access-lists

Switch
show vlan brief
show interface trunk
show spanning-tree
