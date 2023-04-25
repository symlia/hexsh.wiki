## Register a Script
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

## Extended Script

If the base find the scripts with the correct init, then the base add some tables!

ConfigTable
```
 -> HexSh.Config["src_youraddonname"] <-

 you can reach it with:
   -> HexSh:GetConfig("src_youraddonname")
   -> local cfg = HexSh.Config["src_youraddonname"]
```
IngameConfigTable
```
 -> HexSh.Config.IConfig["src_youraddonname"] <-

 you can reach it with:
   -> HexSh:GetIConfig("src_youraddonname")
   -> local cfg = HexSh.Config.IConfig["src_youraddonname"]
```


Maininformations Table
```
- This is the Table with all informations did your script have
  -> HexSh.Srcs["src_youraddonname"]
  
  You not have to use it, but its more sorted & better to code.
  
  Recommended use:
    -> YOURGLOBAL = HexSh.Srcs["src_youraddonname"]
```

Use the Language Option
```
The Language option is a good way to use mulitple Languages. 
it very Simple to use if you follow theese steps:

1. Create Folder & Files
├───YOURADDONNAME
│   └───lua
│       └───hexsh
│           └───src_youraddonname
│               └───language
│                   └───eng.lua
|______________________________

2. Write in the eng.lua
HexSh:addLanguage("src_youraddonname", "eng", {
     ["test.phrase"] = " TestPhrase",
})

3. Get Phrase
 -> HexSh:L("src_youraddonname", "test.phrase")

4. Test it!

```