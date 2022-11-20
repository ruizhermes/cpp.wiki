# Variables and Types

## Variables
Every name and every expression has a type that determines the operations that may be performed on it. 

Variable basic structure contains the following 

![varible structure](./images/001_data_types/data_type_001_variable.png)


Variable Declaration example:
```c++
int iValue = 12;
int iValue {12}; 
```

In the variable declaration example **iValue** specifies that it is of type **int** and it is assigned the value 12. The assignment can be done via the assignment operator `=` or using the bracket `{ }` sintax. Refer to the table below for all the available data types

## Data Types Table

| Data Type | Size (BYTES)       | Range |
|-----------|--------------------|-------|
| short int                 | 2         | -32,768 to 32,767 | 
| unsigned short int        | 2         | 0 to 65,535 | 
| int                       | 4         | -2,147,483,648 to 2,147,483,647 |
| unsigned int              | 4         | 0 to 4,294,967,295 |
| long int                  | 4 	    | -2,147,483,648 to 2,147,483,647 |
| unsigned long int         | 4 	    | 0 to 4,294,967,295 |
| long long int             | 8 	    | -(2^63) to (2^63)-1 |
| unsigned long long int    | 8         | 0 to 18,446,744,073,709,551,615 |
| signed char 	            | 1 	    | -128 to 127 |
| unsigned char             | 1 	    | 0 to 255 |
| float 	                | 4 	    | |
| double 	                | 8 	    | |
| long double 	            | 12 	    | |
| wchar_t 	                | 2 or 4 	| 1 wide character |


To find the size of any of the data types we can use the function `sizeof()` as in `sizeof(char)`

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

The assignment operator `=` form is traditional, but if in doubt, use the general `{}-list` form, it saves you from conversions that lose information

```c++
int i1 = 7.2;   // i1 becomes 7
int i2 {7.2};   // error : floating-point to integer conversion
int i3 = {7.2}; // error : floating-point to integer conversion (the = is redundant)
```