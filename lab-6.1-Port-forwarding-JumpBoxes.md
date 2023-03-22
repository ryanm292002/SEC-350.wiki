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








# reflection