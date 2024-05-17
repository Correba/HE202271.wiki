* (Ceci est un commentaire)
* [Ceci est une option non obligatoire]
* {Ceci est une liste de choix obligatoire}
  
# Router
## IPv4
enable  
configure terminal  
hostname ABCDEFG  
line console 0  
password ABCDEFG  
login [local] (login utilise la valeur de password alors que login local utilise la valuer de username secret)  
interface **INTERFACE**  
ip address X.X.X.X X.X.X.X  
no shutdown  
end  
copy run start  
  
## IPv6
enable  
configure terminal  
hostname ABCDEFG  
ipv6 unicast-routing  
ipv6 route X::X/X **INTERFACE_OUT** (static route)   
int **INTERFACE**  
ipv6 address X::X/X  
ipv6 address X::X link-local  
no shut  
end  
copy run start  
  
## Subnet Interface
enable  
configure terminal  
hostname ABCDEFG  
interface **INTERFACE**  
no shutdown  
interface **INTERFACE**.XX  
encapsulation dot1Q XX  
ip address X.X.X.X X.X.X.X  
end  
copy run start  
  
## NAT
enable  
configure terminal  
hostname ABCDEFG  
interface **INTERFACE**  
ip address X.X.X.X X.X.X.X  
ip nat inside  
interface **INTERFACE**  
ip address X.X.X.X X.X.X.X  
ip nat outside  
exit  
ip nat inside source static tcp X.X.X.X [port] X.X.X.X [port] (static)  
ip nat inside source list 1 interface **OUT_INTERFACE** overload (dynamic)  
ip nat pool ABCDEFG **FIRST_ADDRESS** **LAST_ADDRESS** netmask X.X.X.X (dynamic)  
ip nat inside source list 1 pool ABCDEFG overload (dynamic)  
access-list 1 permit X.X.X.X X.X.X.255 (dynamic)  
end  
copy run start  

## Routing
### RIP IPv4
enable  
configure terminal  
hostname ABCDEFG  
ip route X.X.X.X X.X.X.X **INTERFACE**  
router rip  
version 2  
default-information originate  
network X.X.X.X  
passive-interface **INTERFACE**  
end  
copy run start  
  
### RIP IPv6
enable  
configure terminal  
hostname ABCDEFG  
int **INTERFACE**  
ipv6 rip ABCDEFG enable  
end  
copy run start  
  
### OSPF IPv4
enable  
configure terminal  
hostname ABCDEFG  
ip route X.X.X.X X.X.X.X **INTERFACE**  
router ospf X  
auto-cost reference-bandwidth 1000  
default-information originate  
network X.X.X.X X.X.X.255 area X  
passive-interface **INTERFACE**  
end  
copy run start  
  
### OSPF IPv6
enable  
configure terminal  
hostname ABCDEFG  
ipv6 router ospf X  
router-id X.X.X.X  
int **INTERFACE**  
ipv6 ospf X area X  
end  
copy run start  
  
### EIGRP IPv4
enable  
configure terminal  
hostname ABCDEFG  
router eigrp X  
network X.X.X.X X.X.X.255  
passive-interface **INTERFACE**  
redistribute static (share static routes)  
end  
copy run start  
  
### EIGRP IPv6
enable  
configure terminal  
hostname ABCDEFG  
ipv6 unicast-routing  
ipv6 route X::X/X **INTERFACE_OUT** (static route)   
ipv6 router eigrp X  
eigrp router-id X.X.X.X  
redistribute static (share static routes)  
no shut  
int **INTERFACE**  
ipv6 address X::X/X  
ipv6 eigrp X  
ipv6 address X::X link-local  
no shut  
end  
copy run start  
  
## DHCP IPv4
enable  
configure terminal  
hostname ABCDEFG  
int **INTERFACE**  
ip helper-address **IP_DHCP**  
ip dhcp excluded-address X.X.X.X  
ip dhcp pool ABCDEFG  
network X.X.X.X X.X.X.X  
default-router X.X.X.X  
dns-server X.X.X.X  
domain-name ABCD.EFG  
end  
copy run start  
  
## DHCP IPv6
enable  
configure terminal  
hostname ABCDEFG  
ipv6 local pool ABCDEFG X::/X X (STATEFUL)  
ipv6 dhcp pool ABCDEFG  
domain-name formation.lab  
dns-server X::X   
address prefix X::/X lifetime 2592000 604800 (STATEFUL)  
int **INTERFACE**  
ipv6 dhcp server ABCDEFG  
ipv6 nd other-config-flag (STATELESS)  
ipv6 nd managed-config-flag (STATEFUL)  
end  
copy run start  
  
## ACL
enable  
configure terminal  
hostname ABCDEFG  
access-list XX { permit | deny } **IP_SOURCE** (non-named)  
ip access-list { standard | extended } ABCDEFG (named)  
{ permit | deny } [host (no wildcard)] X.X.X.X X.X.X.255 (standard named)  
{ permit | deny } **PROTOCOL** [host (no wildcard)] **IP_SOURCE** [host (no wildcard)] **IP_DESTINATION** { eq | gt | ... } [port] (extended named)  
interface **INTERFACE**  
ip address X.X.X.X X.X.X.X  
access-group XXXXX { in | out }  
no shutdown  
exit  
line vty 0 15  
access-class XXXXX { in | out }  
end  
copy run start  
  
