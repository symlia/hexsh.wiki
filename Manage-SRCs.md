
Its very very Simple to create a "src" module for HexSh. you only need to follow these steps.

1. Create the Correct folders!
```
├───YOURADDONNAME
│   └───lua
│       └───hexsh
│           └───src_addonname (src_ is important!)
│               └───sh_init.lua (from this flile you load the needed files!)
|______________________________
```
2. Wirte Code to load your files correctly!
```
YOURGLOBAL = HexSh.Srcs["src_YOURFOLDER"]
-- example: HexSh.TestSystem = HexSh.Srcs["src_testsystem"]
local dir = "hexsh/src_testsystem"

if (SERVER) then 
    -- For Server
    include(dir.."/sv_init.lua")

    -- For Client
    AddCSLuaFile(dir.."/cl_init.lua")
end

if (CLIENT) then 
    -- For Client
    include(dir.."/cl_init.lua")
end

--for Shared
AddCSLuaFile(dir.."/sh_index.lua")
include(dir.."/sh_index.lua")
```

3. Look at the HexSh Interface and see if the "src_" module registered!
4. Made a good Script!