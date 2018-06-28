# THIS IS WORK IN PROGRESS

SaferLua [safer_lua] is a programming mod/library with a subset of the language Lua for safe and secure Lua sandboxes with:
 - limited code length
 - limited execution time
 - limited memory use
 - limited possibilities to call functions

All these limits should prevent any server damage or crashes and thus allow Lua sandboxes for ingame Lua computers and robots, like the [[SaferLua Controller]].

SaferLua follows the standard Lua syntax with the following restrictions:
 - no loops (for, while, repeat)
 - no functions (at the moment)
 - no table constructor {..}, see [[]] for comfortable alternatives
 - restricted runtime environment


## Runtime environment

SaferLua application are divided in two parts:
 - init code, executed first and only once
 - loop code, executed every second


### Example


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

SaferLua has a limited number of supported functions:
 - math.floor
 - math.abs
 - math.max
 - math.min
 - math.random
 - tonumber
 - tostring
 - type
 - print

SaferLua applications like the Lua Controller have additional commands like the ``$print``.
All commands start with the character '$', like ``$get_status()`` or ``$send_cmnd()``


### Store


Store is a secure shell over the Lua table type.
It can be used for records ``{key = value}`` and lists ``{1,2,3,4}``
 
For records:

    tbl = Store()        --> {}
    tbl.set(key,value)   --> {key = value}
    tbl.get(key)         --> returns value


'key' can be a number or string  
'value' can be number, string, boolean, or Store  

Example: tbl.set("a","test")
 
For lists::

    tbl = Store(1,2,3,4)  --> {1,2,3,4}
    tbl.insert(pos, value)
    tbl.remove(pos)

'pos' must be a number


Available Methods:

    tbl.set(key, value)      --> add/set a value
    tbl.get(key)	            --> read a value
    tbl.size()               --> return the calculated table size
    tbl.insert(pos, value)   --> insert value at 'pos' into the list
    tbl.remove(pos)          --> return and remove the value at 'pos' from the list
    tbl.sort()               --> sort the list
    tbl.dump()               --> format the list as string for debugging purposes

