Based on [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html) 
# Header Files

### Define Guard
All header files should have #define guards to prevent multiple inclusion.
```cpp
#ifndef FOO_BAR_BAZ_H_
#define FOO_BAR_BAZ_H_

...

#endif  // FOO_BAR_BAZ_H_
```

### Includes
Include the minimal needed resources in each header file. Try to find if each ressource is necessary and if you could include it in the cpp file.

### Inline Functions
Define functions inlne only when they are small, around 10 lines or fewer. Usually is not cost effective to inline functions with loops or switch statements.

### Include Order
For more readability we will set a standard order in header and cpp files. First we will include our project files, then our library files and finally C++ system files.
```cpp
#include "GameObject.h"

#include "imgui.h"

#include <vector>
```
# Variables

### Local Variables
Place a function's variables in the narrowest scope possible, and initialize variables in the declaration.
C++ allows you to declare variables anywhere in a function. We encourage you to declare them in as local a scope as possible, and as close to the first use as possible

```cpp
int i;
i = f();      // Bad -- initialization separate from declaration.

int j = g();  // Good -- declaration has initialization.
```

```cpp
std::vector<int> v;
v.push_back(1);  // Prefer initializing using brace initialization.
v.push_back(2);

std::vector<int> v = {1, 2};  // Good -- v starts initialized.
```
For if, while and for statements variables should normally be declared within those statements, so that such they are confined to those scopes. However when variable is an object, then its constructor is invoked every time it enters scope and its destructor is invoked when it goes out.

```cpp
// Inefficient implementation:
for (int i = 0; i < 1000000; ++i) {
  Foo f;  // My ctor and dtor get called 1000000 times each.
  f.DoSomething(i);
}
```
It may be more efficient to declare such a variable used in a loop outside that loop:
```cpp
Foo f;  // My ctor and dtor get called once each.
for (int i = 0; i < 1000000; ++i) {
  f.DoSomething(i);
}
```

Pointers and references icons (* and &) should be located near the variable type.
```cpp
// Incorrect
Foo *f;  
Bar & b;

// Correct
Foo* f;  
Bar& b;
```

Variable types convention:
```cpp
int i = 0;
float f = 0.0f;
double d = 0.0;
const char* c = "Example";
std::string s = "Example";
```

Variable types used from libraries should have the library anotation in order to avoid conflicts between library naming.

```cpp
// Wrong
float3 foo = 0.0f;
string bar = "Example";

// Correct
math::float3 foo = 0.0f;
std::string bar = "Example";
```

### Static and Global Variables
Static and global variables can easily lead to hard-to-find bugs, so they are strongly discouraged.

# Classes

### Constructors
Avoid virtual method calls in constructors, and avoid initialization that can fail if you can't signal an error. It is possible to perform arbitrary initialization in the body of the constructor.

### Implicit Conversions

Do not define implicit conversions. Use the explicit keyword for conversion operators and single-argument constructors.
```cpp
class Foo {
  explicit Foo(int x, double y);
  ...
};

void Func(Foo f);

Func({42, 3.14});  // Error
```

### Structs vs. Classes
Try to use structs only for passive objects that carry data, everything else make it a class. If more functionality is required, a class is more appropriate. If in doubt, make it a class.

### Inheritance
When using inheritance, make it public. All inheritance should be public. If you want to do private inheritance, you should be including an instance of the base class as a member instead. Limit the use of protected to those member functions that might need to be accessed from subclasses. Remember setting virtual destructors when using inheritance!

### Access Control
Minimize class public data members.

### Declaration Order
Group similar declarations together, placing public parts earlier.
A class definition should usually start with its functions public: section, followed by protected:, then private: and then all the class variables usign the same declaration order. Omit sections that would be empty.

# Functions

### Short Functions
Prefer small and focused functions. We recognize that long functions are sometimes appropriate, so no hard limit is placed on functions length. If a function exceeds about **50** lines, think about whether it can be broken up without harming the structure of the program. Even if your long function works perfectly now, someone modifying it in a few months may add new behavior.

### Reference arguments
All parameters passed by reference must be labeled const.
```cpp
void Foo(const string &in, string *out);
```

# Other C++ Features
### Preincrement and Predecrement
Use prefix form (++i) of the increment and decrement operators with iterators and other template objects.

### Exceptions
We do not use C++ exceptions.

### 0 and nullptr/NULL
Use **0** for integers and **0.0** for reals. For pointers (address values), use **nullptr**, as this provides type-safety.
### sizeof
Use sizeof(varname) when you take the size of a particular variable. sizeof(varname) will update appropriately if someone changes the variable type either now or later. You may use sizeof(type) for code unrelated to any particular variable.
```cpp
Struct data;
memset(&data, 0, sizeof(data));

memset(&data, 0, sizeof(Struct)); //incorrect
```
### auto
Use auto to avoid type names that are noisy, obvious, or unimportant - cases where the type doesn't aid in clarity for the reader.
# Naming
### File Names
Filenames should be all UpperCamelCase.
Example of acceptable file name:
```cpp
ModuleTime.cpp
```
### Variable Names
Variable names are all lowerCamelCase.
Example of acceptable variabe names:
```cpp
string tableName;
int nbTables;
```
### Function Names
Functions should be all UpperCamelCase.
Example of acceptable function name:
```cpp
int GetNbTables();
```
### Comments
You can use either the // or the /* */ syntax; however, // is much more common.
Tricky or complicated code blocks should have comments before them. Example:
```cpp
// Divides result by two, taking into account that x
// contains the carry from the add.
for (int i = 0; i < result->size(); i++) {
  x = (x << 8) + (*result)[i];
  (*result)[i] = x >> 1;
  x &= 1;
}
```
Every non-obvious class declaration should have an accompanying comment that describes what it is for and how it should be used.
```cpp
// Iterates over the contents of a GargantuanTable.
// Example:
//    GargantuanTableIterator* iter = table->NewIterator();
//    for (iter->Seek("foo"); !iter->done(); iter->Next()) {
//      process(iter->key(), iter->value());
//    }
//    delete iter;
class GargantuanTableIterator {
  ...
};
```
In any funciton, if there is anything tricky about how it does its job, the function definition should have an explanatory comment. For variables, in general, the actual name should be descriptive enough to give a good idea of what the variable is used for.

### TODO - FIXME
Use TODO comments for code that is temporary, a short-term solution, or good-enough but not perfect.
Use FIXME comments for code that is not as efficient as it should be or that it could even fail in some cases.
# Formatting
### Line Length
Each line of text in your code should be at most 80 characters long. If a line is over the maximum, split it in multiple lines.

### Conditionals
Prefer no spaces inside parentheses. The if and else keywords belong on separate lines.
```cpp
if(condition)
{
  ...
}
else if(...)
{
  ...
}
else
{
  ...
}
```
Braces are optional for single-statement loops.
```cpp
for (int i = 0; i < kSomeNumber; ++i)
  printf("I love you\n");

for (int i = 0; i < kSomeNumber; ++i) 
{
  printf("I take it back\n");
}
```