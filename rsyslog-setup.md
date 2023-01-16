rsyslog
on log server:

sudo yum install rsyslog
systemctl start rsyslog
allow ports in the firewall:
firewall-cmd --permanent --zone=public --add-port=514/tcp
uncomment UDP syslog reception
uncomment TCP syslog reception
check for 514 open port netstat -tupan | grep 514

on server you want to log:

sudo yum install rsyslog
user.notice @172.16.50.5
sudo tail /var/log/messages

