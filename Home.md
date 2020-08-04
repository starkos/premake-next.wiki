```lua
local wks = store:query():select({ workspaces='Workspace1' })

-- this project inherits values from the workspacae
local prj1 = wks
  :select({ projects='Project1' })
  :inheritValues()

-- this project does not inherit workspace values
local prj2 = wks
  :select({ projects='Project2' })

-- inheritance can be enabled at the individual field level
prj2:inheritValues():fetch('defines')

-- get all configuration specific to the Win64 debug build, without 
-- inheriting anything from the project. This was really difficult to do
-- in the previous system
local files = prj2:
  select({ platforms='Win64', configurations='Debug' })
```