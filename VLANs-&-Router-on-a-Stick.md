How to set up VLANs:
1. Set up a switch on each floor
2. On the switches, go to  Config>VLAN Database
3. Add the VLANs (ex:VLAN Number: 10 nameL ENG,VLAN Number: 20 Name: MKT VLAN Number: 30 Name: ACT)
4. Configure which ports are in which VLAN based on the number of PCs of a specific VLAN on the floor (FastEthernet 0/1 can be VLAN 10 (ENG),FastEthernet 0/2 can be VLAN 20 (MKT),FastEthernet 0/3 can be VLAN 30 (ACT))
5. Configure the Truck port to connect switches between floors. (GigabitEthernet 0/1 change to Trunk and add VLANs 10, 20, and 30 (leaving the other default VLANs checked is fine))
6. Repeat for the other LANS. Note: Top floor and bottom floor switches will have one less GigabitEthernet than the rest
7. Connect each PC to the switch in their respect VLAN FastEthernet port. 
8. Connect the switches to the respective VLAN  GigabitEthernet ports.

How to interconnect the VLANS?
* Create a router on a stick. 
* Make an open port on the top floor switch a Trunk connection
* Open CLI and type in "config terminal"
* Type in "interface [PORT]"
* Type "switchport trunk native vlan 10"
* Type "switchport nonegotiate"
* Type "exit"
* Connect the router into that port
* Check with pings