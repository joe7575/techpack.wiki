## Tubelib: Basic Blocks for Item Transport

### Tubelib Pusher

The Pusher is a pulling/pushing block, moving items from one inventory block to another (e.g. chests).
The standard Pusher moves one item every 2 seconds. The fast Pusher moves one item every second.

The simplest arrangement with a Pusher is:

[[/images/tutorial01.png|pusher with chest]]

Start the Pusher with a right-click. It shows the state 'running' as infotext.
The Pusher moves items from left to right (IN to OUT).
If the source chest is empty, the Pusher goes into 'standby' state for some seconds. If the destination
chest is full, the Pusher goes into 'blocked' state.
All states can be read by means of the SmartLine and SaferLua Controllers (see following tables)


<table> 
   <tr> <th><img src="/joe7575/techpack/wiki/images/pusher.png" alt="Tubelib Pusher" width="50%" height="50%"/></th> <th>Tubelib Pusher</th> <th colspan="2">tubelib:pusher</th> </tr> 
   <tr> <td>Supported states:</td>   <td colspan="2">"running", "stopped", "standby", "blocked", "defect"</td> </tr> 
   <tr> <td>Addition features:</td> <td colspan="2">-</td> </tr> 
   <tr> <td>Events (sent):</td> <td colspan="2">-</td> </tr> 
   <tr> <td colspan="3"><i><b>SmartLine Controller</b></i></td> </tr> 
   <tr> <td>Events (sent):</td>  <td colspan="2"></td> </tr> 
   <tr> <td>SmartLine Ctrl.:</td>  <td colspan="2"></td> </tr> 
   <tr> <td>SaferLua Ctrl.:</td>  <td colspan="2"></td> </tr> 
   <tr> <td>Commands (rec):</td> <td colspan="2">turns the device/block "on" or "off"<br />"running", "stopped", "standby", "blocked", "defect"</td> </tr> 
   <tr> <td>SmartLine Ctrl.:</td>  <td colspan="2">switch<br />state</td> </tr> 
   <tr> <td>SaferLua Ctrl.:</td>  <td colspan="2">$send_cmnd(num, text)<br />$get_status(num)</td> </tr> 
</table>

* Features:
  * Programmer Support
* Event "": $event_descr
  * SmartLine Controller: $smart_cmnd
  * SaferLua Controller: `$lua_cmnd`
* Command "":
  * SmartLine Controller: $smart_cmnd
  * SaferLua Controller: `$lua_cmnd`

<table> 
   <tr> <th><img src="/joe7575/techpack/wiki/images/fast_pusher.png" alt="Fast Pusher" width="50%" height="50%"/></th> <th>Fast Pusher</th> <th colspan="2">tubelib_addons1:pusher_fast</th> </tr> 
   <tr> <td>Supported states:</td>   <td colspan="2">"running", "stopped", "standby", "blocked", "defect"</td> </tr> 
   <tr> <td>Addition features:</td> <td colspan="2">-</td> </tr> 
   <tr> <td>Events (sent):</td> <td colspan="2">-</td> </tr> 
   <tr> <td colspan="3"><i><b>SmartLine Controller</b></i></td> </tr> 
   <tr> <td>Events (sent):</td>  <td colspan="2"></td> </tr> 
   <tr> <td>SmartLine Ctrl.:</td>  <td colspan="2"></td> </tr> 
   <tr> <td>SaferLua Ctrl.:</td>  <td colspan="2"></td> </tr> 
   <tr> <td>Commands (rec):</td> <td colspan="2">turns the device/block "on" or "off"<br />"running", "stopped", "standby", "blocked", "defect"</td> </tr> 
   <tr> <td>SmartLine Ctrl.:</td>  <td colspan="2">switch<br />state</td> </tr> 
   <tr> <td>SaferLua Ctrl.:</td>  <td colspan="2">$send_cmnd(num, text)<br />$get_status(num)</td> </tr> 
</table>


For larger distances Tubes are used.

[[/images/tutorial02.png|pusher with tubes]]

