- adduser ryan
- on ubuntu: sudo usermod -aG sudo ryan
- on centos/rocky: usermod -aG wheel username

hostname: sudo hostnamectl set-hostname 'hostname'


VYOS:

commands:

configure <br>
set system host-name fw-nameofdevices <br>
commit <br>
save <br>
'exit'  #exits out of configure mode (like conf-t in cisco) <br>
show interfaces <br>
'delete interfaces ethernet eth1 address dhcp <br>
set interfaces ethernet eth0 description SEC350-WAN <br> 
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2 #sets default gateway <br>

set system name-server 'address' 

 