installation starts by downloading and running the installation assistant:

'''curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a'''

make sure to note down the provided password in order to access the console

then go to https://<wazuh-dashboard-ip> 

wazuh agents are divided into groups, creating different groups for different types of systems or different monitoring needs is recomended, the wazuh dashboard will provide instructions for deploying an agent to a device

once deployed, wazuh will monitor agents and collect logs on their use