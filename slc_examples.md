* [[Flashing Signal Tower|Examples#flashing-signal-tower]]
* [[Hello World|Examples#hello-world]]
* [[Monitoring Chest & Furnace|Examples#monitoring-chest--furnace]]
* [[Harvester Fuel Control|Examples#harvester-fuel-control]]
* [[Balancer|Examples#balancer]]


## Flashing Signal Tower
A simple example with 4 rules to generate a flashing Signal Tower.
The rules are executed every 4 seconds, each rule with a different
delay time ("after"), which leads to this flashing pattern.

[[/images/slc_ex1_form.png]]

[[/images/slc_ex1_animation.gif]]



## Hello World
"Hello world" example with output on the Display.
Both rules are executed only once ("Initial after start").

[[/images/slc_ex2_form.png]]

[[/images/slc_ex2_animation.png]]


## Monitoring Chest & Furnace
More realistic example to output Pusher states on the Display.
If the Pusher state is not running, output the state to the display.
The three rules request the Pusher states every 10 seconds and
output the retrieved state to the display, referenced via the '*' character.

[[/images/slc_ex3_form.png]]

[[/images/slc_ex3_animation.png]]


## Harvester Fuel Control
To pump only the necessary amount of fuel into the Harvester (or Quarry),
the following example can be used.
It uses two rules, executed every 30 seconds.
One rule turns the fuel Pusher on, the other rule turns the Pusher off after 28 seconds.
The second rule will be executed if condition 1 was true (condition reference).

[[/images/slc_ex4_form.png]]

[[/images/slc_ex4_animation.png]]


## Balancer
The Autocrafter need one or more items depending on the recipe to craft the output.
For example the rail recipe need 2 wood and 6 steel items to generate 18 rail items.
This unequal ratio of items could lead to the situation that the Autocrafter inventory
is full of wood but has no steel.

To prevent inventory overloads, the following "balancer" example can be used.  
It reads the counters of the input Pushers to control the item flow ratio, which
in this case has to be 2:6  

The balancer rule checks the both Pushers every 10 seconds. It the configured
ratio is missed, one Pusher will be stopped for 9 seconds.

[[/images/slc_ex5_form.png]]

[[/images/slc_ex5_animation.png]]

