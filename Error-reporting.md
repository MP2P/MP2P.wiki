# Error reporting

## Programming errors
Use `assert` for programming errors, unreachable code, pre/post conditions that are not met.

## Logic errors
throw a `std::logic_error` whenever there is an error to report. The calling code should try and catch whenever it is needed, and print the error on `cerr` using utils::Logger.

## Catching
Don't `catch(...)`. Let STL exceptions propagate and alert you.

## Exceptions
Prefer exceptions to other error reporting tools. Ex: Throw a std::logic_error for a file not found, instead of an assert.