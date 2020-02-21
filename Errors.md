## Typical types of errors:

- **Compile-time errors**: Errors found by the compiler.
    - Syntax errors
    - Type errors
- **Link-time errors**: Errors found by the linker when trying to combine **object files** into an executable program.
- **Run-time errors**: Errors found by checks in a running program. 
    - Errors detected by the computer (HW or OS)
    - Errors detected by a library 
    - Errors detected by user code
- **Logic errors**: Errors found by the programmer looking for the causes of erroneous results. 

## Compile-time errors
Assume we have the function
```c++
int area(int length, int width);
```
### Syntax Errors

This errors are found when the programmer's code did not write the code according to the C++ grammar, hence the compiler will reject the lines of code with syntax errors.

```c++
int s1 = area(7;    // error: ) missing
int s2 = area(7)    // error: ; missing
Int s3 = area(7);   // error: Int is not a type
int s4 = area('7);  // error: non-terminated character (' missing)
```

### Type errors

The compiler reports mismatches between the types you declared or forgot to declare for your variables, functions, etc. and the types of values of expressions you assign to them, pass as a function arguments, etc.

```c++
int x0 = arena(7);        // error: undeclared function
int x1 = area(7);         // error: wrong number of arguments
int x2 = area("seven",2); // error: 1st argument has a wrong type
```

### Non-Errors
```c++
int x4 = area(10,–7);     // OK: but what is a rectangle with a width of minus 7?
int x5 = area(10.7,9.3);  // OK: but calls area(10,9)
char x6 = area(100,9999); // OK: but truncates the result
```