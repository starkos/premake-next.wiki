```lua
-- create a new query, targeting a particular "environment"; 
-- returns the global configuration for that environment
local global = store:query({ system='windows', action='vs2019' })

-- from the global scope, get the configuration for specific workspace
local wks = global:select({ workspaces='Workspace1' }

-- from that workspace, get the configuration for a specific project
local prj = wks:select({ projects='Project1' })
```
