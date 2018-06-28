# THIS IS WORK IN PROGRESS

## Simple Counter
`init` code, executed first:

init()

   a = 1

end

``loop`` code, executed cyclically:

loop(ticks, elapsed)

    a = a + 1
    $print("a = ", a)

end

``ticks`` is a counter, incremented for each call of ``loop``.
``elapsed`` is the amount of elapsed time since the last call, relevant 
only if the area was unloaded in the meantime.


## One possibility is to increase the cycle time for code blocks via the ``ticks`` counter:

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

`$get_status("1034")` is the command to read the status string ('running', 'stopped', 'blocked', 'standby', 'fault') from a tubelib compatible node, like Pushers, Harvester, Quarry, and so on.

``$display("0665", 3, "Tree full")`` is the command,to write the text line "Tree full" in row 3 of the display with number "0665".

