## String Literals

A **string literal** is a character sequence enclosed withing double quotes:

```c++
"this is a string literal"
```

String literals are immutable (**const char**) 

```c++
void foo()
{
    char* p = "Hero";    // error 
    p[4]    = 'R';       // error
{
```

Having immutable string literals allows implementations to do significant optimizations in the way string literals are stored and accessed. 

A string literal is **statically allocated**