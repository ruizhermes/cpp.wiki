## Functions
### Function Declaration and Use

A **function** is a named sequence of statements and it can return a result. A function in C++ has the following format:

```
return_type Function_Name( Parameter_List)
{
    
       do something inside the function

       return <value>
}
```

Example: Simple implementation of a function that adds 2 integers. 

```C++

#include <iostream>
using namespace std;

// Declaring function Prototype 
int add_integers(int, int);

int main()
{
    int x = 10; 
    int y = 20;
    int z = 0;

    // calling the function    
    z = add_integers(x, y);

    cout << " Adding x and y results in: " << z << endl;

    return 0;
}

// Declaring the functions below the main()
int add_integers(int x, int y)
{
    return x + y;
}
```
**Why writing functions?**

Writing functions is desirable when we want to separate computations with a name. Doing so:
- Makes the computation logically separate.
- Makes the program text clearer (by naming the computation)
- The function can be used in more than one place. 
- Easy testing and debugging

Programs are easy to write and understand if each function performs a single logical action. 

### Function Overloading

Multiple functions can have the same name but they will be chosen when called from the main() function via the number of arguments and argument data types.

```C++

#include <iostream>
using namespace std;

// Function Overloading examples
float add(float, float);
float add(float, float, float);
int   add(int, int);

int main()
{

    // Function overloading example 
    cout << "sum of 2 floats is: " << add(2.5f, 1.2f) << endl;
    cout << "sum of 3 floats is: " << add(2.5f, 1.2f, 1.1f) << endl;
    cout << "sum of 2 integer is: " << add(2, 2) << endl;

    return 0;
}

// Declaring the functions below the main()
float add(float x, float y)
{
    return x + y;
}

float add(float x, float y, float z)
{
    return x + y + z;
}

int add(int x, int y)
{
    return x + y;
}

```

### Function Template
Function templates are functions that can operate with **generic types**

Format:
```
template<class identifier> 
function declaration
```

Examples:
```C++
template<class myType>
myType GetMax( myType a, myType b)
{
    return (a > b)? a:b;
}
 
template<class T>
T maxValue(T x, T y)
{
    if(x > y)
        return x;
    else
        return y;
}

int main()
{
    int   c = maxValue(10, 5);
    float d = maxValue(10.5f, 4.3f);
    
    int i=5;
    int j=6;
    float l = 10.3, m = 2.3;
    int k, r;
    
    k = GetMax<int>(i,j);
    r = GetMax<float>(l,m);

    return 0;
}
```

