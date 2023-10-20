# Router
## IP
enable  
configure terminal  
hostname XXXXXXX  
interface XXXXXXX  
ip address X.X.X.X 255.255.X.X  
no shutdown  
exit  
ip route 0.0.0.0 0.0.0.0 sX  
router rip  
version 2  
default-information originate  
network X.X.X.X  
passive-interface vlan XX  
end  
copy run start  
  
## Subnet Interface
enable  
configure terminal  
hostname XXXXXXX  
interface XXXXXXX  
no shutdown  
interface XXXXXXX.XX  
encapsulation dot1Q XX  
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
ip routing (L3)  
interface vlan XX (L3)  
ip address X.X.X.X X.X.X.X (L3)  
interface XXXXXXX  
switchport mode access  
switchport access vlan XX  
switchport port-security  
switchport port-security mac-address sticky  
exit  
interface XXXXXXX  
switchport mode trunk  
"_switchport trunk encapsulation dot1Q_" (L3)  
ip route 0.0.0.0 0.0.0.0 sX  
router rip  
version 2  
default-information originate  
network X.X.X.X  
passive-interface vlan XX  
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
login (local)  
transport input ssh  
exit  
crypto key generate rsa  
1024  
  
ip shh version 2  
service password-encryption  
end  
copy run start  
  