# Variables and Types

Every name and every expression has a type that determines the operations that may be performed on it. 

Ex:
```c++
int iValue; 
```
specifies that **iValue** is of type **int**, hence **iValue** is an integer variable. 

## Data type sizes
```
bool   ----> 1 byte  (8-bit)
char   ----> 1 byte  (8-bit) 
int    ----> 4 bytes (32-bit)
double ----> 8 bytes (64-bit)
```

To find the size we can use the function **sizeof()** as in **sizeof(char)**

## Initialization

C++ offers a variety of notations for initialization:

```c++
double d1 = 2.3;
double d2 {2.3};

complex<double> z = 1;      // a complex number with double-precision floating-point scalars
complex<double> z2 {d1,d2};
complex<double> z3 = {1,2}; // the = is optional with { ... }

vector<int> v {1,2,3,4,5,6}; // a vector of ints
```

The **=** form is traditional, but if in doubt, use the general **{}-list** form, it saves you from conversions that lose information

```c++
int i1 = 7.2;   // i1 becomes 7
int i2 {7.2};   // error : floating-point to integer conversion
int i3 = {7.2}; // error : floating-point to integer conversion (the = is redundant)
```