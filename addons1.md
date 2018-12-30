# Quarry, Grinder, Harvester, Fermenter, Reformer, ...

Quarry, Grinder, Harvester, Fermenter, Reformer, and others are nodes of the Tubelib extension [tubelib_addons1]

Quarry and Harvester allow the automated mining and farming. Both nodes need "Bio Fuel" to work, which
can be produces by means of Fermenter and Reformer.


## Quarry

The Quarry digs a hole with 5x5 nodes large and up to 100 nodes deep. It starts with the node in front of it (here the blue block).

[[/images/tutorial10.png|quarry]]

The quarry depth and the start level can be configured. A level of 0 is the level of the Quarry itself. 
A level of -1 corresponds to the blue block from the image above.
The Quarry is able to dig different kinds of the following nodes: cobble, stone, dirt, sand, but also snow, ice, and corals.
The Quarry digs one node every 4 seconds.	It requires one item Bio Fuel per 16 nodes.

[[/images/tutorial11.png|quarry_form]]


## Grinder

The Grinder grinds all kinds of cobblestone to gravel, gravel to sand, and sand to clay, and more.


## Harvester

The Harvester is used to farm crops and trees.  The machine is able to harvest an square area of up to 33x33 nodes (radius = 16).
The Harvester has to be placed in the middle of the harvesting area.
The Harvester processes one ground node every 4 seconds. 
It requires one item Bio Fuel per 20 nodes.

[[/images/tutorial12.png|harvester]]

The primary function of the Harvester is to dig trees to produce wood and leaves. The leaves are needed to produce Bio Fuel.

## Fermenter and Reformer

[[/images/tutorial13.png|fermenter]]

The Fermenter is able to obtain Bio Gas from any leaves (provided by the Harvester).
The Fermenter obtains one Bio Gas item every 4 seconds from 2 leave items.

[[/images/tutorial14.png|reformer]]


The Reformer is able to generate one Bio Fuel item every 6 seconds from 4 Bio Gas items.
This Bio Fuel is needed by Quarry and Harvester.


## Autocrafter

The Autocrafter allows the automated crafting of items based on configured recipes.
It can craft one item every two seconds.


[[/images/tutorial15.png|autocrafter]]

[[/images/tutorial16.png|autocrafter_form]]


## Funnel, Fast Pusher

The Funnel collects dropped items and stores them in its inventory. 
Items are sucked up when they are dropped on top of the funnel node.

[[/images/tutorial17.png|funnel]]

The Fast Pusher is similar to the standard Pusher, but it works with double speed (one item every second).


## Protected Chest

[[/images/tl_chest.png]] 

The Protected Chest is useful in protected areas (by means of any protection mod). Only players with
interaction rights on that position can take/put item from/to the chest.
The Chest supports commands to read the last player action (player-name, take/put, item-name)
and the chest state ("empty", "loaded", "full").  
The chest returns "loaded" when it is not empty and not "full",  
"full" is returned, when no empty stack is available.  
If the chest is programmed with a node number by means of the Tubelib Programmer, the chest
sends an "on" command after each player interaction, followed by an "off" command one second later.

## Detector

[[/images/detector.gif]]

The Detector is a special kind of tube node that outputs an "on" command when an item passes through, followed by an "off" command one second later.

## Liquid Sampler

[[/images/watersampler.png]]

The Liquid Sampler is used to collect water or other bucket registered liquids.
The Liquid Sampler has to be placed into water/liquids and need empty buckets to operate.
The Liquid Sampler takes one bucket water every 8 seconds.
