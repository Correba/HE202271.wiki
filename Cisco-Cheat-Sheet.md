# Router IP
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
  
exit  
  
end  
copy run start  
