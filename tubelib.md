## Tubelib Pusher, Distributor, Tubes

The Pusher is a pulling/pushing node, moving items from one inventory node to another (e.g. chests).
The standard Pusher moves one item every 2 seconds. The fast Pusher will move one item every second.

The simplest arrangement with a pusher is:

[[/images/tutorial01.png|pusher with chest]]

Start the Pusher with a right-click. It shows the state 'running' as infotext.
The Pusher moves items from left to right (IN to OUT).
If the source chest is empty, the Pusher goes into 'standby' state for some seconds. If the destination
chest is full, the Pusher goes into 'blocked' state.
All states can be read by means of the SmartLine Controller (see chap...)


For larger distances Tubes are used.

[[/images/tutorial02.png|pusher with tubes]]

Tubes allow the connection of two nodes. Tube forks are not possible. You have to use chests or other inventory nodes as hubs to build more complex structures. Tubes for itself are passive. But Tubes can be used in both direction at the same time. The maximum tube length is limited to 100 nodes.  
**"Straight ahead tubes" can be placed with the help of the "sneak" button.**  
This is required to pass through chests or other nodes without being contacted.


For sorting tasks Distributors are used.

[[/images/tutorial03.png|pusher with distributor]]

The Distributor works as filter and pusher. It allows to divide and distribute incoming items into 4 tube channels. The channels can be switched on/off and individually configured with up to 20 items per channel. The filter passes the configured items and restrains all others. 


[[/images/tutorial04.png|distributor1]]

Here 3 ports for red, blue and green wool are used. The color of the port correspond to the color of the output sides.
Unused output sided (here green), top and bottom sides can be used as inputs.

To increase the throughput, one item can be added several times (blue wool) to a filter. But also different items can be used to configure one filter (yellow). 
Unconfigured but activated filters are used for items, which do not fit to all other filters.
If the Distributor can’t push an item into a node with an inventory (such as a chest) because that inventory is full, 
but there is one open and unconfigured output, it will use this output port.


[[/images/tutorial05.png|distributor2]]


## Tubelib Button/Switch, Lamp

All Tubelib nodes, which can be controlled, obtain a unique number which is shown as node infotext.
This number is used as destination address for commands.

[[/images/tutorial06.png|infotext]]

The Button/Switch is a simple communication node to switch on/off other nodes by means of commands.
To switch the Pusher on/off, the number (here 0407) has to be entered into the Button formspec.
(Don't forget the leading zeros!)

[[/images/tutorial07.png|button]]

This node can be configured as button or as switch. For the button configuration, times between 2 to 16 seconds are possible. 
You can control several nodes by means of one button. In this case all numbers with blanks in between have to be entered.

[[/images/tutorial08.png|button]]


The Lamp can be switched on/off by means of the right-clicks or by means of messages commands from a Button/Switch or any other command sending node.

[[/images/tutorial09.png|lamp]]

[[back|Home]]


## Tubelib Forceload Block
The Forceload Block keeps the corresponding area loaded and the machines operational as far as the player is logged in. If the player leaves the game, all areas will be unloaded.

[[/images/forceload.png|forceload]]

The maximum number of Forceload Blocks per player is configurable (default 12).
The loaded area per block is a cube with 16 m side length (according to a Minetest block). Punching the block makes the area visible and invisible again.

[[/images/forceload_area.png|forceload]]


## Repair Kit
This tool is used to repair defect machines.

[[/images/repair_kit.png|repair_kit]]


## Tubelib End Wrench
Each machine supporting the "defect" state can now be set to "defect" by means of the Tubelib End Wrench (for Controller program testing purposes).

[[/images/end_wrench.png|end_wrench]]

* left-click (use) read machine state information
* right-click (place) set aging counter to 999999. Machine goes defect with the next operating cycle.

