# Tubelib_addons1: Blocks for Farming, Mining and Harvesting


Quarry and Harvester allow the automated mining and farming. Both blocks need "Bio Fuel" to work, which
can be produces by means of the Fermenter and Reformer.


## Quarry

The Quarry digs a hole with 5x5 blocks large and up to 100 blocks deep. It starts with the block in front of it (here the blue block).

[[/images/tutorial10.png|quarry]]

The quarry depth and the start level can be configured. A level of 0 is the level of the Quarry itself. 
A level of -1 corresponds to the blue block from the image above.
The Quarry is able to dig different kinds of the following blocks: cobble, stone, dirt, sand, but also snow, ice, and corals.
The Quarry digs one block every 4 seconds.	It requires one item Bio Fuel per 16 blocks.

[[/images/tutorial11.png|quarry_form]]


<table> 
   <tr> <th><img src="/joe7575/techpack/wiki/images/quarry.png" alt="Tubelib Quarry" width="50%" height="50%"/></th> <th>Tubelib Quarry</th> <th colspan="2">tubelib_addons1:quarry</th> </tr> 
   <tr> <td>States:</td> <td colspan="2">"running", "stopped", "standby", "blocked", "fault", "defect"</td> </tr> 
   <tr> <td>Features:</td> <td colspan="2">-</td> </tr> 
</table>

#### Supported Commands:
* "**control**": turn the device/block "on" or "off"
  * via SmartLine Controller: `switch`
  * via SaferLua Controller: `$send_cmnd(num, text)`
* "**state**": read the state of the block
  * via SmartLine Controller: `state`
  * via SaferLua Controller: `$get_status(num)`
* "**fuel**": read the fuel state of the block
  * via SmartLine Controller: `fuel`
  * via SaferLua Controller: `$get_fuel_status(num)`




## Grinder

The Grinder grinds all kinds of cobblestone to gravel, gravel to sand, and sand to clay, and more.


<table> 
   <tr> <th><img src="/joe7575/techpack/wiki/images/grinder.png" alt="Tubelib Grinder" width="50%" height="50%"/></th> <th>Tubelib Grinder</th> <th colspan="2">tubelib_addons1:grinder</th> </tr> 
   <tr> <td>States:</td> <td colspan="2">"running", "stopped", "standby", "blocked", "fault", "defect"</td> </tr> 
   <tr> <td>Features:</td> <td colspan="2">-</td> </tr> 
</table>

#### Supported Commands:
* "**control**": turn the device/block "on" or "off"
  * via SmartLine Controller: `switch`
  * via SaferLua Controller: `$send_cmnd(num, text)`
* "**state**": read the state of the block
  * via SmartLine Controller: `state`
  * via SaferLua Controller: `$get_status(num)`




## Harvester

The Harvester is used to farm crops and trees.  The machine is able to harvest an square area of up to 33x33 blocks (radius = 16).
The Harvester has to be placed in the middle of the harvesting area.
The Harvester processes one ground block every 4 seconds. 
It requires one item Bio Fuel per 20 blocks.

[[/images/tutorial12.png|harvester]]

The primary function of the Harvester is to dig trees to produce wood and leaves. The leaves are needed to produce Bio Fuel.


<table> 
   <tr> <th><img src="/joe7575/techpack/wiki/images/harvester.png" alt="Tubelib Harvester Base" width="50%" height="50%"/></th> <th>Tubelib Harvester Base</th> <th colspan="2">tubelib_addons1:harvester_base</th> </tr> 
   <tr> <td>States:</td> <td colspan="2">"running", "stopped", "standby", "blocked", "fault", "defect"</td> </tr> 
   <tr> <td>Features:</td> <td colspan="2">-</td> </tr> 
</table>

#### Supported Commands:
* "**control**": turn the device/block "on" or "off"
  * via SmartLine Controller: `switch`
  * via SaferLua Controller: `$send_cmnd(num, text)`
* "**state**": read the state of the block
  * via SmartLine Controller: `state`
  * via SaferLua Controller: `$get_status(num)`
