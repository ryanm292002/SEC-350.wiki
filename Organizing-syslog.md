Change password on vyos (be in configuration, do commit/save): <br>
`set system login user [username] authentication plaintext-password [password]` <br>
<br>
logger allows you to make a log <br>
`logger -t SEC350 Testing web01->log01 rsyslog configuration `

<br>

change syslog host on vyos <br> 
`set system syslog host 172.16.50.5 facility authpriv level info `(sends authentication msgs to 172.16.50.5)
<br> <br>
custom rsyslog configuration file: https://github.com/ryanm292002/SEC-350/blob/main/03-sec350.conf