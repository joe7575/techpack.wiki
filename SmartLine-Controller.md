# THIS IS WORK IN PROGRESS

The SmartLine Controller allows to control other Tubelib compatible nodes by means of IF-THIS-THEN-THAT rules.
These rules allow to execute actions based on conditions.
Examples for conditions are:
 - the Player Detector detects a player
 - a button is pressed
 - a node state is fault, blocked, standby,...
 
Actions are:
 - turn on/off tubelib nodes, like lamps, door blocks, machines
 - send chat messages to the owner
 - output a text message to the display
 - open/close doors
 - debug outputs via print command


## Rules Window
 
[[/images/tutorial23.png|controller form]]

You can configure up to 8 rules per Controller, one per row.
Each rule consists of:
- a cycle time (how often the condition shall be checked in seconds)
- a condition and a action. If the condition becomes true, the action is executed
- a "after" timer to execute actions delayed (in seconds)

Symbolic examples:

- IF a chest becomes empty THEN output a warning on the display
- IF a chest becomes full THEN stop the production of items


## Edit commands

The Controller supports edit commands to exchange, copy or delete rows.
The commands work according to the following examples:
- 'x 1 8'  exchange rows 1 with row 8
- 'c 1 2'  copy row 1 to 2
- 'd 3'    delete row 3

 - the `loop` tab for the main code block (see [[Loops and Events]])
 - the `outp` tab for debugging outputs via `$print()`
 - the `notes` tab for your code snippets or other notes (like a clipboard)
 - the `help` tab with informmatiomns to the evalable commands (see [[SL Controller Commands]])


The controller needs battery power to work.   
[[/images/battery.png|SaferLua Battery]]  
The battery pack has to be placed near the controller (1 node distance).
The needed battery power is directly dependent on the CPU time the controller consumes.
Because of that, it is important to reduce the cycle time of the rules as much as possible (which helps the admin to keep server lags down :))
  
  
For an overview over all supported nodes, see [[nodes|nodes]].




