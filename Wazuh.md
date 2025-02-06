* To install the server, run these commands:
* `curl -sO https://packages.wazuh.com/4.7/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i`
* The -i is to ignore the minimum requirements (These VMs are like virtual potatoes and are slow)
* It takes a bit to run, but once it says to visit the Wazuh dashboard, SAVE THE PASSWORD! IT CANNOT BE CHANGED FOR NOW, AND IT IS A LONG ONE! SAVE IT TO A PASSWORD MANAGER SO IT IS NOT FORGOTTEN!
* Create a group (Management -> Administration -> Groups) called Linux
* Then go to Agents. It should prompt you to create one immediately
* For web01, choose RPM amd64 (Or Redhat/CentOS), set 172.16.200.10 as the server address, and add it to the Linux group
* Copy the command it gives and run it on web01 (COPY AND PASTE WITH SSH TO SAVE YOUR SANITY). Wait for it to finish, then run:
* `sudo systemctl daemon-reload`
* `sudo systemctl enable wazuh-agent`
* `sudo systemctl start wazuh-agent`
* Afterwards, check the Wazuh dashboard for the new agent `web01-name`
* The "tactics" tab for events is... Mildly humorous
* Agent and manager data is located at /var/ossec (Requires root to modify or view, use sudo -i)
* Agent and manager config is at /var/ossec/etc/ossec.conf