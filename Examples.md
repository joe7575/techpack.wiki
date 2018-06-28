# THIS IS WORK IN PROGRESS

## Simple Counter
`init` code, executed first:

    a = 1

`loop` code, executed cyclically:

    a = a + 1
    $print("a = ", a)

end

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

`$get_status("1034")` is the command to read the status string from a tubelib compatible node, like Pushers, Harvester, Quarry, and so on.

`$display("0665", 3, "Tree full")` is the command,to write the text line "Tree full" in row 3 of the display with number "0665".

