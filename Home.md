IDE.nvim is an _UI-centric_ plugin where you can create, configure, build and debug your projects.
This plugin provides API for create new project types and an internal graphic library for fast UI creation.

# Installation
```lua
use {
  "Dax89/IDE.nvim",  
  requires = { 
       {"nvim-lua/plenary.nvim"},
       {"rcarriga/nvim-notify"},   -- Notifications Popup (Optional)
       {"stevearc/dressing.nvim"}, -- Improved UI (Optional)
       {"mfussenegger/nvim-dap"} , -- DAP Support (Optional)
       {"rcarriga/nvim-dap-ui"},   -- DAP-UI Support (Optional)
    }
}
```

### Dependencies
- [Plenary](https://github.com/nvim-lua/plenary.nvim): Provides easier Path and Job management.
- [Dressing](https://github.com/stevearc/dressing.nvim): Improves `vim.ui.select` and `vim.ui.input` appearance _(optional)_.
- [DAP](https://github.com/mfussenegger/nvim-dap): Debugging support _(optional_).
- [DAP-UI](https://github.com/rcarriga/nvim-dap-ui): Provides an IDE-Like UI for DAP _(optional)_.

# API Documentation
- Project (WIP)
- UI (WIP)

# License
IDE.nvim is released under MIT License