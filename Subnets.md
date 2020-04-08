Determine how many subnets you need. Use this table for reference to find the cidr notation. 
![](https://www.nhgeorgia.com/Portals/53/subnet_chart%20(1).png?ver=2016-11-14-094208-293)
Then determine the IP addresses based on the subnet masks.

For example, a /24 network has the mask of 255.255.255.0. This translates to 11111111.11111111.11111111.00000000 in binary.

Let's say we're assigned the IP address 192.168.10.0/24

The network for this IP is 192.168.10.0 The broadcast would be 192.168.10.255 or all bits turned on. The first usable IP would be 192.168.10.1 and the last usable IP would be 192.168.10.254. 