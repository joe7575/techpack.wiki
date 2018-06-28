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
 - no table constructor {..}, see [[Data Structures]] for comfortable alternatives
 - limited runtime environment

* [[Data Structures]]
* [[Examples]]