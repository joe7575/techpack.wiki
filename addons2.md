# Communication Nodes

This extension provides Timer, Sequencer, Repeater, Gate, Door, Access Lock, Mesecons Converter and Color Lamp nodes, all with tubelib communication support.


## Gate node, Access Lock

The Gate node can disapear by means of commands from a button or switch. The are used to build larger gates.
All Gate nodes obtain a unique number which is shown as node infotext.
This number is used as destination address for commands.
The texture of the Gate node can be configured after placement with the right mouse button.

[[/images/tutorial18.png|gate]]

The Access Lock node is a combination lock to open/close gates and doors (active for 4 seconds).
The 4 digit code of the Lock and the destination node numbers of door/gate nodes can be configured after placement.
(see Programmer)


## Door node, Programmer

The Door node works in the same manner than the Gate node. Also the Door nodes obtain a unique number which is shown as node infotext. These numbers can be collected by means of the Programmer.

[[/images/tutorial19.png|door]]

The Programmer is a tool to collect node numbers (right mouse button) from Door/Gate/Lamp or other nodes to program 
Repeater nodes (left mouse button).

[[/images/tutorial20.png|]]

This is especially useful if you want to switch many node like a street lights.


## Repeater

[[/images/tutorial21.png|]]

The Repeater is a concentrator node to distribute received commands to all connected nodes.
The list of destination node numbers can be programmed by means of the Programmer.


