# Installing OsQuery on Rocky Linux 8 through yum repository

link used : https://kifarunix.com/install-osquery-on-rocky-linux-8/


Adds the yum repository <br>
1. `curl -L https://pkg.osquery.io/rpm/GPG | sudo tee /etc/pki/rpm-gpg/RPM-GPG-KEY-osquery`

2. `dnf config-manager --add-repo https://pkg.osquery.io/rpm/osquery-s3-rpm.repo`

checks for osquery yum repo <br>
3. `dnf repolist | grep osquery`

This command actually installs OsQuery <br>
4. `dnf --enablerepo osquery-s3-rpm-repo install osquery -y`


# Using OsQuery:
3 major components of osquery: <br>
osqueryctl – This is an osquery helper script <br>
osqueryd – is an osquery daemon for scheduling queries and recording the changes in OS <br>
osqueryi – is an osquery interactive shell. <br>

In order to control the osquery: <br>
`osqueryctl start osqueryd` <br>
`osqueryctl stop osqueryd` <br>
`osqueryctl restart osqueryd` <br>
`osqueryctl status osqueryd` <br>

<br> osqueryi = standalone mode, osqueryd = actual service

in order for service to work have to make this directory: <br>
`cp /usr/share/osquery/osquery.example.conf /etc/osquery/osquery.conf`


OsQueryi usage: <br>
![image](https://user-images.githubusercontent.com/71150667/218512406-f61de931-a14e-4e50-ba85-f548623da090.png)


# Using OsQueryi (shell) with Wazuh:
https://documentation.wazuh.com/current/user-manual/capabilities/osquery.html




