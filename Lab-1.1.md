* VyOS is expensive as heck and is free if you can compile an ISO... So don't
* rw1-reece IP: 10.0.17.35/24
* fw1-reece IPs: eth0(WAN) 10.0.17.135/24, eth1(DMZ) 172.16.50.2/29, eth2(LAN) 172.16.150.2/24
* In VyOS, use `configure` to configure settings, and use `commit` and `save` to save changes
* If a command doesn't work outside `configure`, try it in `configure`
* Web01-reece IP: 172.16.50.3/29
* `/etc/sysconfig/network-scripts/ifcfg-ens192` is the network config location
* `nmtui` exists... USE IT! ITS NICE!
* 172.16.50.7 is the DMZ broadcast address... Its a small world
* `configure`
* `set nat source rule 10 description "NAT FROM DMZ to WAN"`
* `set nat source rule 10 outbound-interface eth0`
* `set nat source rule 10 source address 172.16.50.0/29`
* `set nat source rule 10 translation address masquerade`
* `commit`
* `save`
* For getting NAT to work from the DMZ
* ![image](https://github.com/user-attachments/assets/aa594971-0cad-461a-adc5-2c9dd2dc9ec3)
* For getting DNS to work from the DMZ (Adjust IP accordingly)
* log01-reece IP: 172.16.50.5/29
* Cent-OS uses yum as a package manager
* `sudo systemctl enable "service"` to start a service on boot (Like httpd)
* `sudo firewall-cmd --add-port=80/tcp` to add a port to the firewall (Do `--reload` after to apply the changes)
* `logger -t test "TESTMESSAGE"` to send a test log to the logging server

