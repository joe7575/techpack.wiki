# Timer, Sequencer, Repeater, Gate, Access Lock,...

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

[[/images/tutorial20.png|repeater]]

The Repeater is a multiplier node, sending received commands to all connected nodes. 
The list of destination node numbers has to be configured, but can easily programmed by means of the Programmer.


## Timer

The Timer (in combination with Repeater nodes) can be used to turn e.g. the street lights on/off.

[[/images/tutorial21.png|timer]]

Here the Repeater (with number 0123) and with it, the lamps behind the Repeater are switched
on at 6 o'clock in the morning and switched off 8 o'clock in the evening.
The timer checks the time every few seconds. If the block was just loaded, the timer will check the last 4 hours
for commands.


## Sequencer
The Sequencer node allows to define sequences of on/off commands with time delays in between. 
For this purpose, a sequence of up to 8 steps can be programmed, each with
destination node numbers, on/off command, and time gap to the next step in seconds.
The Sequencer can run endless or only once and can be switches on/off by other nodes.

[[/images/tutorial22.png|sequencer]]

In this example a lamp is switched on/off every 2 seconds (don't forget so click "Run endless")
The  Sequencer allows also smaller times like 0.2 sec, but between the last and the first rule
a delay of 1 sec is needed (to prevent overload situations).


## Color Lamp

[[/images/tutorial30.png|color_block]]

The Color Lamp is available in two version, with and without unifieddyes support.
If unifieddyes is not installed, the node color can be configured after node placement with 
the right mouse button. In this case 12 different colors available.
[[/images/tutorial31.png|color_block]]

If unifieddyes is installed, the node color can be changed according to the following:
- Get some flowers, cactus, or coal.
- Make some dye, maybe mix some of those dyes together to get more colors.
- Place a color block on the ground.
- Wield some dye and punch the block to change its color.

## Invisible Lamp

Standard lamps are not bright enough, to illuminate large rooms. By means of the
invisible helper lamp to be placed on different positions, the illuminated space can be enlarged.
