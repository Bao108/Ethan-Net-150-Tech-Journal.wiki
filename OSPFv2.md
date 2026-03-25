# OSPFv2
---------------------------------------------------
Open Shortest Path First (OSPF) protocol to determine the best path for data

----------------------------------------------------
Commands steps & format:

Step 1.  `en` (enable)

Step 2.  `conf t` (configure terminal)

Step 3.  `router ospf 1`

Step 4.  `Network <IP address of network or router network>` `<wildcard>` `<area[num]>`

Tip: The wildcard is the opposite of a subnet mask, where it uses 0-bits to indicate the network ID and 1-bits to indicate an ignoring bit 

ex. Subnet mask /24 wildcard would be 0.0.0.255, and this is because x.x.x.0 is being used except for 1

ex2. Subnet mask /17 wildcard would be 0.0.127.255, and this is because x.x.0.0 is being used except for 2 

-----------------------------------------------------------------------------------------------------
## Verifying
`show ip ospf neighbor` in enable mode, and this displays the devices directly connected to you

`show ip route ospf` in enable mode, this will display all the OSPF routes in the table and also the second number after the `/` in the square brackets indicates the **_OSPF cost_**

`show ip ospf <process ID number>` in enable mode, this shows the RID (Router ID), interfaces, and the number of LSAs.

-------------------------------------------------------------------------------------------------
## Cost

The `**cost**` in OSPF is a metric that is used to determine the most efficient path for the data to get to its destination

Lower cost means higher bandwidth, allowing for better speeds

High cost means lower bandwidth, making the data travel slow (inefficient)

--------------------------------------------------------------------------------------------------------
## LSA

link-state advertisements (LSAs); this is similar to a broadcast. All of the LSAs are sent around until every device has all LSAs (LSA-flooding). These LSAs are used by the router to build the link-state database (LSDB)




