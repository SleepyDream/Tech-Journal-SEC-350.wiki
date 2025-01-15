* VyOS is expensive as heck and is free if you can compile an ISO... So don't
* rw1-reece IP: 10.0.17.35/24
* fw1-reece IPs: eth0(WAN) 10.0.17.135/24, eth1(DMZ) 172.16.50.2/29, eth2(LAN) 172.16.150.2/24
* In VyOS, use `configure` to configure settings, and use `commit` and `save` to save changes
* If a command doesn't work outside `configure`, try it in `configure`
* Web01-reece IP: 172.16.50.3/29
* `/etc/sysconfig/network-scripts/ifcfg-ens192` is the network config location
* `nmtui` exists... USE IT! ITS NICE!