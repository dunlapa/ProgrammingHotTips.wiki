# Tools

* `stress` puts configurable load on the local system.
* `xargs` will take input and use as arguments to another command
  * `ls | head -n 1 | xargs cat` will list files in directory, take first file, and use it as the argument for `cat`
  * `ls | head -n 1 | xargs -I <token> mv <token> ~/` will list files in directory, take first file, and use it in `mv` where `<token>` is placed
* `c++filt [mangled-string]` To de-mangle a function string from a stack trace