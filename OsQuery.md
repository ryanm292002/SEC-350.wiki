![image](https://user-images.githubusercontent.com/71150667/221742604-224e4b5f-2e4c-4195-b373-e8d0052615be.png)



Configuration tasks
1. Install Osquery
2. Configure osqueryd
3. Configure osquery on wazuh



# Installing OsQuery on Ubuntu 
https://www.starwindsoftware.com/blog/how-to-install-and-use-osquery-on-ubuntu-and-linux-mint

1. `sudo apt-get update -y`
2. `export OSQUERY_KEY=1484120AC4E9F8A1A577AEEE97A80C63C9D8B80B`
3. `sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys $OSQUERY_KEY`
4. `sudo add-apt-repository 'deb [arch=amd64] https://pkg.osquery.io/deb deb main'`
5. `sudo apt-get update -y`
6. `sudo apt-get install osquery`

`sudo osqueryctl start osqueryd`
` sudo osqueryctl status osqueryd`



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


OsQueryi usage: <br>
![image](https://user-images.githubusercontent.com/71150667/218512406-f61de931-a14e-4e50-ba85-f548623da090.png)


# Using OsQuery with Wazuh:
https://documentation.wazuh.com/current/user-manual/capabilities/osquery.html <br>
https://unixcop.com/osquery-integration-with-wazuh/ <br>

- Enable osquery in wazuh gui manager. Settings > modules > turn osquery on

 **osqueryd config example, located in /etc/osquery/osquery.conf** <br>
`{` <br>
    `"options": {` <br>
        `"config_plugin": "filesystem",` <br>
        `"logger_plugin": "filesystem",` <br>
        `"utc": "true"` <br>
    `},` 
    `"schedule": {` 
        `"system_info": {` <br>
        `"query": "SELECT hostname, cpu_brand, physical_memory FROM system_info;",` <br>
        `"interval": 3600`  <br>
        `},` <br>
        `"high_load_average": {` <br>
        `"query": "SELECT period, average, '70%' AS 'threshold' FROM load_average WHERE period = '15m' AND average > '0.7';",` <br>
        `"interval": 900,` <br>
        `"description": "Report if load charge is over 70 percent."` <br>
        `},` <br>
        `"low_free_memory": {` <br>
        `"query": "SELECT memory_total, memory_free, CAST(memory_free AS real) / memory_total AS memory_free_perc, '10%' AS threshold FROM memory_info <br>WHERE memory_free_perc < 0.1;",`<br>
        `"interval": 1800,` <br>
        `"description": "Free RAM is under 10%."` <br>
        `}` <br>
    `},` <br>
    `"packs": {` <br>
        `"osquery-monitoring": "/opt/osquery/share/osquery/packs/osquery-monitoring.conf",` <br>
        `"incident-response": "/opt/osquery/share/osquery/packs/incident-response.conf",` <br>
        `"it-compliance": "/opt/osquery/share/osquery/packs/it-compliance.conf",` <br>
        `"vuln-management": "/opt/osquery/share/osquery/packs/vuln-management.conf",` <br>
        `"hardware-monitoring": "/opt/osquery/share/osquery/packs/hardware-monitoring.conf",` <br>
        `"ossec-rootkit": "/opt/osquery/share/osquery/packs/ossec-rootkit.conf"` <br>
    `}` <br>
`}` <br>


**Enable and start osqueryd <br>**
`osqueryctl enable osqueryd` <br>
`osqueryctl start osqueryd` <br>

**In agents.conf on wazuh gui in linux agent group**: add the osquery wodle/ change if ones already there
![image](https://user-images.githubusercontent.com/71150667/218524560-7461aa14-5da3-4eed-9ed3-93daf3ee79c6.png) <br>
**THEN DO on device you installed osquery on:** <br>
`osqueryctl start osqueryd` <br>
`systemctl restart wazuh-agent`

