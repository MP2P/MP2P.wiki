# Use a mixed coding style between Tiger and EPITA.

## References and pointers
    std::string& str;
    void strip_last(std::string& str);

    int* ptr = nullptr;
    std::vector<int*> v;

## Braces
Braces should be on their own line:

    int socket_get()
    {
       return socket_;
    }

## Class members
Class members must be followed by an underscore _.

## Function declarations
If a function declaration doesn't fit on one 80 column line, split it as following:

    int do_this(int first,
                int second,
                int third);

## Templates
Templates mut be written on their own line:

    template <typename T>
    void Print(T t);

## Getters / setters
* Getters setters can and should be inlined inside an .hxx file.
* Getters should be declared as const member functions.

## Using namespace
**NEVER** bring namespaces to .hh files. Read C++ Coding Standards item 59 for more information on why.

## Comments
Prefer commenting header files instead of implementation. Keep the implementation details to the .cc/.hxx though.