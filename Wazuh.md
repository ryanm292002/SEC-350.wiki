Wazuh is a modern logging system that installs agents on systems and through a gui you can control/manage all your separately installed nodes from one dashboard

- Install wazuh (ubuntu) : `curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a`

- **wazuh password** is shown right at the end of the installation message

- once wazuh is installed and running take note of the servers ip that wazuh is running on, on a separate workstation with a browser go to the ip of the wazuh server, which will bring you to the wazuh dashboard

- Deploying an agent is easy, you just need the build, Os, ip and then run a couple commands that wazuh gives you to run. 

- where logs are located on agents: ![image](https://user-images.githubusercontent.com/71150667/216888148-65e5c061-0672-43b8-b297-86d73247ea4b.png)