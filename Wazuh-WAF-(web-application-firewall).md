- We used mod_security as the firewall for the wazuh setup

- Command for installing mod_security: <br>
`sudo yum install mod_security mod_security_crs php php-common php-opcache php-cli php-gd php-curl php-mysqlnd -y`

- Checking for installation of mod security <br> 
1: `sudo httpd -M | grep security2` <br>
2: `cat error_log | grep ModSecurity`

- Simple php webshell to install on webserver to execute commands such as cat /etc/passwd or ifconfig :  <br> https://gist.github.com/joswr1ght/22f40787de19d80d110b37fb79ac3985

- Since the webserver is setup as an agent in wazuh, a notification will pop up in wazuh that shows cat /etc/passwd was ran on the webshell




