* [[Flashing Signal Tower|Examples#flashing-signal-tower]]
* [[Hello World|Examples#hello-world]]
* [[Monitoring Chest & Furnace|Examples#monitoring-chest--furnace]]
* [[Harvester Fuel Control|Examples#harvester-fuel-control]]
* [[Stopwatch|Examples#stopwatch]]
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


## Stopwatch
Stopwatch with highscore list, stored on the Server.
You need the following nodes:
- SaferLua Controller
- SaferLua Battery
- SaferLua Server
- SmartLine Display
- SmartLine Player Detector
- SmartLine Button/Switch

You have to configure the Button/Switch as "switch" and configure the number of the SaferLua Controller to "connect" the switch with the Controller.
When you turn on the switch, the time and the player name are taken. When you turn off the switch again,
the time is calculated and the times of the best three players are shown on the Display.

![Stopwatch](images/stopwatch.png)

init() code:

    -- node numbers
    DISPLAY = "0669"
    SWITCH = "0670"
    DETECTOR = "0671"
    SERVER = "0674"

    $events(true)
    $loopcycle(0)
    $clear_screen(DISPLAY)

    -- read highscore data from Server, if available
    -- otherwise generate a new 'Store'
    highscore = $server_read(SERVER, "highscore") or Store()

loop() code:

    if event then
        if $get_input(SWITCH) == "on" then
            time = $get_ms_time()
            name = $playerdetector(DETECTOR)
            $display(DISPLAY, 1, "running")
        elseif $get_input(SWITCH) == "off" then
            $display(DISPLAY, 1, "stopped")
            time = $get_ms_time()  - time
            $display(DISPLAY, 2, "Time: ", time)
            -- store the best (smallest) time only
            time = math.min(highscore.get(name) or 999999, time)
            highscore.set(name, time)
            keys = highscore.keys("up")
            -- output the top three with name and time
            for i, name in keys.next() do
                if i == 4 then break end
                $display(DISPLAY, i+3, name, ": ", highscore.get(name) / 1000.0)
            end
            -- store results on the Server
            $server_write(SERVER, "highscore", highscore)
        end
    end


## Balancer
The Autocrafter need one or more items depending on the recipe to craft the output.
For example the rail recipe need 2 wood and 6 steel items to generate 18 rail items.
This unequal ratio of items could lead to the situation that the Autocrafter inventory
is full of wood but has no steel.

To prevent inventory overloads, the following "balancer" example can be used.  
It reads the counters of the input Pushers to control the item flow ratio, which
in this case has to be 2:6  


init() code:

    -- tubelib numbers
    IN_STEEL = "0761"
    IN_WOOD = "0762"

    -- Recipe: 6 steel + 2 wood gives 18 rails
    NUM_STEEL = 6
    NUM_WOOD = 2
    MAX_DIFF = 10

    $loopcycle(10)

    -- Reset counter
    $clear_counter(IN_STEEL)
    $clear_counter(IN_WOOD)

loop() code:

    -- read counters
    cnt_steel = $get_counter(IN_STEEL)
    cnt_wood = $get_counter(IN_WOOD)
    $print("steel "..cnt_steel..", wood "..cnt_wood)

    -- control ratio
    if cnt_steel/NUM_STEEL > cnt_wood/NUM_WOOD + MAX_DIFF then
        $send_cmnd(IN_STEEL, "off")
    elseif cnt_wood/NUM_WOOD > cnt_steel/NUM_STEEL + MAX_DIFF then
        $send_cmnd(IN_WOOD, "off")
    else
        $send_cmnd(IN_STEEL, "on")
        $send_cmnd(IN_WOOD, "on")
    end
