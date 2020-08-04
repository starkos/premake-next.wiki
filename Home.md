```lua
local file1 = prj:select({ files = 'Hello.cpp' })
local fileCfg = file1:select({ configurations = 'Debug' })
local defines = fileCfg:fetch('defines')
```