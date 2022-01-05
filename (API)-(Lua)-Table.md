# Table
**Tables** are data structure available in Lua (https://www.lua.org/pil/2.5.html). <br />
In SMR there is a few new functions for them, which you may find useful.

## Functions
**table.copy(origTable (table))** - table is kind of like dynamically allocated object (your program only manipulates references (or pointers) to them), so it returns completely new table object.<br />
**table.icopy** - Same as **table.copy**, except it returns table with only numeric keys.<br />
**table.deepcopy** - Same as **table.copy**, except it also copies original table's metatable.<br />
**table.ideepcopy** - Same as **table.icopy**, except it also copies original table's metatable.<br />
**table.merge(firstTable (table), secondTable (table))** - Merges two tables together into new one. Returns new table.<br />
**table.imerge** - Same as **table.merge**, except it accounts only for numeric keys when merging.<br />
**table.deepmerge** - Same as **table.merge**, except it also merges their metatables.<br />
**table.ideepmerge** - Same as **table.deepmerge**, except it accounts only for numeric keys when merging.<br />
**table.find(tb (table), value (can be any type))** - Searches through table to find key that represents needed value. Returns that key.<br />
**table.ifind** - Same as **table.find**, except it searches only in numeric keys.<br />
**table.findall** - Almost same as **table.find**, except it returns table of keys which contain same value.<br />
**table.ifindall** - Same as **table.findall**, except it searches only in numeric keys.<br />
**table.contains(tb (table), value (can be any type))** - Checks if any of table's keys have needed value. Returns true if it does, nil if it doesn't.<br />
**table.icontains** - Same as **table.contains**, except it searches only in numeric keys.<br />
**table.map(origTable (table))** - Returns lookup table.<br />
**table.unmap(origTable (table))** - Turns lookup table into normal one.<br />
**table.reverse(origTable (table))** - Reverses the order of keys and returns new table object with results.<br />
**table.random(tb (table), min, max)** - Acts like **math.random**, except it returns random key from table.<br />
**table.irandom** - Same as **table.random**, except it searches only in numeric keys.<br />
**table.get(origTable (table), arg2 (can be either function or table))** - Returns new table object with entries from original table. arg2 can be used to sort out unneeded keys. **Example:**<br />
```lua
local t = {
    {id = 1, meow = 0},
    {id = 2, meow = 1},
    {id = 3, meow = 0},
}

local n = table.get(t, function(a)
    return (a.id == 2 and a.meow == 1)
end)
```