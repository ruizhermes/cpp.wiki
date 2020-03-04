A **structure** is a collection of variables that are referenced under one name, providing a convenient means of keeping related information together. Also known as **aggregated data types**, **compound data types** or **conglomerate data types**

## General form of structure declaration

```
struct struct-type-name{
    type element_name1;
    type element_name2;
    type element_name3;
    type element_name4;
    .
    .
    type element_nameN;
    
}structure_variables;
```

### Example 1

```c++
struct inv_type {
    char item[40]; 
    double cost;    
    double retail;
    int on_hand; 
};

// declaring a struct variable
inv_type inv_var;
```

### Example 2

the structure variable is declared right after the definition. 

```c++
struct inv_type {
    char item[40]; 
    double cost;    
    double retail;
    int on_hand; 
}inv_var;
```


## Pointers to Structures

The same way as pointers to standard data types (int, float, ...) are created, pointers to structures are equally created.  

```c++
struct bal {
    float balance;
    char name[80];
} person;

bal *p; // declare a structure pointer

p = &person;
```
### Accessing structure elements with pointers

The members of a structure can be accessed with the **->** operator. 

```
p->balance
```


## References to Structures

A structure reference is frequently used as a function parameter, or as a function return type. 

When **accessing** members through a structure **reference**, use the **dot operator**.

### Example

```c++
// Demonstrate a reference to a structure.
#include <iostream>
using namespace std;

struct mystruct {
    int a;
    int b;
};

mystruct &f(mystruct &var);

int main()
{
    mystruct x, y;

    x.a = 10; x.b = 20;

    cout << "Original x.a and x.b: ";
    cout << x.a << ' ' << x.b << '\n';
   
    y = f(x);

    cout << "Modified x.a and x.b: ";
    cout << x.a << ' ' << x.b << '\n';
    cout << "Modified y.a and y.b: ";
    cout << y.a << ' ' << y.b << '\n';
    
    return 0;
}

// Receive and return a reference to a structure.
mystruct &f(mystruct &var)
{
    var.a = var.a * var.a;
    var.b = var.b / var.b;
    
    return var;
}
```
Output:
```
Original x.a and x.b: 10 20
Modified x.a and x.b: 100 1
Modified y.a and y.b: 100 1
```