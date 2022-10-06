### Create a new Builder
Builders are the real brain of `IDE.vim`, it manages build modes, targets, command line arguments, debugging, dependencies and more, for this reason they are very specific, it's possibile to have more builders for a project, but only one can be active.<br>
It's also possible to inherit from existing builders in order to create a more specialized one.

Let's implement a generic Node Builder (which uses `npm`):

```lua
-- This file must be called init.lua and placed inside ide/projects/[filetype]/builders/[builderid]/

local Utils = require("ide.utils")
local Path = require("plenary.path") -- We need path management
local Builder = require("ide.base.builder")

local Node = Utils.class(Builder) -- Inherit from 'Builder'

function Node:get_type()
    return "node" -- Returns the type of this Builder (used internally)
end

function Node:create() -- This method is called when a project is created
  -- The current project is available as 'self.project'
  --
  -- Initialize the project with 'npm' by executing 
  -- the command in the source directory.
  --
  -- execute() runs a subprocess synchronously
  self.project:execute("npm", {"init", "-y"}, {src = true})

  -- Load package.json and change the project's name
  local packagepath = Path:new(self.project:get_path(), "package.json")

  if not packagepath:is_file() then
      error("package.json not found")
  end

  local p = Utils.read_json(packagepath)
  p.name = self.project:get_name()
  Utils.write_json(packagepath, p)
end

function Node:build() -- Install some dependencies when build is called
    local args = {
        "install",
        "--save",
        "lodash", "jquery"
    }

    -- new_job() runs a subprocess asynchronously
    -- 'state' will be removed automatically
    self.project:new_job("npm", args, {
      title = "Installing Dependencies...", -- Job's title
      state = "build",                      -- Change project's state to 'build'
      src = true,                           -- Run command in source directory
      onexit = function()                   -- When the process is completed...
        vim.notify("Build completed!")
      end
   })
end

return Node