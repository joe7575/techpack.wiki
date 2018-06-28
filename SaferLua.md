# THIS IS WORK IN PROGRESS

SaferLua [safer_lua] is a programming mod/library with a subset of the language  [Lua](https://www.lua.org/manual/5.1/) for safe and secure Lua sandboxes with:
 - limited code length
 - limited execution time
 - limited memory use
 - limited possibilities to call functions

All these limits should prevent any server damage or crashes and thus allow Lua sandboxes for ingame Lua computers and robots, like the [[SaferLua Controller]].

SaferLua follows the standard Lua syntax with the following restrictions:
 - no loops (for, while, repeat)
 - no functions (at the moment)
 - no table constructor {..}, see [[Data Structures]] for comfortable alternatives
 - limited runtime environment

SaferLua directly supports the following standard functions:
 - math.floor
 - math.abs
 - math.max
 - math.min
 - math.random
 - tonumber
 - tostring
 - type
 - print

Further functions and commands may be available by the mod using SaferLua.
_Commands_ are functions to control the game environment like for [[TechPack nodes|nodes]].
All _Commands_ start with the character '$', like `$print()` `$event()`.

Further reading:
* [[Events and Loops]]
* [[Data Structures]]

See also:
* [SaferLua Controller examples[|Examples]]