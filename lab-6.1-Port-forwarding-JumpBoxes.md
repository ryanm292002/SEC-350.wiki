# Lab: setting up jumpbox and configuring port forwarding. Password less ssh from roadwarrior to jumpbox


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

## Keygen on roadwarrior 
`ssh-keygen -C "rw01 keys"`

moved keys to folder called: `/home/ryan/keys/jump-ryan.pub`

## Jumpbox setup
- A jumpbox is a system that exposes services such as SSH, RDP or VPN on a network. Its mostly found within a DMZ network. It is commonly used to provide secure access to a private network from a public network, such as the Internet. It involves the use of a single, secure machine to access multiple, otherwise unsecured machines. Jumpbox is an important tool for cyber security and can help protect a system from malicious access.

**netplan network setup:**
<br>`ls /etc/netplan`
<br>`sudo cat /etc/netplan/00-installer-config.yaml`
<br>`sudo nano /etc/netplan/00-installer-config.yaml`
<br>  `change text inside nano to...`
<br>  `network:`
<br>    `version: 2`
<br>    `renderer: networkd`
<br>    `ethernets:`
<br>       `ens160:`
<br>          `dhcp4: false`
<br>          `addresses: [172.16.50.4/29]`
<br>          `gateway4: 172.16.50.2`
<br>          `nameservers: `
<br>            `addresses: [172.16.200.11]`

`(save exit)`

<br>`sudo netplan apply`
<br>`sudo passwd champuser`
<br>`ip a`
<br>`ping -c1 172.16.50.2`
<br>`curl 172.16.50.3`

**create named user:**
<br>`Sudo adduser ryan`
<br>`Sudo usermod -aG sudo ryan`
<br>`Sudo reboot`

**Make jumpuser and ssh folder for keys**
<br>`sudo useradd -mk /etc/skel -s /bin/bash -d /home/ryan-jump ryan-jump`
<br>`Sudo -i`
<br>`Cd /home/ryan-jump`
<br>`Mkdir .ssh`

**Move pub key from road warrior to jump**
<br>`sftp ryan@10.0.17.29:/home/ryan/keys/jump-ryan.pub jump-ryan.pub`
<br>`scp ./jump-ryan.pub ryan@172.16.50.4:`

**Proper permissions for key**
<br>`sudo -i`
<br>`cd /home/ryan/`
<br>`cat jump-ryan.pub > /home/ryan-jump/.ssh/authorized_keys`
<br>`chown ryan-jump:ryan-jump -R /home/ryan-jump/.ssh/`

**Wazuh agent setup on jump:**
<br>`curl -so wazuh-agent-4.3.10.deb https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.3.10-1_amd64.deb `
<br>`sudo WAZUH_MANAGER='172.16.200.10' WAZUH_AGENT_GROUP='linux' dpkg -i ./wazuh-agent-4.3.10.deb`
<br>`sudo systemctl daemon-reload`
<br>`sudo systemctl enable wazuh-agent`
<br>`sudo systemctl start wazuh-agent`



# reflection
This lab wasnt relatively too bad. The part I had most trouble with was the passwordless ssh from rw to jump. The important thing is setting the proper permissions for key and using useradd instead of adduser for jump users. 