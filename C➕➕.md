# Compiler Errors

* `incomplete type` Missing and include statement for the class trying to be used
* `no matching function` Mismatch argument type (Wrong class, wrong reference/pointer)
* `conversion from <type*> to non-scalar type <type> requested` Trying to assign a pointer to an object

# Debugging

* `dwo` = dwarf object file
  * File used to save debug information of object files such as where symbols are located and source maps
  * `dwp` file is the same but for library/executable level
  * [Build with dwarf](http://www.productive-cpp.com/improving-cpp-builds-with-split-dwarf/)
  * [How debuggers work with dwarf](https://eli.thegreenplace.net/2011/02/07/how-debuggers-work-part-3-debugging-information/)

# Random Notes

* References are not copies but can invoke methods with a `.` like a real object
* References can never be null
* If a function takes a pointer, then the address operator (`&RefObj`) must be applied to the reference to pass it as a pointer argument
* C++ will automatically convert a real object into a reference if the method signature requires a reference (no `&` needed)
* declaring default ctor/dtor in `.cpp` (instead of `.h`) prevents compiler from re-compiling ctor/dtor
* Forward declarations can be used if no information about the class is needed (like method argument declaration)
  * Need to include if information about a class is needed (like size if an object of class is declared in header)
* `new Object()` allocates memory on the heap
  * Instance must be `delete`d manually
  * Must be stored in a pointer `Object* x = new Object()`
* `Object x;` allocates memory on the stack
  * object gets freed when out of scope
  * `Object x(args)` if the constructor has arguments
    * `Object x()` is not valid?
* `STL` standard template library will initialize to valid default values
  * primitive types like `int` or `char` have random values at initialization and must be set to a default value
* Functional equivalent form of operator: `object.operator*()`
* Transform `X % C == 0` to `X & (C-1) == 0`

# gtest

* `ASSERT_[condition]` terminates program at first failure
* `EXPECT_[condition]` continues running program if fails
* `TEST([Suit_Name], [Test_Case])` runs only code in tests scope
* `TEST_F([Fixture_Class], [Test_Case])` 
  * executes fixture class constructor before test
  * allows direct access to any public fixture fields and methods
  * executes destructor when test is finished
  * *Qt Note:* Qt signal spy automatically verifies expectations and clears counts at end of test
* `TEST_P([Fixture_Class], [Test_Case])` allows test fixture to have a parameterized field(s)
  * `INSTANTIATE_TEST_CASE_P` to create test cases with parameterized field(s) filled in
* gtest provides virtual methods for setup and teardown of each test. Syntax should look like:
```c++
virtual void SetUp()
{
}
virtual void TearDown()
{
}
```
* `ReturnRef` must be used if a mock's method returns a ref instead of a value

## Mutate mock function arguments

* `DoAll(SetArgReferee<0>(value), Return(return_value))` can be used in a `WillOnce` or equivalent statement
  * `DoAll` will execute a list of macro commands
  * `SetArgReferee<0>(value)` in this case will set the first argument of the mock function to `value`
  * `Return(return_value)` will return `return_value` from the mock function when called

# Qt

## Random Notes

* `connect`ions are destroyed if either reference in the `connect` statement is freed
* `emit` executes the sockets connected to the emitted signal immediately unless otherwise configured/specified
* slots are executed in the order of the connect statements are executed in the code.