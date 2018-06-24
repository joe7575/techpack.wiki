# SaferLua Controller

The SaferLua Controller is heavily based on [[SaferLua|safer_lua]], a Lua sandbox for safe and secure Lua programs.

All available function to control other nodes are documented in game (Lua controller menu).

The controller needs battery power to work. The battery has to be placed near the controller (1 node distance).
The needed battery power is directly dependent on the CPU time the controller consumes.

Thus, it is important to reduce the controller execution time as much as possible.

One possibility is to increase the cycle time for code blocks via the ``ticks`` counter:

    if ticks % 10 == 0 then
        -- code block to do the job...
    end

This block will be executed only every 10 ticks (every 10 seconds).








