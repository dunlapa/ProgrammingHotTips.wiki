# Navigation
* `cd -` will navigate to previous location regardless of directory structure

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

# Bash scripting

* Execute command on <kbd>Ctrl</kbd>+<kbd>c</kbd>
  * `trap 'some_executable_function' SIGINT`
* Add color to text with `echo` ([ANSI escape codes](https://en.wikipedia.org/wiki/ANSI_escape_code))
```
Black        0;30     Dark Gray     1;30
Red          0;31     Light Red     1;31
Green        0;32     Light Green   1;32
Brown/Orange 0;33     Yellow        1;33
Blue         0;34     Light Blue    1;34
Purple       0;35     Light Purple  1;35
Cyan         0;36     Light Cyan    1;36
Light Gray   0;37     White         1;37
```
* Example usage:
```bash
#    .---------- constant part!
#    vvvv vvvv-- the code from above
RED='\033[0;31m'
NC='\033[0m' # No Color
printf "I ${RED}love${NC} Stack Overflow\n"
```
