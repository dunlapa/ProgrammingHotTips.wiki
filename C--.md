# Compiler Errors

* `incomplete type` Missing and include statement for the class trying to be used
* `no matching function` Mismatch argument type (Wrong class, wrong reference/pointer)

# Random

* References are not copies but can invoke methods with a `.` like a real object
* References can never be null
* C++ will automatically convert a real object into a reference if the method signature requires a reference (no `&` needed)
* declaring default ctor/dtor in `.cpp` (instead of `.h`) prevents compiler from re-compiling ctor/dtor
* Forward declarations can be used if no information about the class is needed (like method argument declaration)
  * Need to include if information about a class is needed (like size if an object of class is declared in header)

# Qt

## Random

* `connect`ions are destroyed if either reference in the `connect` statement is freed