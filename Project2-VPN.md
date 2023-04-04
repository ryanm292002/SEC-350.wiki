# VPN: Wire guard
Demo Video: [Wireguard demo](https://drive.google.com/file/d/1qobwQqiaLMGqzgNe51pBLEwnQasJ2jPS/view?usp=sharing)

## links/help:
https://www.youtube.com/watch?v=ZMqUyu53PbA <br>
https://www.youtube.com/watch?v=u8w6jIdU39s <br>
https://superuser.com/questions/1720226/why-cant-i-rdp-into-my-devices-behind-my-router-with-my-wireguard-tunnel-up <br>
Joey Taubert's advice helped me setup the VPN <br>
(https://www.wireguard.com/install/)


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

[Interface]
Address = 192.168.0.10/24
SaveConfig = true
PreUp = iptables -t nat -A PREROUTING -p tcp -d 192.168.0.10 --dport 3389 -j DNAT --to-destination 172.16.200.11:3389
PreUp = iptables -t nat -A POSTROUTING -o ens160 -j MASQUERADE
PostDown = iptables -t nat -D POSTROUTING -o ens160 -j MASQUERADE
PostDown = iptables -t nat -D PREROUTING -p tcp -d 192.168.0.10 --dport 3389 -j DNAT --to-destination 172.16.200.11:3389
ListenPort = 33333
PrivateKey = [Hidden]

[Peer] 
Publickey =  J+tPQSJp8MHAFI+1mUGr4OLyuN2+64xMffSxQnSzo3c=
Preup









