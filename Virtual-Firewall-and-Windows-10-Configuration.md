In this lab we set up a Virtual Firewall and configured windows 10. 


FW01 needed to be configured to work properly. The first step was to change the network adapter in Vshpere settings.


***


Next we needed to set up the interface IP address. 

* To do this we Select 1 to pick WAN interface.
* Then don't use DHCP for WAN IPv4B address.
* Use a 24 bit subnet mask.
* For your WAN, the upstream gateway is 10.0.17.2 (in this senerio)
* Don't use IPv6 press ENTER to skip

***

Next we need to configure the other Interface IP address.

* Select 2 to pick LAN interface
* Not using DHCP in this lab
* The LAN address was 10.0.5.2.
* Use 24 bit subnet mask
* No upstream LAN gateway
* No DHCP
* No IPv6
* No LAN DHCP Server
* And finally do not revert to HTTP.


***

In order to test the site you need to use a VM inside on Vshpere since it's on the same network.



***

**Importance of default gateway.**

* The default gateway connects the local network to the internet. It also can help with Data routing which directs packets to the intended destination outside the local network with a process called routing.




***
**Other notes **

Pfsense was a software I was unfamiliar with but now I know that it’s essentially the firewall and when doing changes it’s important to restart it.


**Upstream gateway **

*The upstream gateway refers to a network device or router that connects to a different network segment. It’s often used with WAN interfaces and serves as a point through which traffic flows from a local network to another network (usually the internet)
