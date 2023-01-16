- adduser ryan
- on ubuntu: sudo usermod -aG sudo ryan
- on centos/rocky: usermod -aG wheel username

hostname: sudo hostnamectl set-hostname 'hostname'


VYOS:

commands:

configure'
set system host-name fw-nameofdevices'
commit'
save'
'exit'  #exits out of configure mode (like conf-t in cisco)'
show interfaces'
'delete interfaces ethernet eth1 address dhcp'
set interfaces ethernet eth0 description SEC350-WAN'
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2 #sets default gateway '

set system name-server 'address'' 

 