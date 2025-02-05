* Like Cisco, you need to run `configure` before you are able to change anything
* You also have to `commit` and `save` after you finish your changes
* ALL INSTRUCTIONS BELOW ARE ASSUMED WITH CONFIGURE UNLESS STATED OTHERWISE
* VyOS also supports tab filling, so use it wisely

***

* For the hostname, run this
* `set system host-name HOSTNAME
* Commit and save
* To refresh the hostname, log out by using `exit` until you reach the login prompt

***

* To configure IPs, start by entering this command
* `show interfaces`
* IF ANY SHOW UP USING DHCP, USE THE FOLLOWING TO CLEAR IT! DHCP IS A NO NO HERE!
* `delete interfaces ethernet ethX address dhcp`
* Set a description for each interface
* `set interfaces ethernet ethX description DESCRIPTION`
* To actually give the interfaces IPs (CHECK THE ASSIGNED ADDRESSES)
* `set interfaces ethernet ethX address IP_ADDRESS/MASK`
* Commit and save before using `show interfaces` once more

***

* Now for DNS and gateway
* `set protocols static route 0.0.0.0/0 next-hop GATEWAY`
* `set system name-server DNS`
* Commit and save before trying to ping a website such as google.com

***

* Now to allow NAT and DNS to work, letting DMZ clients access the internet
* `set nat source rule 10 description "DESCRIPTION"`
* `set nat source rule 10 outbound-interface ethX` (USE WAN INTERFACE HERE)
* `set nat source rule 10 source address DMZ_NET_ID/MASK` (DMZ_NET_ID example: 172.16.50.0)
* `set nat source rule 10 translation address masquerade`
* Commit and save before using `show nat source rule 10` to check the rule
* That allows outbound IPs, but not DNS
* For DNS:
* `set service dns forwarding listen-address FW1_DMZ_INTERFACE_IP`
* `set service dns forwarding allow-from DMZ_NET_ID/MASK`
* `set service dns forwarding system`
* Commit and save before trying to ping a site like google.com from within the DMZ