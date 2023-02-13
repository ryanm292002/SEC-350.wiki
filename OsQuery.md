# Installing OsQuery on Rocky Linux 8 through yum repository

link used : https://kifarunix.com/install-osquery-on-rocky-linux-8/


adds the yum repository
1. `curl -L https://pkg.osquery.io/rpm/GPG | sudo tee /etc/pki/rpm-gpg/RPM-GPG-KEY-osquery`

2. `dnf config-manager --add-repo https://pkg.osquery.io/rpm/osquery-s3-rpm.repo`

installs osquery yum repo
3. `dnf repolist | grep osquery`

this command actually installs OsQuery
4. `dnf --enablerepo osquery-s3-rpm-repo install osquery -y`

3 major components of osquery:
osqueryctl – This is an osquery helper script
osqueryd – is an osquery daemon for scheduling queries and recording the changes in OS
osqueryi – is an osquery interactive shell. 

In order to control the osquery:
`osqueryctl start osqueryd`
`osqueryctl stop osqueryd`
`osqueryctl restart osqueryd`

