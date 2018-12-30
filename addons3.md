# High Performance Nodes

This extensions provides the following nodes which are able to pull/push ItemStacks instead of single items.
Thus the tubelib throughput is dramatically increased.
But it also includes a teleporter node for item exchange between two paired teleporter nodes.

## HighPerf Chest 

[[/images/hp_chest.png]]  
A large chest with more capacity and the possibility to pull item stacks (together with the high performance pusher).
The Chest supports commands to read the last player action (player-name, take/put, item-name)
and the chest state ("empty", "loaded", "full").  
The chest returns "loaded" when it is not empty and not "full",  
"full" is returned, when no empty stack is available.  
If the chest is programmed with a node number by means of the Tubelib Programmer, the chest
sends an "on" command after each player interaction, followed by an "off" command one second later.


## HighPerf Pusher 

[[/images/hp_pusher.png]]  
The Pusher is a pulling/pushing node, moving items from one inventory node to another (e.g. chests).
This Pusher moves one item stack every 2 seconds form a HighPerf Chest or from the Harvester 
to any other inventory node.


## HighPerf Distributor

[[/images/hp_distributor.png]]  
The Distributor works as filter and pusher. It allows to divide and distribute incoming items into the 4 output ports.
The channels can be switched on/off and individually configured with up to 6 item types.
The filter passes the configured items and restrains all others.
This Distributor tries to push one item stack every 2 seconds.
Unconfigured but activated filters are used for items, which do not fit to all other filters.
If the Distributor can’t push an item into a node with an inventory (such as a chest) because that inventory is full, 
but there is one open and unconfigured output, it will use this output port.


## HighPerf Pushing Chest

[[/images/hp_pushing_chest.png]]  
The HighPerf Pushing Chest is a combination of a sorting and pushing node with inventory.

The node has two inventories:  
[[/images/hp_pushing_chest_inv.png]]

* "shift", the upper inventory (with the yellow wool) which is used as pass-through register
* "main", the lower inventory (with the blue wool) as standard chest inventory

[[/images/hp_pushing_chest_inv2.png]]

Received items for which the same item type is not yet available in the "main" inventory are stored in the "shift" inventory and forwarded with the next cycle (yellow wool). In this case, the node works as Pusher.  
Received items for which the same item type is already available in the "main" inventory are also stored in the "main" inventory (blue wool).  
That means to configure the HighPerf Pushing Chest, you simply have to put the dedicated items into the "main" inventory.

This node is for large sorting warehouses but also to build a high performance ring as tubelib backbone.

[[/images/backbone.png]]  
An example for a backbone ring of HighPerf Pushing Chests plus a HighPerf Pusher and HighPerf Chest to increase the ring storage capacity.
Each chest can be used to push items into the ring or pull items out.

The HighPerf Pushing Chests has the following readable states:
* "empty" -- the "main" inventory is empty
* "loaded" -- the "main" inventory is partly loaded
* "full" -- the "main" inventory is full
* "blocked" -- an item from the "shift" inventory can't be pushed to the next node
* "defect" -- the Pushing Chests is broken and has to be repaired


## Teleporter

[[/images/teleporter.png]]  
Teleporters are tube like nodes that move items to other Teleporter nodes, regardless of the distance between them.
For the pairing of two Teleporters, enter the same channel string in both node forms.
Only Teleporter with the same channel name will be linked together.
