* Save and close all buffers: `:wqa`
* vim terminal `:term`
* prepend all selected lines with `#` while in visual mode: `:norm I#`

## vim tags
* Generate tags file: `ctags`
* Jump to function under cursor: `Ctrl-]`
  * alternatives: `g<LeftMouse>`/`<C-LeftMouse>`
* Jump back: `Ctrl-t`
* Jump to name: `:ta <name>`
* Show tag stack: `:tags`

## vimdiff

* switch between buffers `ctrl-w ctrl-w`
* Go to next difference `]c`
* previous difference `[c`
* Select conflict from local `:diffget LO` or `:diffget //2`
* Select conflict from remove `:diffget RE` or `:diffget //3`
* open/close folded text respectively: `zo`/`zc`