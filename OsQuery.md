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


# Using OsQuery with Wazuh:
https://documentation.wazuh.com/current/user-manual/capabilities/osquery.html

- Put this custom config into /etc/osquery/osquery.conf <br>
`{`
    `"options": {`
        `"config_plugin": "filesystem",`
        `"logger_plugin": "filesystem",`
        `"utc": "true"`
    `},`

    `"schedule": {`
        `"system_info": {`
        `"query": "SELECT hostname, cpu_brand, physical_memory FROM system_info;",`
        `"interval": 3600`
        `},`
        `"high_load_average": {`
        `"query": "SELECT period, average, '70%' AS 'threshold' FROM load_average WHERE period = '15m' AND average > '0.7';",`
        `"interval": 900,`
        `"description": "Report if load charge is over 70 percent."`
        `},`
        `"low_free_memory": {`
        `"query": "SELECT memory_total, memory_free, CAST(memory_free AS real) / memory_total AS memory_free_perc, '10%' AS threshold FROM memory_info WHERE memory_free_perc < 0.1;",`
        `"interval": 1800,`
        `"description": "Free RAM is under 10%."`
        `}`
    `},`

    `"packs": {`
        `"osquery-monitoring": "/opt/osquery/share/osquery/packs/osquery-monitoring.conf",`
        `"incident-response": "/opt/osquery/share/osquery/packs/incident-response.conf",`
        `"it-compliance": "/opt/osquery/share/osquery/packs/it-compliance.conf",`
        `"vuln-management": "/opt/osquery/share/osquery/packs/vuln-management.conf",`
        `"hardware-monitoring": "/opt/osquery/share/osquery/packs/hardware-monitoring.conf",`
        `"ossec-rootkit": "/opt/osquery/share/osquery/packs/ossec-rootkit.conf"`
    `}`
`}`





