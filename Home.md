# TechPack Tutorial

## Tubelib Pusher, Distributor, Tubes

The Pusher is a pulling/pushing node, moving items from one inventory node to another (e.g. chests).
The standard Pusher moves one item every 2 seconds. The fast Pusher will move one item every second.

The simplest arrangement with a pusher is:

[[/images/tutorial01.png|pusher with chest]]

Start the Pusher with a right-click. It shows the state 'running' as infotext.
The Pusher moves items from reft to right (IN to OUT).
If the source chest is empty, the Pusher goes into 'standby' state for some seconds. If the destination
chest is full, the Pusher goes into 'blocked' state.
All states can be read by means of the SmartLine Controller (see chap...)


For larger distances Tubes are used.

[[/images/tutorial02.png|pusher with tubes]]

Tubes allow the connection of two nodes. Tube forks are not possible. You have to use chests or other inventory nodes as hubs to build more complex structures. Tubes for itself are passive. But Tubes can be used in both direction at the same time. The maximum tube length is limited to 100 nodes.


For sorting tasks Distributors are used.

[[/images/tutorial03.png|pusher with distributor]]

The Distributor works as filter and pusher. It allows to divide and distribute incoming items into 4 tube channels. The channels can be switched on/off and individually configured with up to 6 items. The filter passes the configured items and restrains all others. 

[[/images/tutorial04.png|distributor1]]

Here 3 ports for red, blue and green wool are used. The color of the port correspond to the color of the output sides.
Unused output sided (here green), top and bottom sides can be used as inputs.

To increase the throughput, one item can be added several times (blue wool) to a filter. But also different items can be used to configure one filter (yellow). An unconfigured but activated filter (red) allows to pass up to 6 unconfigured/remaining items.

[[/images/tutorial05.png|distributor2]]