Tubes allow the connection of two blocks. Tube forks are not possible. You have to use chests or other inventory blocks as hubs to build more complex structures. Tubes for itself are passive. But Tubes can be used in both direction at the same time. The maximum tube length is limited to 200 blocks.  
**"Straight ahead tubes" can be placed with the help of the "sneak" button.**  
This is required to pass through chests or other blocks without being contacted.


### Tubelib Distributor

For sorting tasks Distributors are used.

[[/images/tutorial03.png|pusher with distributor]]

The Distributor works as filter and pusher. It allows to divide and distribute incoming items into 4 tube channels. The channels can be switched on/off and individually configured with up to 6 items per channel. The filter passes the configured items and restrains all others.


<table> 
   <tr> <th><img src="/joe7575/techpack/wiki/images/distributor.png" alt="Tubelib Distributor" width="50%" height="50%"/></th> <th>Tubelib Distributor</th> <th colspan="2">tubelib:distributor</th> </tr> 
   <tr> <td>Supported states:</td>   <td colspan="2">"running", "stopped", "standby", "blocked", "defect"</td> </tr> 
   <tr> <td>Addition features:</td> <td colspan="2">-</td> </tr> 
   <tr> <td>Events (sent):</td> <td colspan="2">-</td> </tr> 
   <tr> <td colspan="3"><i><b>SmartLine Controller</b></i></td> </tr> 
   <tr> <td>Events (sent):</td>  <td colspan="2"></td> </tr> 
   <tr> <td>SmartLine Ctrl.:</td>  <td colspan="2"></td> </tr> 
   <tr> <td>SaferLua Ctrl.:</td>  <td colspan="2"></td> </tr> 
   <tr> <td>Commands (rec):</td> <td colspan="2">turns the device/block "on" or "off"<br />"running", "stopped", "standby", "blocked", "defect"<br />enables/disables one of the four filters ("red"/"green"/"blue"/"yellow")<br />counter value of already processed items<br />clears the item counter value (set to 0)</td> </tr> 
   <tr> <td>SmartLine Ctrl.:</td>  <td colspan="2">switch<br />state<br />set_filter</td> </tr> 
   <tr> <td>SaferLua Ctrl.:</td>  <td colspan="2">$send_cmnd(num, text)<br />$get_status(num)<br />$send_cmnd(num, text)<br />$get_counter(num)<br />$clear_counter(num)</td> </tr> 
</table>


[[/images/tutorial04.png|distributor1]]

Here 3 ports for red, blue and green wool are used. The color of the port correspond to the color of the output sides.
Unused output sided (here green), top and bottom sides can be used as inputs.

To increase the throughput, one item can be added several times (blue wool) to a filter. But also different items can be used to configure one filter (yellow). 
Unconfigured but activated filters are used for items, which do not fit to all other filters.
If the Distributor can’t push an item into a block with an inventory (such as a chest) because that inventory is full, 
but there is one open and unconfigured output, it will use this output port.


[[/images/tutorial05.png|distributor2]]


## Tubelib Numbers

All Tubelib blocks, which can be controlled, obtain a unique number which is shown as node infotext.
This number is used as destination address for commands and events.

[[/images/tutorial06.png|infotext]]


## Tubelib Button/Switch

