Based on [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html) 
## Header Files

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
## Variables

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

### Static and Global Variables
Static and global variables can easily lead to hard-to-find bugs, so they are strongly discouraged.

## Classes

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

### Inheritance

### Access Control

### Declaration Order

## Functions

### Output Parameters
### Short Functions
### Reference arguments

## Other C++ Features
### Preincrement and Predecrement
### Exceptions
### 0 and nullptr/NULL
### sizeof
### auto

## Naming
### File Names
### Variable Names
### Function Names
### Comments
### TODO - FIXME

## Formatting
### Line Length
### Conditionals
### Class Format
