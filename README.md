# -Houston Home-office-structured-cabling-lab
A Cisco Packet Tracer lab focused on home office structured cabling, physical network infrastructure, and network connectivity.
Project Objectives
- Understand structured cabling principles.
- Develop physical network infrastructure skills.
- Identify appropriate network devices and cabling.
- Establish and verify network connectivity.
- Practice network installation and documentation.
Technologies Used
- Cisco Packet Tracer
- Structured Cabling
- Ethernet Networking
- Physical Network Infrastructure
- Network Topology

- Logical Network Topology
- interface GigabitEthernet1/0/1
 switchport trunk native vlan 20
 switchport mode trunk
 switchport nonegotiate
!
interface GigabitEthernet1/0/2
 switchport trunk native vlan 20
 switchport mode trunk
 switchport nonegotiate
!
interface GigabitEthernet1/0/3
 switchport trunk native vlan 20
 switchport mode trunk
 switchport nonegotiate
!
interface GigabitEthernet1/0/4
 switchport trunk native vlan 20
 switchport mode trunk
 switchport nonegotiate
!
interface GigabitEthernet1/0/5
 switchport trunk native vlan 20
 switchport mode trunk
 switchport nonegotiate
!
interface GigabitEthernet1/0/6
 switchport trunk native vlan 20
 switchport mode trunk
 switchport nonegotiate
!
interface GigabitEthernet1/0/7
 switchport trunk native vlan 20
 switchport mode trunk
 switchport nonegotiate
!
interface GigabitEthernet1/0/8
 switchport trunk native vlan 20
 switchport mode trunk
 switchport nonegotiate
!
interface GigabitEthernet1/0/9
 switchport trunk native vlan 20
 switchport mode trunk
 switchport nonegotiate
!
interface GigabitEthernet1/0/10
 switchport trunk native vlan 20
 switchport mode trunk
 switchport nonegotiate
!
interface GigabitEthernet1/0/11
 switchport access vlan 20
 switchport mode access
 switchport nonegotiate
!
interface GigabitEthernet1/0/12
 switchport access vlan 20
 switchport mode access
 switchport nonegotiate
!
interface GigabitEthernet1/0/13
 switchport access vlan 20
 switchport mode access
 switchport nonegotiate
!
interface GigabitEthernet1/0/14
 switchport access vlan 20
 switchport mode access
 switchport nonegotiate
!
interface GigabitEthernet1/0/15
 switchport access vlan 20
 switchport mode access
 switchport nonegotiate
!
interface GigabitEthernet1/0/16
 switchport access vlan 20
 switchport mode access
 switchport nonegotiate
!
interface GigabitEthernet1/0/17
 switchport access vlan 20
 switchport mode access
 switchport nonegotiate
!
interface GigabitEthernet1/0/18
 switchport access vlan 20
 switchport mode access
 switchport nonegotiate
!
interface GigabitEthernet1/0/19
 switchport access vlan 20
 switchport mode access
 switchport nonegotiate
!
interface GigabitEthernet1/0/20
 switchport access vlan 20
 switchport mode access
 switchport nonegotiate
!
interface GigabitEthernet1/0/21
 switchport access vlan 2
 switchport mode access
 switchport nonegotiate
!
interface GigabitEthernet1/0/22
 switchport access vlan 2
 switchport mode access
 switchport nonegotiate
!
interface GigabitEthernet1/0/23
 switchport access vlan 2
 switchport mode access
 switchport nonegotiate
!
interface GigabitEthernet1/0/24
 switchport access vlan 2
 switchport mode access
 switchport nonegotiate
!
interface GigabitEthernet1/1/1
!
interface GigabitEthernet1/1/2
!
interface GigabitEthernet1/1/3
!
interface GigabitEthernet1/1/4
!
interface Vlan1
 no ip address
 shutdown
!
interface Vlan20
 mac-address 000b.beaa.bd01
 ip address 192.168.20.4 255.255.255.128
!
ip classless
!
ip flow-export version 9
!
!
!
!
!
!
!
line con 0
!
line aux 0
!
line vty 0 4
 login local
!
!
!
!
end

Skills Practiced

Network infrastructure deployment, structured cabling, wired and wireless connectivity, network device identification, and technical documentation.
