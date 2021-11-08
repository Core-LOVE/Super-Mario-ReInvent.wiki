# File
**File** is a module for various file-related opertaions, such as opening, reading and etc. It's almost ALWAYS recommended to use **File** module instead of **io**, since **File** can search stuff within three folders (in order): 
* Level's folder
* Episode's folder 
* Game's folder<br />

Not only that, but **File** module simplifies some operations and etc.

## Fields
**File.levelPath** (string) - contains filepath to current level.<br />

**File.episodePath** (string) - contains filepath to current episode.<br />

**File.gamePath** (string) - contains filepath to game.<br />

## Functions
**File.exists(name (string), searchPlaces (nil, table))** - Returns found filepath (string) or nil, if it wasn't found.<br />

**File.open(name (string), mode (nil, string))** - Equivalent of **io.open**, but it also searches for file.<br />

**File.read(name (string), mode (string))** - **File.open**, but it reads file and returns its content.<br />

**File.lines(name (string))** - Equivalent of **io.lines**, but it also searches for file.<br />

## Example Code

```lua
local file = File.exists("hello.txt")
print(file)
--Will print filepath or nil, depending on file's existance. (Also console should be enabled)
```

```lua
local file = File.exists("hello.txt", {
    'world/',
    'universe/'
})
print(file)
--Will print filepath or nil, depending on file's existance, and if file exists at least in those folders.
```