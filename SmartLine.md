# SmartLine Nodes

The following SmartLine nodes are functional identical to the Tubelib nodes with the same names,
the only different is the node housing. (see [[addons2]])

### Button/Switch
[[/images/sl_button.png]]  
You can switch on/off other nodes by means of the Button/Switch.
To switch the node on/off, the number of the node has to be entered into the Button form.
(Don't forget the leading zeros!)
This node can be configured as button or as switch. For the button configuration, times between 2 to 16 seconds are possible. 
You can control several nodes by means of one button. In this case all numbers with blanks in between have to be entered.

### Repeater
[[/images/sl_repeater.png]]  
The Repeater is a multiplier node, sending received commands to all connected nodes.
The list of destination node numbers has to be configured, but can easily programmed by means of the Programmer.

### Collector
[[/images/sl_collector.png]]  
In contrast to the Repeater, the Collector is a node collecting states from other nodes.
The list of node numbers has to be configured, but can easily programmed by means of the Programmer.
The Collector reads one node state each second. After reading all states, the result will be used
as own state and can be read by means of a Controller.
In addition, a state severity level can be configured. If this level is reached or exceeded,
the Collector sends an "on" event to a configured node (e.g. a Controller).

### Timer
[[/images/sl_timer.png]]  
The Timer is for a daytime controlled sending of commands e.g. to turn street lights on/off.
The timer checks the time every few seconds. If the block was just loaded, the timer will check the last 4 hours
for commands.


### Sequencer
[[/images/sl_sequencer.png]]  
The Sequencer node allows to define sequences of on/off commands with time delays in between. 
For this purpose, a sequence of up to 8 steps can be programmed, each with
destination node numbers, on/off command, and time gap to the next step in seconds.
The Sequencer can run endless or only once and can be switches on/off by other nodes.

### Player Detector
[[/images/detector.png]]  
The Player Detector sends a "on" command to all connected nodes, when a player is nearby (4 nodes radius).
The player name can be requested by means of a "name" request command (see [[[SmartLine Controller]]).
The Player Detector can be programmed with player names (with blanks in between). In this case only the "known"
players trigger the command.

### Signal Tower
[[/images/signal_tower.png]]  
A Signal Tower is used to indicate machine or controller states optically. The Signal Tower 
has green, amber, and red lamps, which can be switched on by means of the 
corresponding commands "green", "amber", "red", and "off".
In addition the Signal Tower supports to request the node state, which is "green", "amber", "red", or "off".
(To control the Signal Tower, see [[[SmartLine Controller]]).

### Display
[[/images/display.png]]  
The Display is used for text outputs from the Controller.
Is supports commands to clear the screen, position related output and scroll mode. 
The display has 9 text rows (1..9). If you output to row 0, the display 'infotext' is written instead.
(To control the Display, see [[SmartLine Controller]]).  

### Controller
[[/images/controller.png]]  
The most complex node of SmartLine is the SmartLine Controller, a 'computer' to control and monitor Tubelib based machines.
You don't need any programming skills, it is more like a configuration based on rules with conditions and actions.
    
Examples for conditions are:
 - the Player Detector detects a player
 - a button is pressed
 - a node state is fault, blocked, standby,...
 - a timer is expired 

Examples for actions are:
 - turn on/off tubelib nodes, like lamps, door blocks, machines
 - send chat messages to the owner
 - output a text message to the display

(see [[SmartLine Controller]])


