# R0
conf t  
hostname R0  
line console 0  
logging synchronous  
password Bolt-123  
login  
exit  
enable password Bolt-123  
enable secret Bolt-1234  
service password-encryption  
int f0/1  
ip add 192.190.65.86 255.255.255.248  
ip nat outside  
no shut  
int vlan 1  
ip add 192.168.4.2 255.255.255.252  
no shut  
int vlan 1  
ip nat inside  
ip nat inside source static tcp 192.168.5.1 80 193.190.65.86 80  
ip nat inside source static tcp 192.168.5.1 443 193.190.65.86 443  
ip nat inside source static udp 192.168.4.1 1194 193.190.65.86 1194

! SW-1  
conf t  
hostname SW-1  
line console 0  
logging synchronous  
password Bolt-123  
login  
exit  
enable password Bolt-123  
enable secret Bolt-1234  
service password-encryption  
int vlan 30  
ip add 192.168.3.1 255.255.255.0  
no shut  

!ssh  
ip domain-name bolt.mom  
crypto Key generate Rsa modulus 1024  
line vty 0 15  
login local  
transport input ssh  
exit  
ip ssh version 2  
username admin secret Bolt-123  

!acl  
access-list 1 permit 192.168.3.0 0.0.0.255  
access-list 1 deny any    
line vty 0 15  
access-class 1 in  

! SW-2  
conf t  
hostname SW-2  
line console 0  
logging synchronous  
password Bolt-123  
login  
exit  
enable password Bolt-123  
enable secret Bolt-1234  
service password-encryption  
int vlan 30  
ip add 192.168.3.2 255.255.255.0  
no shut  

!ssh  
ip domain-name bolt.mom  
crypto Key generate Rsa modulus 1024  
line vty 0 15  
login local  
transport input ssh    
exit  
ip ssh version 2   
username admin secret Bolt-123  

!acl  
access-list 1 permit 192.168.3.0 0.0.0.255  
access-list 1 deny any any  
line vty 0 15  
access-class 1 in   

! SW-3  
conf t  
hostname SW-3  
line console 0  
logging synchronous  
password Bolt-123  
login  
exit  
enable password Bolt-123  
enable secret Bolt-1234  
service password-encryption  
vtp domain bolt.mom  
vtp version 2  
vtp password Bolt-123  
vtp mode server  

vlan 10  
name VLAN-LAN  
vlan 20  
name VLAN-SERVER  
vlan 30  
name VLAN-IT  
vlan 40  
name VLAN-P2P  
vlan 50  
name VLAN-DMZ  
vlan 60  
name VLAN-VPN  


int vlan 30  
ip add 192.168.3.3 255.255.255.0  
no shut  

! vers port SWL3-R  
int F0/2  
switchport mode trunk  
! vers port SWL3-L  
int F0/1  
switchport mode trunk  
! vers port PC-haut  
int F0/3  
switchport mode access   
switchport mode access vlan 1  

! vers port PC-haut  
int F0/4  
switchport mode access   
switchport mode access vlan 1  

!ssh  
ip domain-name bolt.mom  
crypto Key generate Rsa modulus 1024  
line vty 0 15  
login local  
transport input ssh    
exit  
ip ssh version 2   
username admin secret Bolt-123  

!acl  
access-list 1 permit 192.168.3.0 0.0.0.255  
access-list 1 deny any any  
line vty 0 15  
access-class 1 in   

! SWL3 - L  
conf t  
hostname SWL3-L  
line console 0  
logging synchronous  
password Bolt-123  
login  
exit  
enable password Bolt-123  
enable secret Bolt-1234  
service password-encryption  
vtp domain bolt.mom  
vtp version 2  
vtp password Bolt-123  
vtp mode client  

ip routing   
int vlan 10  
ip add 192.168.1.252 255.255.255.0  
!HSRP  
standby version 2  
standby 10 ip 192.168.1.254  
standby 10 priority 105  
standby 10 preempt  
int vlan 20  
ip add 192.168.2.252 255.255.255.0  
!HSRP  
standby version 2  
standby 20 ip 192.168.2.254  
standby 20 priority 105  
standby 20 preempt  
int vlan 30  
ip add 192.168.3.252 255.255.255.0  
!HSRP  
standby version 2  
standby 30 ip 192.168.3.254  
standby 30 priority 95  
standby 30 preempt  
int vlan 40  
ip add 192.168.4.252 255.255.255.0  
!HSRP  
standby version 2  
standby 40 ip 192.168.4.254  
standby 40 priority 95  
standby 40 preempt   

int range F0/3-4  
channel-protocol lacp  
channel-group 1 active  

ip helper-address 192.168.2.1  

router ospf 1  
router-id 2.2.2.2  
network 192.168.1.0 area 0  
network 192.168.2.0 area 0  
network 192.168.3.0 area 0  
network 192.168.4.0 area 0  

!ssh   
ip domain-name bolt.mom  
crypto Key generate Rsa modulus 1024  
line vty 0 15  
login local  
transport input ssh    
exit  
ip ssh version 2   
username admin secret Bolt-123  

!acl  
access-list 1 permit 192.168.3.0 0.0.0.255  
access-list 1 deny any any  
line vty 0 15  
access-class 1 in   

! SWL3 - R  
conf t  
hostname SWL3-R  
line console 0  
logging synchronous  
password Bolt-123  
login  
exit  
enable password Bolt-123  
enable secret Bolt-1234  
service password-encryption  
vtp domain bolt.mom  
vtp version 2  
vtp password Bolt-123  
vtp mode client  

ip routing  
int vlan 10  
ip add 192.168.1.253 255.255.255.0  
!HSRP  
standby version 2  
standby 10 ip 192.168.1.254  
standby 10 priority 95  
standby 10 preempt  
int vlan 20  
ip add 192.168.2.253 255.255.255.0  
!HSRP  
standby version 2  
standby 20 ip 192.168.2.254  
standby 20 priority 95  
standby 20 preempt  
int vlan 30  
ip add 192.168.3.253 255.255.255.0  
!HSRP  
standby version 2  
standby 30 ip 192.168.3.254  
standby 30 priority 105  
standby 30 preempt  
int vlan 40  
ip add 192.168.4.253 255.255.255.0  
!HSRP  
standby version 2  
standby 40 ip 192.168.4.254  
standby 40 priority 105  
standby 40 preempt  

int range F0/3-4  
channel-protocol lacp  
channel-group 1 active  

ip helper-address 192.168.2.1  

router ospf 1  
router-id 3.3.3.3  
network 192.168.1.0 area 0  
network 192.168.2.0 area 0  
network 192.168.3.0 area 0  
network 192.168.4.0 area 0  

!ssh  
ip domain-name bolt.mom  
crypto Key generate Rsa modulus 1024  
line vty 0 15  
login local  
transport input ssh    
exit  
ip ssh version 2   
username admin secret Bolt-123  

!acl  
access-list 1 permit 192.168.3.0 0.0.0.255  
access-list 1 deny any any  
line vty 0 15  
access-class 1 in   