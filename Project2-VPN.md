# VPN: Wire guard
Demo Video: [Wireguard demo](https://drive.google.com/file/d/1qobwQqiaLMGqzgNe51pBLEwnQasJ2jPS/view?usp=sharing)

## links/help:
https://www.youtube.com/watch?v=ZMqUyu53PbA <br>
https://www.youtube.com/watch?v=u8w6jIdU39s <br>
https://superuser.com/questions/1720226/why-cant-i-rdp-into-my-devices-behind-my-router-with-my-wireguard-tunnel-up <br>
Joey Taubert's advice helped me setup the VPN <br>
(https://www.wireguard.com/install/)


## Firewall additions (both edge and fw-mgmt):

EDGE

NAT <br>
`set nat destination rule 33 destination port 33333` <br>
`set nat destination rule 33 inbound-interface eth0` <br>
`set nat destination rule 33 protocol udp` <br>
`set nat destination rule 33 translation address 172.16.50.4` <br>
`set nat destination rule 33 translation port 33333`

WAN-to-DMZ <br>
set firewall name WAN-to-DMZ rule 33 action accept
set firewall name WAN-to-DMZ rule 33 desctiption "Allow 33333/udp"
set firewall name WAN-to-DMZ rule 33 destination address 172.16.50.4
set firewall name WAN-to-DMZ rule 33 destination port 33333
set firewall name WAN-to-DMZ rule 33 protocol udp

fw-mgmt
(change LAN-to-MGMT)
![image](https://user-images.githubusercontent.com/71150667/229826797-846cf934-1319-4827-9409-61a96034602e.png)



## Wire guard Server setup: <br>
- I set my server up on jump-ryan (172.16.50.4)

1. Rule 999 (allow internet to jump, delete after step 2) <br>
`set firewall name DMZ-to-WAN rule 999 action accept` <br>
`set firewall name DMZ-to-WAN rule 999 source address 172.16.50.4`<br>

2. Install Necessary packages
`sudo apt install iptables net-tools wireguard`

3. Generate keys (move to root user)
`cd /etc/wireguard` <br>
`wg genkey | tee privkey-srv | wg pubkey > pubkey-srv`

4. Make/ edit config file (/etc/wireguard/wg0.conf)

`[Interface]` <br>
`Address = 192.168.0.10/24` <br>
`SaveConfig = true` <br>
`PreUp = iptables -t nat -A PREROUTING -p tcp -d 192.168.0.10 --dport 3389 -j DNAT --to-destination 172.16.200.11:3389` <br>
`PreUp = iptables -t nat -A POSTROUTING -o ens160 -j MASQUERADE` <br>
`PostDown = iptables -t nat -D POSTROUTING -o ens160 -j MASQUERADE` <br>
`PostDown = iptables -t nat -D PREROUTING -p tcp -d 192.168.0.10 --dport 3389 -j DNAT --to-destination 172.16.200.11:3389` <br>
`ListenPort = 33333` <br>
`PrivateKey = [Hidden]`

`[Peer] ` <br>
`Publickey =  J+tPQSJp8MHAFI+1mUGr4OLyuN2+64xMffSxQnSzo3c=` <br>
`AllowedIPs = 192.168.0.20/32`

5. Allow routing through tunnel <br>
`nano /etc/sysctl.conf` <br>
Uncomment `#net.ipv4.ip_forward=1`

7. Change permissions

`chmod 600 privkey-srv ` <br>
`chmod 600 wg0.conf` <br>
`chmod 644 pubkey-srv`

8. Start the vpn

`systemctl start wg-quick@wg0` <br>
`systemctl enable wg-quick@wg0` <br>
`systemctl status wg-quick@wg0`

save: `wg-quick save wg0`

9. Check the vpn is up

`wg`

10. Set pubkey to ip of client

`wg set wg0 peer J+tPQSJp8MHAFI+1mUGr4OLyuN2+64xMffSxQnSzo3c= allowed-ips 192.168.0.20`


## Client setup

setup on traveler-ryan (10.0.17.29)

1. download client

[Link
](https://www.wireguard.com/install/)

2. Open wireguard client, create new empty tunnel

3. Right click on your vpn, edit tunnel, add following configuration: <br>
[Interface] <br>
PrivateKey = (hidden) <br>
Address = 192.168.0.20/24

[Peer] <br>
PublicKey = piir0lD3Pvp5/IBh63MNmjO2AmsWQivvOoqj/9i7RRE= <br>
AllowedIPs = 192.168.0.10/32 <br>
Endpoint = 10.0.17.129:33333




At this point in the project. The vpn tunnel works, on Traveler (192.168.0.20) I can ping 192.168.0.10. It also shows that a hand shake is done between two devices. What I cant figure out is the RDP to mgmt02 from traveler through the vpn. I must have some setting off, or rules that are overriding that is preventing me from rdping.






