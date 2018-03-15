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
(left mouse button) Repeater nodes.
This is especially useful if you want to switch on/off many node at the same time like for street lights.

## Repeater

[[/images/tutorial20.png|]]

The Repeater is a concentrator node to distribute received commands to all connected nodes.
The list of destination node numbers can easily programmed by means of the Programmer.


## Timer

The Timer (in combination with Repeater nodes) can be used to switch e.g. the street lights on/off.

[[/images/tutorial21.png|]]

Here the Repeater (with number 0123) and with it, the lamps behind the Repeater are switched
on at 6 o'clock in the morning and switched off 8 o'clock in the evening.
