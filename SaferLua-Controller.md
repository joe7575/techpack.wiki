# THIS IS WORK IN PROGRESS

The SaferLua Controller is a small computer, programmable in Lua to control [[TechPack nodes|nodes]].
In contrast to the [[SmartLine Contoller]] this controller allows to implement larger and smarter control and monitoring tasks.

[[/images/sl_controller_inventory.png|SaferLua Controller]]

The Controller form has serval tabs:
 - the `init` tab for the initialization code block (see [[Loops and Events]])
 - the `loop` tab for the main code block (see [[Loops and Events]])
 - the `outp` tab for debugging outputs via `$print()`
 - the `notes` tab for your code snippets or other notes (as clipboard)
 - the `help` tab with informmatiomns to the evalable commands (see [[SL Controller Commands]])

The controller can be programmed in [[SaferLua|safer_lua]], a subset of Lua for safe and secure Lua programs, which can't hurt or crash the Minetest server.

The controller has a menu form with the following tabs:
[[/images/lua_controller_form.png|Controller form]]


The controller needs battery power to work. The battery has to be placed near the controller (1 node distance).
The needed battery power is directly dependent on the CPU time the controller consumes.


Thus, it is important to reduce the controller execution time as much as possible.

One possibility is to increase the cycle time for code blocks via the ``ticks`` counter:

    if ticks % 10 == 0 then
        -- code block to do the job...
    end

This block will be executed only every 10 ticks (every 10 seconds).

## Real example: Monitoring chest & furnace

init() code:

    DISPLAY = "1234"
    min = 0
    
loop() code:

    -- call code every 60 sec
    if ticks % 60 == 0 then
      -- output time in minutes
      min = min + 1
      $display(DISPLAY, 1, min, " min")
    
      -- Cactus chest overrun
      sts = $get_status("1034") -- read pusher status
      if sts == "blocked" then $display(DISPLAY, 2, "Cactus full") end
    
      -- Tree chest overrun
      sts = $get_status("1089")  -- read pusher status
      if sts == "blocked" then $display(DISPLAY, 3, "Tree full") end
    
      -- Furnace fuel empty
      sts = $get_status("2895")  -- read pusher status
      if sts == "standby" then $display(DISPLAY, 4, "Furnace fuel") end
    end

``$get_status("1034")`` is the command to read the status string ('running', 'stopped', 'blocked', 'standby', 'fault') from a tubelib compatible node, like Pushers, Harvester, Quarry, and so on.

``$display("0665", 3, "Tree full")`` is the command,to write the text line "Tree full" in row 3 of the display with number "0665".

All available commands to control other nodes are documented in game (Lua controller menu).

The controller will be restarted (init() is called) every time the Minetest server starts again.
To store data non-volatile a Server node is available, which can be addressed via the commands ``$server_read()`` and ``$server_write()``. The Server node can be placed everywhere. It can also be used for communication purposes between several Controllers.



