# High Performance Nodes

This extensions provides the following nodes which are able to pull/push ItemStacks instead of single items.
Thus the tubelib throughput is dramatically increased.
But it also includes a teleporter node for item exchange between two paired teleporter nodes.

## HighPerf Chest 

[[/images/hp_chest.png]]  
A large chest with more capacity and the possibility to pull item stacks (together with the high performance pusher).


## HighPerf Pusher 

[[/images/hp_pusher.png]]  
The Pusher is a pulling/pushing node, moving items from one inventory node to another (e.g. chests).
This Pusher moves one item stack every 2 seconds form a HighPerf Chest to any other inventory node.


## HighPerf Distributor

[[/images/hp_distributor.png]]  
The Distributor works as filter and pusher. It allows to divide and distribute incoming items into 4 tube channels. The channels can be switched on/off and individually configured with up to 6 items. The filter passes the configured items and restrains all others. This Distributor pushes items stacks instead of single items.


## HighPerf Pushing Chest

[[/images/hp_pushing_chest.png]]  
The HighPerf Pushing Chest is a combination of a sorting and pushing node with inventory.

The node has two inventories:  
[[/images/hp_pushing_chest_inv.png]]  

* "shift", the upper inventory (with the yellow wool) which is used for the push/pull mode
* "main", the lower inventory (with the blue wool)

Unknown items in the "shift" inventory (item not in the "main" inventory) are pushed through.
Known items in the "shift" inventory (one or more items already in the "main" inventory) are moved to the "main" inventory.

This node is for large sorting warehouses but also to build a high performance ring as tubelib backbone.

The nodes has the following readable states:
* "empty" -- the "main" inventory is empty
* "loaded" -- the "main" inventory is partly loaded
* "full" -- the "main" inventory is full
* "blocked" -- an item from the "shift" inventory can't be pushed to the next node

## Teleporter

[[/images/teleporter.png]]  
Teleporters are tubes like nodes that move items to other Teleporter nodes, regardless of the distance between them.
For the pairing of two Teleporters, enter the same channel string in both node forms.
Only Teleporter with the same channel name will be linked together.