* "**fuel**": read the fuel state of the block
  * via SmartLine Controller: `fuel`
  * via SaferLua Controller: `$get_fuel_status(num)`




## Fermenter

[[/images/tutorial13.png|fermenter]]

The Fermenter is able to obtain Bio Gas from any leaves (provided by the Harvester).
The Fermenter obtains one Bio Gas item every 4 seconds from 2 leave items.


<table> 
   <tr> <th><img src="/joe7575/techpack/wiki/images/fermenter.png" alt="Tubelib Fermenter" width="50%" height="50%"/></th> <th>Tubelib Fermenter</th> <th colspan="2">tubelib_addons1:fermenter</th> </tr> 
   <tr> <td>States:</td> <td colspan="2">"running", "stopped", "standby", "blocked", "fault", "defect"</td> </tr> 
   <tr> <td>Features:</td> <td colspan="2">-</td> </tr> 
</table>

#### Supported Commands:
* "**control**": turn the device/block "on" or "off"
  * via SmartLine Controller: `switch`
  * via SaferLua Controller: `$send_cmnd(num, text)`
* "**state**": read the state of the block
  * via SmartLine Controller: `state`
  * via SaferLua Controller: `$get_status(num)`




## Reformer

[[/images/tutorial14.png|reformer]]

The Reformer is able to generate one Bio Fuel item every 6 seconds from 4 Bio Gas items.
This Bio Fuel is needed by Quarry and Harvester.


<table> 
   <tr> <th><img src="/joe7575/techpack/wiki/images/reformer.png" alt="Tubelib Reformer" width="50%" height="50%"/></th> <th>Tubelib Reformer</th> <th colspan="2">tubelib_addons1:reformer</th> </tr> 
   <tr> <td>States:</td> <td colspan="2">"running", "stopped", "standby", "blocked", "fault", "defect"</td> </tr> 
   <tr> <td>Features:</td> <td colspan="2">-</td> </tr> 
</table>

#### Supported Commands:
* "**control**": turn the device/block "on" or "off"
  * via SmartLine Controller: `switch`
  * via SaferLua Controller: `$send_cmnd(num, text)`
* "**state**": read the state of the block
  * via SmartLine Controller: `state`
  * via SaferLua Controller: `$get_status(num)`




## Autocrafter

The Autocrafter allows the automated crafting of items based on configured recipes.
It can craft one item every two seconds.

[[/images/tutorial15.png|autocrafter]]

[[/images/tutorial16.png|autocrafter_form]]


<table> 
   <tr> <th><img src="/joe7575/techpack/wiki/images/autocrafter.png" alt="Tubelib Autocrafter" width="50%" height="50%"/></th> <th>Tubelib Autocrafter</th> <th colspan="2">tubelib_addons1:autocrafter</th> </tr> 
   <tr> <td>States:</td> <td colspan="2">"running", "stopped", "standby", "blocked", "defect"</td> </tr> 
   <tr> <td>Features:</td> <td colspan="2">-</td> </tr> 
</table>

#### Supported Commands:
* "**control**": turn the device/block "on" or "off"
  * via SmartLine Controller: `switch`
  * via SaferLua Controller: `$send_cmnd(num, text)`
* "**state**": read the state of the block
  * via SmartLine Controller: `state`
  * via SaferLua Controller: `$get_status(num)`




## Funnel

The Funnel collects dropped items and stores them in its inventory. 
Items are sucked up when they are dropped on top of the funnel block.

[[/images/tutorial17.png|funnel]]


<table> 
   <tr> <th><img src="/joe7575/techpack/wiki/images/funnel.png" alt="Tubelib Funnel" width="50%" height="50%"/></th> <th>Tubelib Funnel</th> <th colspan="2">tubelib_addons1:funnel</th> </tr> 
   <tr> <td>States:</td> <td colspan="2">"empty", "loaded", "full"</td> </tr> 
   <tr> <td>Features:</td> <td colspan="2">-</td> </tr> 
</table>

#### Supported Commands:
* "**chest_state**": read the state of the chest
  * via SmartLine Controller: `chest`
  * via SaferLua Controller: `$get_status(num)`




