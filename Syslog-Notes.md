* Install rsyslog on all machines, both logging server and client servers
* On the logging server, use firewall-cmd to open port 514 for UDP and TCP
* `sudo firewall-cmd --allow-port=514/udp --permanent`
* `sudo firewall-cmd --allow-port=514/tcp --permanent`
* `sudo firewall-cmd --reload`
* Use systemctl to "enable" the rsyslog service on both machines to make sure it starts on boot
* `sudo systemctl enable rsyslog`
* ![image](https://github.com/user-attachments/assets/1085fa18-821c-4498-a038-c9d00c70a1e9)
* Uncomment these lines on the logging server to allow the clients to send logs
* /etc/rsyslog.conf
* Use systemctl to restart rsyslog to apply these changes

***

* On the clients, go to (or make) /etc/rsyslog.d/sec350.conf and add the following
* `user.notice @"server_ip_here"`
* This lets the clients send UDP logging data to the server
* Use systemctl to restart rsyslog on the clients

***

* To test if it is working, use the following to send a log message from a client to the server
* `logger -t test TESTFROMCLIENTTOSERVER`
* Change the message if needed
* On the server, check the file /var/log/messages using this command
* `sudo tail /var/log/messages`
* It should list the test message from each client