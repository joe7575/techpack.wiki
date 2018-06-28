The SaferLua Controller distinguishes between the initialization phase (just after the controller was started) and the continuous loop phase, in which the normal code is executed. 

## Init
During the initialization phase the function `init()` is executed once. The `init()` function is typically used to initialize variables, clean the display are reset other nodes:

    # initialize variables
    counter = 1
    table = Store()
    player_name = "unknown"

    # reset nodes
    $clear_screen("0123")      -- "0123" is the number of the display
    $send_cmnd("2345", "off")  -- turn off the node with the number "2345"

# Loops


# Events