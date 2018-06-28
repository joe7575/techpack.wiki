# THIS IS WORK IN PROGRESS

It is not possible to easily control the memory usage of a Lua table at runtime. Therefore, Lua tables can't be used for [[SaferLua Controller]] programs. Because of this, there are the following alternatives, which are secure shells over the Lua table type:

## Arrays
_Arrays_ are lists of elements, which can be addressed by means of an index. An index must be an integer number. The first element in an _array_ has the index value 1. _Arrays_ have the following methods:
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

## Stores
Unlike _arrays_, which are indexed by a range of numbers, _stores_ are indexed by keys, which can be a strings or numbers. The main operations on a _store_ are storing a value with some key and extracting the value given the key.
The _store_ has the following methods:
 - set(key, val)   - store the value `val` behind the keyword 'key'
 - get(key)       
 - del(key)

Example:

    s = Store()            --> {}
    s.set("val", 12)       --> {val = 12}
    s.get("val")           --> returns 12
    s.set(0, "hello")      --> {val = 12, [0] = "hello"}
    s.del("val")           --> {[0] = "hello"}

## Sets
A set is an unordered collection with no duplicate elements. The basic use of a set is to test if an element is in the set, e.g. if a player name is stored in the set.
Lookup(val, ...) as "true" list with:
 - add(val)
 - del(val)
 - has(val)