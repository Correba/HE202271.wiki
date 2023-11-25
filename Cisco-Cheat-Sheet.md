# Router
## IP
enable  
configure terminal  
hostname XXXXXXX  
interface XXXXXXX  
ip address X.X.X.X 255.255.X.X  
no shutdown  
end  
copy run start  
  
## Subnet Interface
enable  
configure terminal  
hostname XXXXXXX  
interface XXXXXXX  
no shutdown  
interface XXXXXXX.XX  
ip address X.X.X.X X.X.X.X  
encapsulation dot1Q XX  
end  
copy run start  
  
## NAT
enable  
conf t  
interface GigabitEthernet0/0  
ip address X.X.X.X X.X.X.X  
ip nat inside  
interface GigabitEthernet0/1  
ip address X.X.X.X X.X.X.X  
ip nat outside  
exit  
ip nat inside source static tcp X.X.X.X [port] X.X.X.X [port] (static)  
ip nat inside source list 1 interface **OUT_INTERFACE** overload (dynamic)  
ip nat pool XXXX **FIRST_ADDRESS** **LAT_ADDRESS** netmask 255.255.255.0 (dynamic)  
ip nat inside source list 1 pool XXXX overload (dynamic)  
access-list 1 permit X.X.X.X 0.0.0.255 (dynamic)  
end  
copy run start  

# Switch
## IP
enable  
configure terminal  
hostname XXXXXXX  
ip default-gateway X.X.X.X  
interface vlan1  
ip address X.X.X.X 255.255.X.X  
no shutdown  
end  
copy run start  
  
## Vlan Subneting
enable  
configure terminal  
hostname XXXXXXX  
vlan XX  
name XXXXXXX  
interface XXXXXXX  
switchport mode access  
switchport access vlan XX  
switchport port-security  
switchport port-security mac-address sticky  
exit  
interface XXXXXXX  
switchport mode trunk  
switchport trunk native vlan XX  
end  
copy run start  
  
## L3
enable  
configure terminal  
hostname XXXXXXX  
ip routing  
interface vlan XX  
ip address X.X.X.X X.X.X.X  
interface XXXXXXX  
switchport trunk encapsulation dot1Q  
ip route 0.0.0.0 0.0.0.0 sX  
end  
copy run start  
  
# General
## Telnet
enable  
configure terminal  
enable secret XXXXXXX  
line vty 0 X  
password XXXXXXX  
login  
transport input telnet  
exit  
service password-encryption  
end  
copy run start  
  
## SSH
enable  
configure terminal  
hostname XXXXXXX  
username XXXXXXX secret XXXXXXX  
ip domain-name XXX.XXX  
line vty 0 X  
password XXXXXXX  
login [local]  
transport input ssh  
exit  
crypto key generate rsa  
1024  
  
ip shh version 2  
service password-encryption  
end  
copy run start  
  
# RIP
enable  
configure terminal  
hostname XXXXXXX  
ip route 0.0.0.0 0.0.0.0 sX  
router rip  
version 2  
default-information originate  
network X.X.X.X  
passive-interface vlan XX  
end  
copy run start  
  
# OSPF
enable  
configure terminal  
hostname XXXXXXX  
ip route 0.0.0.0 0.0.0.0 sX  
router ospf X  
default-information originate  
network X.X.X.X X.X.X.X area X  
passive-interface vlan XX  
end  
copy run start  
  
# DHCP
ip dhcp excluded-address X.X.X.X  
ip dhcp pool XXXX  
network X.X.X.X X.X.X.X  
default-router X.X.X.X  
dns-server X.X.X.X  
domain-name XXXX.XXXX  

# VTP
vtp domain "XXXXXX"  
vtp version 2  
vtp password XXXXXX  
vlan XX  
name XXXX  
vtp mode XXXX :  
* client : Copie les info vlan du serveur
* serveur : Envoie ces info vlan au client
* transparent : Laisse passer les requête vtp (ne participe pas interaction VTP)