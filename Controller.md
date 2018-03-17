# SmartLine Controller

The SmartLine Controller allows to control other Tubelib compatible nodes by means of rules.
These rules allow to execute actions based on conditions.
Examples for conditions are:
 - the Player Detector detects a player
 - a button is pressed
 - a node state is fault, blocked, standby,...
 - a timer is expired 
 
Actions are:
 - switch on/off tubelib nodes, like lamps, door blocks, machines
 - send mail/chat messages to the owner
 - output a text message to the display
 - set timer variables 
 - set/reset flag variables
 
[[/images/tutorial23.png|controller form]]

You can configure up to 10 rules per Controller, one per row.
Each rule consists of 2 conditions and one action.
The conditions can be combined by means of AND/OR operators:
- AND means, both conditions must be true
- OR means, at least one condition must be true

If the condition(s) is/are true, the action in the same row (rule) is executed.
But the action is executed only once. The condition has to become false and then true
again, to trigger the action again.

For example: If you turn on a switch, the connected lamp is turned on. It is normally nit useful
to send cyclically "on" commands to the lamp as long as the switch is turned on.
But turn off the lamp, you have to define a second rule.

[[/images/tutorial24.png|controller example1]]

This is the lamp example with two rules. It does not really makes sense, 
because the button could directly be used to turn on the lamp, but it shows 
how the controller operates.

The label is only used to describe the rules, it is not needed for the rule execution.

Condition 1 (```i(0481)==on```) is the inputs from the switch. If this is "on" the 
action ```cmnd(0482,on)``` is executes, which turns the lamp on.
"0481" is the number of the switch, "0482" the number of the lamp.

The second row is used to switch the lamp off again.

The controller has a state page which shows the current state of each rule.

[[/images/tutorial25.png|controller state page]]

Condition 1 in row 1 is currently true (green color), the action in row 1 was executed but is currently out-of-date (red color).
Condition 1 in row 2 is currently false (red color), the action in row 2 was not executed (red color).

  
[[/images/tutorial26.png|controller state page]]

Now Condition 1 in row 2 is true (green color) and the action in row 2 was currently executed (green color).




Variables and timers: 
 - 8 flags (set/reset) can be used to store conditions 
    for later use.
 - Action flags (one flag for each rule, set when action is executed)
    The flag can be used as condition for subsequent rules.
 - 8 timers (resolution in seconds) can be use
   for delayed actions. 

The controller executes all rules once per second. 
Independent how long the input condition stays 'true',
the corresponding action will be triggered only once.
The condition has to become false and then true again, to 
re-trigger/execute the action again.

The 'label' has no function. It is only used
to give rules a name.

Edit command examples:
 - 'x 1 8'  exchange rows 1 with row 8
 - 'c 1 2'  copy row 1 to 2
 - 'd 3'    delete row 3

The state view shows the current state of all rules.
The colors show, if conditions are true or false and
if actions were already executed or not.
It has a 'update' button to update the view.