The Button/Switch is a simple communication block to turn on/off other blocks by means of commands.
To turn the Pusher on/off, the number (here 0407) has to be entered into the Button formspec.
(Don't forget the leading zeros!)

[[/images/tutorial07.png|button]]

This block can be configured as button or as switch. For the button configuration, times between 2 to 16 seconds are possible. 
You can control several blocks by means of one button. In this case all numbers with blanks in between have to be entered.

[[/images/tutorial08.png|button]]


<table> 
   <tr> <th><img src="/joe7575/techpack/wiki/images/button.png" alt="Tubelib Button/Switch" width="50%" height="50%"/></th> <th>Tubelib Button/Switch</th> <th colspan="2">tubelib:button</th> </tr> 
   <tr> <td>Supported states:</td>   <td colspan="2">-</td> </tr> 
   <tr> <td>Addition features:</td> <td colspan="2">-</td> </tr> 
   <tr> <td>Events (sent):</td> <td colspan="2">-</td> </tr> 
   <tr> <td colspan="3"><i><b>SmartLine Controller</b></i></td> </tr> 
   <tr> <td>Events (sent):</td>  <td colspan="2">sends "on"/"off" events</td> </tr> 
   <tr> <td>SmartLine Ctrl.:</td>  <td colspan="2">input</td> </tr> 
   <tr> <td>SaferLua Ctrl.:</td>  <td colspan="2">$get_input(num)</td> </tr> 
   <tr> <td>Commands (rec):</td> <td colspan="2"></td> </tr> 
   <tr> <td>SmartLine Ctrl.:</td>  <td colspan="2"></td> </tr> 
   <tr> <td>SaferLua Ctrl.:</td>  <td colspan="2"></td> </tr> 
</table>


## Tubelib Lamp

The Lamp can be turned on/off by means of the right-clicks or by means of messages commands from a Button/Switch or any other command sending block.

[[/images/tutorial09.png|lamp]]


<table> 
   <tr> <th><img src="/joe7575/techpack/wiki/images/lamp.png" alt="Tubelib Lamp" width="50%" height="50%"/></th> <th>Tubelib Lamp</th> <th colspan="2">tubelib:lamp</th> </tr> 
   <tr> <td>Supported states:</td>   <td colspan="2">"running", "stopped", "standby", "blocked", "defect"</td> </tr> 
   <tr> <td>Addition features:</td> <td colspan="2">-</td> </tr> 
   <tr> <td>Events (sent):</td> <td colspan="2">-</td> </tr> 
   <tr> <td colspan="3"><i><b>SmartLine Controller</b></i></td> </tr> 
   <tr> <td>Events (sent):</td>  <td colspan="2"></td> </tr> 
   <tr> <td>SmartLine Ctrl.:</td>  <td colspan="2"></td> </tr> 
   <tr> <td>SaferLua Ctrl.:</td>  <td colspan="2"></td> </tr> 
   <tr> <td>Commands (rec):</td> <td colspan="2">turns the device/block "on" or "off"<br />"running", "stopped", "standby", "blocked", "defect"</td> </tr> 
   <tr> <td>SmartLine Ctrl.:</td>  <td colspan="2">switch<br />state</td> </tr> 
   <tr> <td>SaferLua Ctrl.:</td>  <td colspan="2">$send_cmnd(num, text)<br />$get_status(num)</td> </tr> 
</table>


## Tubelib Forceload Block
The Forceload Block keeps the corresponding area loaded and the machines operational as far as the player is logged in. If the player leaves the game, all areas will be unloaded.
The maximum number of Forceload Blocks per player is configurable (default 12).


<table> 
   <tr> <th><img src="/joe7575/techpack/wiki/images/forceload.png" alt="Tubelib Forceload Block" width="50%" height="50%"/></th> <th>Tubelib Forceload Block</th> <th colspan="2">tubelib:forceload</th> </tr> 
   <tr> <td>Supported states:</td>   <td colspan="2">-</td> </tr> 
   <tr> <td>Addition features:</td> <td colspan="2">-</td> </tr> 
   <tr> <td>Events (sent):</td> <td colspan="2">-</td> </tr> 
   <tr> <td colspan="3"><i><b>SmartLine Controller</b></i></td> </tr> 
   <tr> <td>Events (sent):</td>  <td colspan="2"></td> </tr> 
   <tr> <td>SmartLine Ctrl.:</td>  <td colspan="2"></td> </tr> 
   <tr> <td>SaferLua Ctrl.:</td>  <td colspan="2"></td> </tr> 
   <tr> <td>Commands (rec):</td> <td colspan="2"></td> </tr> 
   <tr> <td>SmartLine Ctrl.:</td>  <td colspan="2"></td> </tr> 
   <tr> <td>SaferLua Ctrl.:</td>  <td colspan="2"></td> </tr> 
</table>

The loaded area per block is a cube with 16 m side length (according to a Minetest block). Punching the block makes the area visible and invisible again.

[[/images/forceload_area.png|forceload]]


## Tubelib Black Hole
The Tubelib Black Hole Block let items disappear. If your machine produces to much or unneeded items, push them into the Black Hole.


<table> 
   <tr> <th><img src="/joe7575/techpack/wiki/images/black_hole.png" alt="Tubelib Black Hole" width="50%" height="50%"/></th> <th>Tubelib Black Hole</th> <th colspan="2">tubelib:blackhole</th> </tr> 
   <tr> <td>Supported states:</td>   <td colspan="2">number of disappeared items</td> </tr> 
   <tr> <td>Addition features:</td> <td colspan="2">-</td> </tr> 
   <tr> <td>Events (sent):</td> <td colspan="2">-</td> </tr> 
   <tr> <td colspan="3"><i><b>SmartLine Controller</b></i></td> </tr> 
   <tr> <td>Events (sent):</td>  <td colspan="2"></td> </tr> 
   <tr> <td>SmartLine Ctrl.:</td>  <td colspan="2"></td> </tr> 
   <tr> <td>SaferLua Ctrl.:</td>  <td colspan="2"></td> </tr> 
   <tr> <td>Commands (rec):</td> <td colspan="2">number of disappeared items</td> </tr> 
   <tr> <td>SmartLine Ctrl.:</td>  <td colspan="2">state</td> </tr> 
   <tr> <td>SaferLua Ctrl.:</td>  <td colspan="2">$get_status(num)</td> </tr> 
</table>


## Tubelib Repair Kit
This tool is used to repair defect machines.


<table> 
   <tr> <th><img src="/joe7575/techpack/wiki/images/repair_kit.png" alt="Tubelib Repair Kit" width="50%" height="50%"/></th> <th>Tubelib Repair Kit</th> <th colspan="2">tubelib:repairkit</th> </tr> 
   <tr> <td>Supported states:</td>   <td colspan="2">-</td> </tr> 
   <tr> <td>Addition features:</td> <td colspan="2">-</td> </tr> 
   <tr> <td>Events (sent):</td> <td colspan="2">-</td> </tr> 
   <tr> <td colspan="3"><i><b>SmartLine Controller</b></i></td> </tr> 
   <tr> <td>Events (sent):</td>  <td colspan="2"></td> </tr> 
   <tr> <td>SmartLine Ctrl.:</td>  <td colspan="2"></td> </tr> 
   <tr> <td>SaferLua Ctrl.:</td>  <td colspan="2"></td> </tr> 
   <tr> <td>Commands (rec):</td> <td colspan="2"></td> </tr> 
   <tr> <td>SmartLine Ctrl.:</td>  <td colspan="2"></td> </tr> 
   <tr> <td>SaferLua Ctrl.:</td>  <td colspan="2"></td> </tr> 
</table>


## Tubelib End Wrench
Each machine supporting the "defect" state can now be set to "defect" by means of the Tubelib End Wrench (for Controller program testing purposes).

* left-click (use) read machine state information
* right-click (place) set aging counter to 999999. Machine goes defect with the next operating cycle.


<table> 
   <tr> <th><img src="/joe7575/techpack/wiki/images/end_wrench.png" alt="Tubelib End Wrench" width="50%" height="50%"/></th> <th>Tubelib End Wrench</th> <th colspan="2">tubelib:end_wrench</th> </tr> 
   <tr> <td>Supported states:</td>   <td colspan="2">-</td> </tr> 
   <tr> <td>Addition features:</td> <td colspan="2">-</td> </tr> 
   <tr> <td>Events (sent):</td> <td colspan="2">-</td> </tr> 
   <tr> <td colspan="3"><i><b>SmartLine Controller</b></i></td> </tr> 
   <tr> <td>Events (sent):</td>  <td colspan="2"></td> </tr> 
   <tr> <td>SmartLine Ctrl.:</td>  <td colspan="2"></td> </tr> 
   <tr> <td>SaferLua Ctrl.:</td>  <td colspan="2"></td> </tr> 
   <tr> <td>Commands (rec):</td> <td colspan="2"></td> </tr> 
   <tr> <td>SmartLine Ctrl.:</td>  <td colspan="2"></td> </tr> 
   <tr> <td>SaferLua Ctrl.:</td>  <td colspan="2"></td> </tr> 
</table>

