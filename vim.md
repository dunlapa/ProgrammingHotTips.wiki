* Save and close all buffers: `:wqa`
* vim terminal `:term`
* prepend all selected lines with `#` while in visual mode: `:norm I#`
* `"*` or `"+` are registers to the system's clipboard
  * `"*P` will paste whatever is in the system clipboard
  * `"+yy` will copy the current line to the system clipboard

# Splitting Window

* `ctrl-w v` to split vertically
* `ctrl-w s` to split horizontally
* `ctrl-w q` to close current split window
* `ctrl-w [direction_key]` to move between split windows
* `ctrl-w >` `ctrl-w <` resizes vertical splits
* `ctrl-w +` `ctrl-w -` resize horizontal splits

# vim tags ([good resource](https://andrew.stwrt.ca/posts/vim-ctags/))

* Generate tags file: `ctags`
  * Generate from current directory: `ctags -R .`
* Jump to function under cursor: `Ctrl-]`
  * alternatives: `g<LeftMouse>`/`<C-LeftMouse>`
* Jump back: `Ctrl-t`
* Jump to name: `:ta <name>`
* Show tag stack: `:tags`

# vimdiff

* switch between buffers `ctrl-w ctrl-w`
* Go to next difference `]c`
* previous difference `[c`
* Select conflict from local `:diffget LO` or `:diffget //2`
* Select conflict from remove `:diffget RE` or `:diffget //3`
* open/close folded text respectively: `zo`/`zc`