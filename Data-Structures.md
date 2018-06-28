# THIS IS WORK IN PROGRESS

It is not possible to easily control the memory usage of a Lua table at runtime. Therefore, Lua tables can't be used for [[SaferLua Controller]] programs. Because of this, there are the following alternatives, which are secure shells over the Lua table type:

## Array
Arrays are lists of elements, which can be addressed by means of an index. An index must be an integer number. The first element in an array has the index value 1. Arrays have the following methods:
- add(value)        - add a new element at the end of the array
- set(idx, value)   - overwrite an existing array element on index `idx`
- get(idx)          - return the value of the array element on index `idx`
- remove(idx)       - remove the array element on index `idx`
- insert(idx, val)  - insert a new element at index `idx` (the array becomes one element longer)

Example:

    a = Array(1,2,3,4)     --> {1,2,3,4}
    a.add(6)               --> {1,2,3,4,6}
    a.insert(5,7)          --> {1,2,3,4,7,6}
    a.remove(3)            --> {1,2,4,7,6}
    a.insert(1, "hello")   --> {"hello",1,2,4,7,6}

## Store
Unlike arrays, which are indexed by a range of numbers, stores are indexed by keys, which can be a strings or numbers. The main operations on a store are storing a value with some key and extracting the value given the key.
The store is has the following methods:
 - set(key, val)   -- store the value `val` behind the keyword 'key'
 - get(key)
 - del(key)

Example:

    s = Store()            --> {}
    s.set("val", 12)       --> {val = 12}
    s.get("val")           --> returns 12
    s.set(0, "hello")      --> {val = 12, [0] = "hello"}
    s.del("val")           --> {[0] = "hello"}

Lookup(val, ...) as "true" list with:
 - add(val)
 - del(val)
 - has(val)