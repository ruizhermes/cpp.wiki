# Primitive Types and Variables

## Primitive Types
C++ provides several primitive data types used to store fundamental values such as numbers, characters, and boolean states. Understanding these data types is crucial for any C++ developer.

### Integer Types
These are used to store whole numbers (positive, negative, or zero).

| int Type | Description |
|----------|-------------|
|int       | Stores standard-sized integers. Typically 4 bytes (32 bits).Example: int x = 42 |
|short    | Stores smaller integers. Typically 2 bytes (16 bits).Example: short y = 300 |
|long     | Stores larger integers. Typically 4 or 8 bytes depending on the system.Example: long z = 100000L |
|long long | Stores very large integers. At least 8 bytes (64 bits).Example: long long bigNum = 10000000000LL |

### Floating-Point Types
Used for representing real numbers (i.e., numbers with decimal points).

| float Type | Description |
|----------|-------------|
|float | Single-precision floating-point. Usually 4 bytes.Example: float pi = 3.14f |
|double | Double-precision floating-point. Usually 8 bytes.Example: double e = 2.71828 |
|long double | Extended-precision floating-point. Usually more than 8 bytes.Example: long double phi = 1.6180339887L|

### Character Type
Used to store single characters.

| char Type | Description |
|----------|-------------|
|char | Stores one character using ASCII encoding. Size: 1 byte.Example: char letter = 'A' |



### Boolean Type
Used to store truth values.

| char Type | Description |
|----------|-------------|
|bool | Stores true or false. Typically 1 byte.Example: bool flag = true |


## Type Modifiers
Modifiers change the behavior or size of integer types.

| char Type | Description |
|----------|-------------|
|signed | Allows both negative and positive values. This is the default for most integer types.Example: signed int x = -5 |
|unsigned | Allows only non-negative values. Increases the maximum positive range.Example: unsigned int y = 10 |
|short | Reduces the storage size of the integer. Often used when memory is limited |
|long / long long | Increases the storage size to hold larger integers. |


## Code Example 
```c++
#include <iostream>
using namespace std;

int main() {
    // Integer types
    int a = 10;
    unsigned int b = 20;
    short c = -5;
    long d = 100000L;
    long long e = 10000000000LL;

    // Floating-point types
    float f = 3.14f;
    double g = 2.71828;
    long double h = 1.6180339887L;

    // Character and Boolean
    char i = 'X';
    bool j = true;

    // Output the values
    cout << "int: " << a << endl;
    cout << "unsigned int: " << b << endl;
    cout << "short: " << c << endl;
    cout << "long: " << d << endl;
    cout << "long long: " << e << endl;
    cout << "float: " << f << endl;
    cout << "double: " << g << endl;
    cout << "long double: " << h << endl;
    cout << "char: " << i << endl;
    cout << "bool: " << j << endl;

    return 0;
}
```


## Variables

A variable in C++ is a named storage location in the computer's memory that holds a value of a specific type. Variables act as containers for storing data that can be used and manipulated throughout a program.

### Characteristics of a Variable
- **Name**: Identifier used to refer to the variable (e.g., count, temperature)
- **Type**: Specifies the kind of data the variable holds (e.g., int, float, char)
- **Value**: The actual data stored in the variable (e.g., 42, 3.14, 'A')
- **Scope**: The region of the program where the variable is accessible
- **Lifetime**: The duration for which the variable exists in memory

### Basic Variable Structure
The basic variable structure can be tought as shown in the following image: 

![varible structure](./images/001_data_types/data_type_001_variable.png)


### Variable Declaration

To declare a variable, the type is specified followed by the name
```c++
int age;
float temperature;
char grade;
```

Variables can be initialized at the time of declaration:
```c++
int age = 24;
int age {12};
float temperature = 12.4;
float temperature {12.4};
char grade = 'A';
```

In the variable declaration example `age` specifies that it is of type `int` and it is assigned the value 24. The assignment can be done via the assignment operator `=` or using the bracket `{ }` sintax. Refer to the table below for all the available data types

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
| char 	                    | 1 	    | -128 to 127 |
| unsigned char             | 1 	    | 0 to 255 |
| float 	                | 4 	    |~1.2E-38 to ~3.4E+38 |
| double 	                | 8 	    | ~2.3E-308 to ~1.7E+308|
| long double 	            | 12 	    | ~3.4E-4932 to ~1.1E+4932|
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