```lua
-- configuration for Project1 common to all workspaces
local prj1 = global:select({ projects='Project1' })

-- all DLL configuration
local prj1 = global:select({ kind='SharedLib' })
```