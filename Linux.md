# Tools

* `stress` puts configurable load on the local system.
* `xargs` will take input and use as arguments to another command
  * `ls | head -n 1 | xargs cat` will list files in directory, take first file, and use it as the argument for `cat`
  * `ls | head -n 1 | xargs -I <token> mv <token> ~/` will list files in directory, take first file, and use it in `mv` where `<token>` is placed
* `c++filt [mangled-string]` To de-mangle a function string from a stack trace
* `wc -l <filename>` counts number of lines of a file'
* `date -d "@$TIMESTAMP"` convert unix timestamp to date

## Top

* <kbd>shift</kbd>+<kbd>m</kbd> will sort by memory usage
* <kbd>shift</kbd>+<kbd>f</kbd> will open an interactive menu
  * <kbd>s</kbd> will select the highlighted field as sorted field

# Resources

* `/usr/share/dict/words` for a list of English words in alphabetical order
* `/usr/share/dict/propernames` for a list of names in alphabetical order