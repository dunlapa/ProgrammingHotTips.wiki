* Save and close all buffers: `:wqa`
* vim terminal `:term`
* prepend all selected lines with `#` while in visual mode: `:norm I#`
* `ciw` deletes current word regardless of position and switches to insert mode
* [Anti-patterns](https://sanctum.geek.nz/arabesque/vim-anti-patterns/)

# Navigation

* [General navigation](vimdoc.sourceforge.net/htmldoc/motion.html#motion.txt)
* `vf(` will visual block to the next left paren
* `vt(` will visual block just before the next left paren
* `*` searches for the word under the cursor

## Jump

* `H` cursor to top of screen
* `M` cursor to middle screen
* `L` cursor to bottom of screen
* `zt` move screen so cursor at top
* `zz` move screen so cursor at middle
* `zb` move screen so cursor at bottom
* `''` (two single quotes) jump to last line before jumping
* `'.` jump to last edit
* `"` jump to last position

# Copy/Paste

* Can get previously yanked text using [registers](https://superuser.com/a/102828)
  * `"1p` will paste the previously yanked text
  * `"0p` is the same as `p` and pastes the last yanked text
* `"*` or `"+` are registers to the system's clipboard
  * `"*P` will paste whatever is in the system clipboard
  * `"+yy` will copy the current line to the system clipboard
  * `"+p` seems to paste from system clipboard into vim

# Visual Mode

* While in (any of the three) Visual mode(s), pressing `o` will move the cursor to the opposite end of the selection. In Visual Block mode, you can also press `O`, allowing you to position the cursor in any of the four 
* If you have some yanked text, pressing `p` or `P` while in Visual mode will replace the selected text with the already yanked text. (After this, the previously selected text will be yanked.)
* Press `gv` in Normal mode to restore your previous 
* It's really worth it to check out the register functionality in Vim: `:help registers`.
* If you're still eager to use the mouse-juggling middle-mouse trick of common unix copy-n-paste, or are into bending space and time with `i_CTRL-R<reg>`, consider checking out `:set paste` and `:set pastetoggle`. (Or in the latter case, try with i_CTRL-R_CTRL-O..) 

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