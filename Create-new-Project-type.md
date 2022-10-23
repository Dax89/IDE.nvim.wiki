The `Project` class allows to detect or create a new project type, everything begins by checking its _filetype_.<br>
Here is an example for a C++/CMake project type detection:

```lua
-- This file must be called init.lua and placed inside ide/projects/[filetype]
local Utils = require("ide.utils")
local Project = require("ide.base.project")

local Cpp = Utils.class(Project) -- Inherit from 'Project'

function Cpp:get_type()
  return "cpp" -- Return the filetype for this project
end

function Cpp:create() 
  -- This function is called when a new project is created
end

function Cpp.get_root_pattern() -- Here is where the magic begins, check is a "static" method
  return {
    patterns = {
      ["CMakeLists.txt"] = { builder = "cmake" }, -- Check if is a CMake project and create the Builder with id = "cmake"
      ["Makefile"] = { builder = "make" },        -- Check if is a Make project and create the Builder with id = "make"
    }
  }
end

return Cpp
```

See `Project` class alone is quite useless, read how to [Create a Builder](../Create-new-Builder)