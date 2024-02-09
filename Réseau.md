# Réseau

## shéma d'infra
![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/93054207/3ccf4958-6ca8-4651-ba67-efc5b4f8147e)

![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/71373002/63742894-d818-4fa8-8493-4234793a691f)



## Configs cisco (matériel physique)
<details>
<summary> R0: Le router étant connecté à internet propage la route par défault et possède du routage dynamique avec ospf.

De plus, la NAT est configuré sur le router pour permettre à certains VLAN de se connecter via des protocols et des ports spécifiques.

Aisni, le port 53, 80, 443, 1194 ont été traités.

Une route statique a été implémentée sur le router pour palier un problème lié à OSPF sur le pfsense.</summary>

```  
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
username admin privilege 15 password Bolt-123  
line vty 0 15   
login local  
exit  
int f0/0      
shut  
int f0/1  
ip add 193.190.65.86 255.255.255.248  
no shut  
ip nat outside  
no shut  
int vlan 1  
ip add 192.168.4.254 255.255.255.0  
ip nat inside   
no shut  

access-list 2 permit 192.168.0.0 0.0.255.255 

ip nat inside source list 2 interface FastEthernet0/1 overload  
ip nat inside source static udp 192.168.4.1 53 193.190.65.86 53 
ip nat inside source static tcp 192.168.5.1 80 193.190.65.86 80  
ip nat inside source static tcp 192.168.5.1 443 193.190.65.86 443  
ip nat inside source static udp 192.168.4.1 1194 193.190.65.86 1194

ip route 0.0.0.0 0.0.0.0 193.190.65.81  
ip route 192.168.6.0 255.255.255.0 192.168.4.1

router ospf 1  
router-id 1.1.1.1  
log-adjacency-changes  
passive-interface FastEthernet0/0  
network 192.168.4.0 0.0.0.255 area 0.0.0.0   
default-information originate
```
</details>

<details>
<summary> SW-1: Nous avons attribuer un switch pour la fonction vswitch et un pour le TrueNas.

Sur ces switchs, les configurations sont très basiques avec du SSH, un peu de sécurité console et une interface dans le vlan 30 pour que l'IT puissent s'y connecter. 

Un port est configuré en mode access pour le vlan 10 et une autre le vlan 30(IT). des trunk avec allowed le vlan 10 30 et 110 sont présent sur les autres interfaces </summary>

```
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
crypto Key generate Rsa  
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
```
</details>

<details>
<summary> SW-2 </summary> 

```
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
crypto Key generate Rsa  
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
```
</details>

<details>
<summary> SW-3 </summary>

```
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
vlan 110
name LAN-bridge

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
switchport access vlan 10 

int F0/10
switchport mode access   
switchport access vlan 10 

! vers port PC-haut  
int F0/4  
switchport mode access   
switchport access vlan 10  

!ssh  
ip domain-name bolt.mom  
crypto Key generate Rsa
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
```
</details>

<details>
<summary> SWL3-L : Les switchs L3 ont été configurés avec VTP, HSRP, LACP, OSPF.

Les vlans (int) 10 et 30 sur les switch L3 ont la commande "ip-helper adress" pour rediriger au bon endroit les requêtes envoyés par les clients DHCP

Pour ne pas envoyer tout le traffic sur le même switch L3, Les Vlans 30 et 110 ont une priorité supérieur sur celui de droite et le Vlans 10 passe en priorité sur celui de gauche.</summary>

```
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

interface Vlan10
 ip address 192.168.1.252 255.255.255.0
 ip helper-address 192.168.2.1
 standby version 2
 standby 10 ip 192.168.1.254
 standby 10 preempt
!
interface Vlan20
 ip address 192.168.2.252 255.255.255.0
 ip helper-address 192.168.2.1
 standby version 2
 standby 20 ip 192.168.2.254
 standby 20 preempt
!
interface Vlan30
 ip address 192.168.3.252 255.255.255.0
 ip helper-address 192.168.2.1
 standby version 2
 standby 30 ip 192.168.3.254
 standby 30 priority 95
 standby 30 preempt
!
interface Vlan110
 ip address 192.168.11.2 255.255.255.0
 standby version 2
 standby 110 ip 192.168.11.1
 standby 110 priority 95
 standby 110 preempt



int range F0/3-4  
channel-protocol lacp  
channel-group 1 mode active  
exit  

router ospf 1  
router-id 2.2.2.2  
network 192.168.1.0 0.0.0.255 area 0.0.0.0  
network 192.168.2.0 0.0.0.255 area 0.0.0.0  
network 192.168.3.0 0.0.0.255 area 0.0.0.0  

!ssh   
ip domain-name bolt.mom  
crypto Key generate Rsa  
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
```
</details>

<details>
<summary> SWL3-R </summary>

```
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
interface Vlan10
 ip address 192.168.1.253 255.255.255.0
 ip helper-address 192.168.2.1
 standby version 2
 standby 10 ip 192.168.1.254
 standby 10 priority 95
 standby 10 preempt
!
interface Vlan20
 ip address 192.168.2.253 255.255.255.0
 ip helper-address 192.168.2.1
 standby version 2
 standby 20 ip 192.168.2.254
 standby 20 priority 95
 standby 20 preempt
!
interface Vlan30
 ip address 192.168.3.253 255.255.255.0
 ip helper-address 192.168.2.1
 standby version 2
 standby 30 ip 192.168.3.254
 standby 30 preempt
!
interface Vlan110
 ip address 192.168.11.3 255.255.255.0
 standby version 2
 standby 110 ip 192.168.11.1
 standby 110 preempt


int range F0/3-4  
channel-protocol lacp  
channel-group 1 mode active  
exit  

router ospf 1  
router-id 3.3.3.3  
network 192.168.1.0 0.0.0.255 area 0.0.0.0  
network 192.168.2.0 0.0.0.255 area 0.0.0.0  
network 192.168.3.0 0.0.0.255 area 0.0.0.0   

!ssh  
ip domain-name bolt.mom  
crypto Key generate Rsa  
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
```
</details>