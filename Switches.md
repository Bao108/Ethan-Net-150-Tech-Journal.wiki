# Switch CLI

## MAC-address-table
Step 1. en (enable)

Step 2. conf t (configure terminal)

Step 3. `show mac-address-table` 

displays the computers' MAC addresses that are connected to the switch, the type it's assigned as _DYNAMIC_, automatically assigned, and _STATIC_ meaning _manually assigned_, specific port on the switch they're connected to, and the VLAN segment. 

-----------------------------------------------------------------------------------

## Hostname

Changes the name of the switch

Step 1. en (enable)

Step 2. conf t (configure terminal)

Step 3. `hostname` [name] 

-------------------------------------------------------------------------------------

## Enable Secret (Setting a password)

Step 1. conf t (configure terminal)

Command to set up the _password_ on switches:

`enable secret` [**password**]



Log in through the _console port_ number:

`line console` [**console port number**]

---------------------------------------------------------------------

## Virtual terminal connections range 

Define the range of logical ports

`line vty` [range] 

ex. line vty 0 15 (allows for 16 connections)

----------------------------------------------------------------------------

## Setting IP address for VLAN

Step 1. en (enable)

Step 2. conf t (configure terminal)

Step 3. `int VLAN [number]`

Step 4. `ip address` `VLAN ip address` `subnet mask`

Step 5. `no shut`

Step 6. `copy running-config startup-config` (NVRAM saves data on the switch and is non-volatile) 

**Verifying**

`sh interface VLAN [num]` (shows if it's up or down)

`sh int fa[port number]` (shows a specific port status)

`sh run` (view the running configuration for the switch)

`sh startup-config` (display the startup configuration)

`sh vlan` (verify name, status, and ports that have been defined for the switch)



---------------------------------------------------------------------------------

## VLAN naming

Step 1. `conf t`

Step 2. `vlan [num]`

Step 3. `name` [name assigned to VLAN number] or `show vlan id` [num]

---------------------------------------------------------------------------------------

## Assigning ports to VLANs (Access Port Config)

Step 1. `conf t`

Step 2. `int fa`[port number] **OR** `int range fa`[port number], [port number], [port number] **OR** `int range fa` [port number] - [port number]

Step 3. `switchport mode access`

Step 4. `switchport access vlan` [num]

Step 5. `end`

Step 6. `show vlan brief` 

-------------------------------
## Trunk porting

Step 1. `conf t`

Step 2. `int gi`[port number] 

Step 3. `switchport mode trunk`

Step 4. `switchport trunk allowed vlan` [num, num, num, etc]

---------------------------------------------------------------

### Interface range (connecting multiple trunk ports)

Step 1. `conf t`

Step 2. `interface range gi`[port number] - [number it goes up to]

__ex.__ int range gi0/1 - 2



Step 3. `switchport mode trunk`


Step 4. `switchport trunk allowed vlan`[num,num,etc]

