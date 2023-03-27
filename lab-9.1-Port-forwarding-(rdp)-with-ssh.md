Goal: ssh from travler into jump box then ssh forwards RDP to mgmt02

1. Enable rdp on target host (mgmt02) 

2. Create firewall rules to allow rdp connections from jump box (LAN) to MGMT02 (MGMT) also ssh connections from travler to jumpbox

3.  Invoke an SSH connection from traveler to jump such that RDP connections in that tunnel are redirected to mgmt02

`ssh -N -L 127.0.0.01:13389:172.16.200.11:3389 ryan@10.0.17.129`

Command breakdown:
ssh: This is the command to start an SSH session.

`-N`: This option tells SSH not to execute a remote command, which means that only the tunnel will be created.

`-L`: This option specifies that a local port will be forwarded to a remote host and port.

`127.0.0.1:13389`: This specifies the local port number (13389) and IP address (127.0.0.1) to bind the tunnel to.

`172.16.200.11:3389`: This specifies the remote port number (3389) and IP address (172.16.200.11) to forward traffic to.

`ryan@10.0.17.129`: This specifies the username (ryan) and remote host IP address (10.0.17.129) to connect to via SSH.