## Fast Pusher

The Fast Pusher is similar to the standard Pusher, but it works with double speed (one item every second).


<table> 
   <tr> <th><img src="/joe7575/techpack/wiki/images/fast_pusher.png" alt="Fast Pusher" width="50%" height="50%"/></th> <th>Fast Pusher</th> <th colspan="2">tubelib_addons1:pusher_fast</th> </tr> 
   <tr> <td>States:</td> <td colspan="2">"running", "stopped", "standby", "blocked", "defect"</td> </tr> 
   <tr> <td>Features:</td> <td colspan="2">-</td> </tr> 
</table>

#### Supported Commands:
* "**control**": turn the device/block "on" or "off"
  * via SmartLine Controller: `switch`
  * via SaferLua Controller: `$send_cmnd(num, text)`
* "**state**": read the state of the block
  * via SmartLine Controller: `state`
  * via SaferLua Controller: `$get_status(num)`




## Protected Chest

[[/images/tl_chest.png]] 

The Protected Chest is useful in protected areas (by means of any protection mod). Only players with
interaction rights on that position can take/put item from/to the chest.
The Chest supports commands to read the last player action (player-name, take/put, item-name)
and the chest state ("empty", "loaded", "full").  
The chest returns "loaded" when it is not empty and not "full",  
"full" is returned, when no empty stack is available.  
If the chest is programmed with a block number by means of the Tubelib Programmer, the chest
sends an "on" command after each player interaction, followed by an "off" command one second later.


<table> 
   <tr> <th><img src="/joe7575/techpack/wiki/images/tl_chest.png" alt="Tubelib Protected Chest" width="50%" height="50%"/></th> <th>Tubelib Protected Chest</th> <th colspan="2">tubelib_addons1:chest</th> </tr> 
   <tr> <td>States:</td> <td colspan="2">"empty", "loaded", "full"</td> </tr> 
   <tr> <td>Features:</td> <td colspan="2">sends an "on" event on each player interaction (take/put items), followed by an "off" event one second later<br />Programmer support (store node numbers)</td> </tr> 
</table>

#### Supported Commands:
* "**chest_state**": read the state of the chest
  * via SmartLine Controller: `chest`
  * via SaferLua Controller: `$get_status(num)`
* "**action**": read the action "take"/"put" and the name of the item
  * via SaferLua Controller: `$get_player_action(num)`




## Detector

[[/images/detector.gif]]

The Detector is a special kind of tube block that outputs an event when an item passes through.


<table> 
   <tr> <th><img src="/joe7575/techpack/wiki/images/addons1_detector.png" alt="Tubelib Detector" width="50%" height="50%"/></th> <th>Tubelib Detector</th> <th colspan="2">tubelib_addons1:detector</th> </tr> 
   <tr> <td>States:</td> <td colspan="2">-</td> </tr> 
   <tr> <td>Features:</td> <td colspan="2">sends an "on" event every time an item goes through, followed by an "off" event one second later</td> </tr> 
</table>

#### Supported Commands: -




## Liquid Sampler

[[/images/watersampler.png]]

The Liquid Sampler is used to collect water or other bucket registered liquids.
The Liquid Sampler has to be placed into water/liquids and need empty buckets to operate.
The Liquid Sampler takes one bucket water every 8 seconds.


<table> 
   <tr> <th><img src="/joe7575/techpack/wiki/images/watersampler.png" alt="Liquid Sampler" width="50%" height="50%"/></th> <th>Liquid Sampler</th> <th colspan="2">tubelib_addons1:liquidsampler</th> </tr> 
   <tr> <td>States:</td> <td colspan="2">"running", "stopped", "standby", "blocked", "defect"</td> </tr> 
   <tr> <td>Features:</td> <td colspan="2">-</td> </tr> 
</table>

#### Supported Commands:
* "**control**": turn the device/block "on" or "off"
  * via SmartLine Controller: `switch`
  * via SaferLua Controller: `$send_cmnd(num, text)`
* "**state**": read the state of the block
  * via SmartLine Controller: `state`
  * via SaferLua Controller: `$get_status(num)`



