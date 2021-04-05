# C++ 11 Features 

The following are some of the features implemented in C++11 

## New Types

C++ 11 adds the following new types to support 64-bit integers
- long long
- unsigned long long 

C++ 11 adds the following new types to support 16-bit and 32-bit character representation
- char16_t
- char32_t

## Uniform Initialization

The brace-enclosed list initialization is extended to all built-in types and with user defined types (class objects) and the list can be used with or without `=` sign

```c++
int x = {5};
double y {12.4};
short testResults[5] {4, 5, 20, 44, 100};

int * p = new int [4] {2,3 ,4, 10};
```

