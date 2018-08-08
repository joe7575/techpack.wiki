# High Performance Nodes

This extensions provides the following nodes which are able to pull/push ItemStacks instead of single items.
Thus the tubelib throughput is dramatically increased.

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
Unknown items (item not already in the inventory) are pushed through.
All items that are configured (one or more items already in the inventory), are placed in the inventory.

This node is for large sorting warehouses but also to build a high performance ring as tubelib backbone.