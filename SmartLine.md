# SmartLine Nodes

The following SmartLine nodes are functional identical to the Tubelib nodes with the same names,
the only different is the node housing. (see [[addons2]])

## Repeater
[[/images/sl_repeater.png]] 
The Repeater is a concentrator node to distribute received commands to all connected nodes.
The list of destination node numbers can easily programmed by means of the Programmer.

## Timer
[[/images/sl_timer.png]] 
The Timer is for a daytime controlled sending of commands e.g. to switch street lights on/off.

## Sequencer
[[/images/sl_sequencer.png]] 
The Sequencer node allows to define sequences of on/off commands with time delays in between. 
For this purpose, a sequence of up to 8 steps can be programmed, each with
destination node numbers, on/off command, and time gap to the next step in seconds.
The Sequencer can run endless or only once and can be switches on/off by other nodes.

