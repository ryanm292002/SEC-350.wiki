# Lab: setting up jumpbox and configuring port forwarding.


## Removing Static Route
1. rw01 has to much info about dmz network, mask Prescence of dmz network with NAT destination rules 

DELETE dmz static route from rw01  (on wan):
<br> `sudo ip route show`
<br> `sudo ip route del 172.16.50.0/29 via 10.0.17.129 dev ens160`
<br> `ip route`
<br> `sudo ip route show`  (or just ip route)

## Setup port forwarding (any port 80 traffic coming through eth0/wan interface is forwarded to web01:

- destination port is port being recieved by eth0
<br> - inbound interface is WAN interface
<br> - Translation address/port is web01

on fw01:
<br> `configure`
<br> `show nat source`
<br> `set nat destination rule 10 description "HTTP->WEB01"`
<br> `set nat destination rule 10 destination port 80`
<br> `set nat destination rule 10 inbound-interface eth0`
<br> `set nat destination rule 10 protocol tcp`
<br> `set nat destination rule 10 translation address 172.16.50.3`
<br> `set nat destination rule 10 translation port 80`
<br> `commit`
<br> `save`

Test by entering fw wan interface in browser or curl, should see webserver

`curl http://10.0.17.129`


## Adjusting ssh 

onfw01:
<br> `set service ssh listen-address 172.16.150.2`
<br> `del service ssh listen-address 0.0.0.0`

ssh wan to jump:
<br> `set nat destination rule 20 destination port 22`
<br> `set nat destination rule 20 inbound-interface eth0`
<br> `set nat destination rule 20 protocol tcp`
<br> `set nat destination rule 20 translation address 172.16.50.4`
<br> `set nat destination rule 20 translation port 22`
<br> `set nat destination rule 20 description WAN->JUMP`

ssh WAN-to-DMZ:
<br> `set firewall name WAN-to-DMZ rule 20 action 'accept'`
<br> `set firewall name WAN-to-DMZ rule 20 description 'Allow SSH from WAN to DMZ'`
<br> `set firewall name WAN-to-DMZ rule 20 destination address '172.16.50.4'`
<br> `set firewall name WAN-to-DMZ rule 20 destination port 22`
<br> `set firewall name WAN-to-DMZ rule 20 protocol 'tcp'`


## Jumpbox setup
- A jumpbox is a system that exposes services such as SSH, RDP or VPN on a network. Its mostly found within a DMZ network. It is commonly used to provide secure access to a private network from a public network, such as the Internet. It involves the use of a single, secure machine to access multiple, otherwise unsecured machines. Jumpbox is an important tool for cyber security and can help protect a system from malicious access.

netplan network setup:
<br>`ls /etc/netplan`
<br>`sudo cat /etc/netplan/00-installer-config.yaml`
`sudo nano /etc/netplan/00-installer-config.yaml`
  `change text inside nano to...`
  `network:`
    `version: 2`
    `renderer: networkd`
    `ethernets:`
       `ens160:`
          `dhcp4: false`
          `addresses: [172.16.50.4/29]`
          `gateway4: 172.16.50.2`
          `nameservers: `
            `addresses: [172.16.200.11]`

`(save exit)`

`sudo netplan apply`
`sudo passwd champuser`
`ip a`
`ping -c1 172.16.50.2`
`curl 172.16.50.3`


# reflection