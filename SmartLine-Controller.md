# THIS IS WORK IN PROGRESS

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

## Rules Window
 
[[/images/tutorial23.png|controller form]]

You can configure up to 10 rules per Controller, one per row.
Each rule consists of 2 conditions and one action.
The conditions can be combined by means of AND/OR operators:
- AND means, both conditions must be true
- OR means, at least one condition must be true

If the condition(s) is/are true, the action in the same row (rule) is executed.
But the action is executed only once. The condition has to become false and then true
again, to trigger the action again.

For example: If you turn on a switch, the connected lamp is turned on. It is normally not useful
to send cyclically "on" commands to the lamp as long as the switch is turned on.
But to turn off the lamp, you have to define a second rule.

[[/images/tutorial24.png|controller example1]]

This is the lamp example with two rules. It does not really makes sense, 
because the button could directly be used to turn on the lamp, but it shows 
how the controller operates.

The label is only used to describe the rules, it is not needed for the rule execution.

Condition 1 ```i(0481)==on``` is the inputs from the switch. If this is "on" the 
action ```cmnd(0482,on)``` is executes, which turns the lamp on.
"0481" is the number of the switch, "0482" the number of the lamp.

The second row is used to switch the lamp off again.
The second condition in both rules is not needed. In this case use ```or``` as operator and ```false``` as second condition.


## States Window

The Controller has a states window which shows the current state of each rule.

[[/images/tutorial25.png|controller state page]]

Condition 1 in row 1 is currently true (green color), the action in row 1 was executed but is currently out-of-date (red color).
Condition 1 in row 2 is currently false (red color), the action in row 2 is not active (grey color).

  
[[/images/tutorial26.png|controller state page]]

Now Condition 1 in row 2 is true (green color) and the action in row 2 was currently executed (green color).

  
[[/images/tutorial27.png|controller state page]]

The states window shows in addition:
* Received input commands from other nodes
* Used Timers and their values
* Used Flags and their values
* Running time of the Controller in seconds

To update the states you have to use the update button.


## Flags and Timers

The Controller support:
- 8 flags (f1..f8) to store conditions (true/false) for later use
- 8 timers (resolution in seconds) to delayed actions 
- Action flags (one flag for each rule, is set when the action was executed. The flag can be used as condition for subsequent rules.


## Edit commands

The Controller supports the exchange, copy and delete row commands, entered into the command field.
The commands work according to the following examples:
- 'x 1 8'  exchange rows 1 with row 8
- 'c 1 2'  copy row 1 to 2
- 'd 3'    delete row 3


## Further Examples

### Use of Action Flags and Timers
To trigger more than one action based on one condition, the action flags are used.  
To trigger an action delayed, a timer is used.

The following example shows, how a blinking light could be implemented:
[[/images/tutorial28.png|action and times]]

* Rule 1 start the timer t1 after the Controller is started
* The Action in Rule 2 is executed, after t1 is expired. It turns the light (0482) on.
* The action flag action2 is used to start timer t2
* The Action in Rule 4 is executed, after t2 is expired. It turns the light (0482) off.
* The action flag action4 is used to start timer t1

An easier way to implement a blinking light is to use a Sequencer, but this example shows how to use action flags and timers.


### Output the Pusher State cyclically on the Display
To show a node state on the display, the following rules can be used:

[[/images/tutorial29.png|action and times]]

* Rule 1 clears the display after start of the Controller
* Condition 1 or rule 2 reads the state from the Pusher and checks it for false. This will never be true, thus we need condition 2.
* Condition 2 uses the toggle flag which causes the action is executed every four seconds
* The action in rule 2 uses the type "Display: overwrite one line" and the text "Pusher is \*". The '\*' character is a reference to the received state from the same rule.

The same rule in text form:
```
IF  'node state request' from '0479' is 'false'  OR  'toggle flag'  THEN  'Display: overwrite on line' number '0484'   Display line '2' text 'Pusher is *'
```

For an overview over all supported nodes, see [[nodes|nodes]].




