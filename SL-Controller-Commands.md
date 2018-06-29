# THIS IS WORK IN PROGRESS

Beside internal functions see [[SaferLua]] the controller supports the following commands to control and monitor other nodes:

* `$print(text, text, text)` - Output a text string on the 'outp' tab of the controller menu. The function accepts up to three text arguments. E.g.: `$print("Hello ", name, " !")`
* `$loopcycle(seconds)` - This function allows to change the call frequency of the controllers loop() function, witch is per default one second. For more info, see [[Loops and Events]].
* `$events(bool)` - Enable/disable event handling. For more info, see [[Loops and Events]].
* `$get_input(num)` - Read on input value provided by an external node with the given number _num_. The node has to be connected with the controller to be able to send status messages (on/off commands) to the controller. _num_ is the number of the remote node, like "1234".
* `$get_status(num)` - Read the status from an external node with the given number _num_. Standard nodes return a status string like: 'running', 'stopped', 'blocked', 'standby', or 'fault'. See [[nodes]] for further information to other tubelib compatible nodes, like Pushers, Harvester, Quarry.
* `$get_fuel_status(num)` - Read the fuel status from a fuel consuming node like Harvester and Quarry. The node returns "full" or "empty". _num_ is the number of the remote node, like "1234".
* `$time_as_str()` - Read the time of day (ingame) als text string in 24h format, like "18:45".
* `$time_as_num()` - Read the time of day (ingame) als integer number in 24h format, like 1845.


* `$display("0665", 3, "Tree full")` is the command,to write the text line "Tree full" in row 3 of the display with number "0665".

All available commands to control other nodes are also documented in game (controller menu).
