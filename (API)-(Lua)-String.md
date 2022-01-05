# String
**Strings** are a sequence of characters. (https://www.lua.org/pil/2.4.html)<br/>
In SMR there is some new functions for string module.

## Functions
**string.explode(str (string), div (string))** - Function that adds the ability to explode strings. **Example:**<br/>
```lua
local t = string.explode("foo bar", " ")
print(t[1]) --> foo
print(t[2]) --> bar
```