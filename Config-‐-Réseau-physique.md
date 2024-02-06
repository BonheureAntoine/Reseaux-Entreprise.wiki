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



# LW3-1
conf t  
hostname LW3-1  
line console 0  
logging synchronous  
password Bolt-123  
login  
exit  
enable password Bolt-123  
enable secret Bolt-1234  
service password-encryption  
int f0/1  
no switchport  
ip add 192.168.4.1 255.255.255.252  
no shut   
int range f0/2-3  
channel-protocol lacp  
channel-group 1 mode active  

# LW3-2
conf t  
hostname LW3-2  
line console 0  
logging synchronous  
password Bolt-123  
login  
exit  
enable password Bolt-123  
enable secret Bolt-1234  
service password-encryption  
int f0/1  
no switchport  
ip add 192.168.4.5 255.255.255.252  
no shut   
int range f0/2-3  
channel-protocol lacp  
channel-group 1 mode active  