## tunnel
enable  
configure terminal  
hostname ABCDEFG  
interface **INTERFACE 1**  
ipv6 enable  
ipv6 address X::X/X  
no shut  
interface **INTERFACE 2**  
ip address X.X.X.X X.X.X.X  
no shut  
int tunX  
tunnel mode ipv6ip [isatap]  
tunnel source **interface 2**  
ipv6 address 3ffe::X/X  
tunnel destination X.X.X.X  
ipv6 route X::X/X 3ffe::X  
end  
copy run start  
  
## HSRP
enable  
configure terminal  
hostname ABCDEFG  
int **INTERFACE 1**  
ip address X.X.X.X X.X.X.X  
standby version 2  
standby X ip X.X.X.X  
standby X priority XX  
standby X preempt  
standby X track **INTERFACE 2**  
no shut  
end  
copy run start  
  

# Switch
## IP
enable  
configure terminal  
hostname ABCDEFG  
line console 0  
password ABCDEFG  
login [local] (login utilise la valeur de password alors que login local utilise la valuer de username secret)  
ip default-gateway X.X.X.X  
interface vlan X  
ip address X.X.X.X X.X.X.X  
no shutdown  
end  
copy run start  
  
## Vlan Subneting
enable  
configure terminal  
hostname ABCDEFG  
vlan XX  
name ABCDEFG  
interface **INTERFACE**  
switchport mode access  
switchport access vlan XX  
switchport port-security  
switchport port-security mac-address sticky  
exit  
interface **INTERFACE**  
switchport mode trunk  
switchport trunk native vlan XX  
switchport trunk allowed vlan XX,YY,ZZ   
end  
copy run start  
  
## L3
enable  
configure terminal  
hostname ABCDEFG  
ip routing  
interface **INTERFACE**  
no switchport  
ip address X.X.X.X X.X.X.X  
interface vlan XX  
ip address X.X.X.X X.X.X.X  
interface **INTERFACE**  
switchport trunk encapsulation dot1Q  
switchport mode trunk    
switchport trunk native vlan XX  
ip route X.X.X.X X.X.X.X **INTERFACE**  
end  
copy run start  
  
## VTP
enable  
configure terminal  
hostname ABCDEFG  
vtp domain ABCDEFG  
vtp version 2  
vtp password ABCDEFG  
vlan XX  
name ABCDEFG  
vtp mode { client | server | transparent } :  
* client : Copie les info vlan du serveur
* server : Envoie ces info vlan au client
* transparent : Laisse passer les requête vtp (ne participe pas interaction VTP)  
end  
copy run start  
  
## STP  
enable  
configure terminal  
hostname ABCDEFG  
spanning-tree vlan XX root { primary | secondary }  
end  
copy run start  
  
# General
## Telnet
enable  
configure terminal  
hostname ABCDEFG  
enable secret ABCDEFG  
line vty 0 X  
password ABCDEFG  
login  
transport input telnet  
exit  
service password-encryption  
end  
copy run start  
  
## SSH
enable  
configure terminal  
hostname ABCDEFG  
username ABCDEFG secret ABCDEFG  
ip domain-name ABCD.EFG  
line vty 0 X  
password ABCDEFG  
login [local] (login utilise la valeur de password alors que login local utilise la valuer de username secret)  
transport input ssh  
exit  
crypto key generate rsa  
1024  
  
ip ssh version 2  
service password-encryption  
end  
copy run start  
  
## Etherchannel
### LACP
enable  
configure terminal  
hostname ABCDEFG  
int **INTERFACE**  
switchport mode trunk | no switchport | switchport mode access (access avec même vlan)  
channel-protocol lacp (pas obligatoire)  
channel-group X mode active  
end  
copy run start  
  
### PAgP
enable  
configure terminal  
hostname ABCDEFG  
int **INTERFACE**  
switchport mode trunk | no switchport | switchport mode access (access avec même vlan)  
channel-protocol pagp (pas obligatoire)  
channel-group X mode desirable  
end  
copy run start  
  
## NTP
enable  
configure terminal  
hostname ABCDEFG  
ntp server X.X.X.X  
end  
copy run start  
  
## SYSLOG
enable  
configure terminal  
hostname ABCDEFG  
logging on  
logging X.X.X.X (adresse du serveur de log)  
logging trap (envoie des log)  
end  
copy run start  
  
## AAA
enable  
configure terminal  
hostname ABCDEFG  
ip domain-name ABCDEFG  
crypto key generate rsa general-keys modulus 1024  
ip ssh version 2  
aaa new-model  
aaa authentication login default group radius local-case enable (radius -> local sensitive a la case -> enable)  
aaa authorization exec default group radius (autorise shell)  
aaa authorization network default group radius (autorize les accèss au config réseau)  
aaa accounting exec default start-stop group radius (log les accèss a shell)  
username ABCDEFG secret ABCDEFG  
enable secret ABCDEFG  
radius server ABCDEFG  
address ipv4 X.X.X.X auth-port 1812  
key ABCDEFG  
line vty 0 15  
transport input ssh  
login authentication default  
end  
copy run start  
  
## SNMP
### SNMPv2
enable  
configure terminal  
hostname ABCDEFG  
snmp-server community ABCDEFG ro (Read Only)  
snmp-server community ABCDEFG rw (Read Write)  
end  
copy run start  

