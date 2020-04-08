Assign IP addresses to all the PCs and connected routers.

* Open R1 or similar router 1. 
* Click  on CLI and type "enable"
* Type "config terminal"
* The prompt should look something like "R1(config)#"
* Type in "ip route [IP passing through] [SUBNET MASK] [NETWORK IP]" 
* Example: "ip route 192.168.30.0 255.255.255.0 10.10.20.2"
* Repeat for all hops connected to the router
* Repeat on all Routers

To check if everything is correct:
* Type "exit"
* Type "show ip router"