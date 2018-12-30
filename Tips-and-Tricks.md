* [[How to make a Cobblestone Generator|Tips-and-Tricks#how-to-make-a-cobblestone-generator]]
* [[How to make an Item Collector|Tips-and-Tricks#how-to-make-an-item-collector]]
* [[How to make a hidden door|Tips-and-Tricks#how-to-make-a-hidden-door]]


## How to make a Cobblestone Generator
  
[[/images/cobblegen.gif]]

(Works only if Cobblestone generation is enabled, ask your admin)
For the Cobblestone Generator you need a Quarry and a Sequencer.  
The Quarry has to be configured like:  
[[/images/cobblegen_quarry.png]]  

And the Sequencer has to be configured like:  
[[/images/cobblegen_sequencer.png]]  
The used number has to be the number of the Quarry, which in this case is turned on/off every 5 seconds.
If you have a laggy server, you have to increase the second offset value.  

Together with Grinder and Automatic Gravel Sieve you can mine endless ores. 


## How to make an Item Collector
  
[[/images/collector.png]]

To collect all items from a couple of furnaces or machines a funnel can be used.
In addition it shows the activity/throughput of the machines.



## How to make a hidden door
  
[[/images/hiddendoor.gif]]  

For the hidden door you need two Tubelib Gate Blocks and a SmartLine Player Detector.
The Gate Blocks formspec allow to select one of 20 different textures, like stones, steels, woods, etc.
The SmartLine Player Detector has to be programmed with the numbers of the two Gate Blocks.
If only dedicated players should be able to open the door, enter the player names into the Player Detector.
Of course, for a real hidden door you have to place the Player Detector behind the door and not in front of.

