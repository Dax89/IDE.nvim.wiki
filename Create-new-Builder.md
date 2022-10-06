### Create a new Builder
Builders are the real brain of IDE.vim, it manages build modes, targets, command line arguments, debugging, dependencies and more, for this reason they are very specific, it's possibile to have more builders for a project, but only one can be active.<br>
It's also possible to inherit from existing builders in order to create a more specialized one.