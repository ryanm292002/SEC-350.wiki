- adduser ryan
- on ubuntu: sudo usermod -aG sudo ryan
- on centos/rocky: usermod -aG wheel username

hostname: sudo hostnamectl set-hostname 'hostname'


# VYOS:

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


# configuring nat on vyos
configure
set nat source rule 10 description "NAT FROM DMZ to WAN"
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
commit
save
 
# configure dns forwarding on vyos
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding allow-from 172.16.50.0/29 
set service dns forwarding system
commit 
save


#  rsyslog 

on log server:
- sudo yum install rsyslog
- systemctl start rsyslog
- allow ports in the firewall:
- firewall-cmd --permanent --zone=public --add-port=514/tcp
- uncomment UDP syslog reception
- uncomment TCP syslog reception 

check for 514 open port
netstat -tupan | grep 514

on server you want to log:
- sudo yum install rsyslog
- user.notice @172.16.50.5

sudo tail /var/log/messages 
