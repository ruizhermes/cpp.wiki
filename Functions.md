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

## Pass-By-Value 

The simplest way to pass an argument to a function is to give the function a copy of the value used as the argument. An argument of a function **foo()** is a local variable in **foo()** that is initialized each time **foo()** is called. 

Example:

```C++
#include <iostream>
using namespace std;

// function declaration
void swap(int x, int y);
 
int main () {
   // local variable declaration:
   int a = 100;
   int b = 200;
 
   cout << "Before swap, value of a :" << a << endl;
   cout << "Before swap, value of b :" << b << endl;
 
   // calling a function to swap the values.
   swap(a, b);
 
   cout << "After swap, value of a :" << a << endl;
   cout << "After swap, value of b :" << b << endl;
 
   return 0;
}

// function definition to swap the values.
void swap(int x, int y) {
   int temp;

   temp = x; /* save the value of x */
   x = y;    /* put y into x */
   y = temp; /* put x into y */
  
   return;
}
```

When the program above is executed the following results are produced:

```
Before swap, value of a :100
Before swap, value of b :200
After swap, value of a :100
After swap, value of b :200
```

Which shows that the values of **a** and **b** from the **main()** function are not changed. The cost of pass-by-value is the cost of copying the values. 

## Pass-by-const-reference

Pass-by-value is simple and efficient when passing small values, but what about with values that are very large (e.g. image, table of values). In this case copying can be very costly. 

So, in order to avoid copying the values passed to a function, **the address** can be provided. Such and **address** is called a **reference** and is used like:

```c++
void print(const vector<double>& v) // pass-by-const-reference
{
    cout << "{ ";
    for (int i = 0; i<v.size(); ++i) {
        cout << v[i];
        if (i!=v.size()–1) cout << ", ";
    }
    cout << " }\n";
}
```

The **&** means **"reference"** and the **const** stops the calling function from modifying its arguments. 

The above code was modified from:

```c++
void print(vector<double> v) // pass-by-const-reference
{
    cout << "{ ";
    for (int i = 0; i<v.size(); ++i) {
        cout << v[i];
        if (i!=v.size()–1) cout << ", ";
    }
    cout << " }\n";
}
```
where it is observed that the function **print()** uses **pass-by-value** instead of **pass-by-reference**

A **const** reference has the useful property that the object passed cannot accidentally be modified. For example:

```c++
void print(const vector<double>& v)
{
    //...
    v[i] = 8;    // error: v is a const (is not mutable)
    //... 
{
```

## Pass-by-Reference

Sometimes we want to modify the arguments. This is accomplish by passing the arguments by reference. A reference is a construct that allows a user to declare a new name for an object. 

Example 1:

```c++
void init(vector<double>& v) // pass-by-reference
{
    for (int i = 0; i<v.size(); ++i) 
        v[i] = i;
}

void g(int x)
{
    vector<double> vd1(10);      // small vector
    vector<double> vd2(1000000); // large vector
    vector<double> vd3(x);       // vector of some unknown size
    init(vd1);
    init(vd2);
    init(vd3);
}

int main()
{
    g(25);

    return 0;
}
```

In this example **init()** function modifies the argument **vector** by passing a **"plain reference"** to the **vector**

Example 2:

```c++
// pass-by-reference (let the function refer back to the variable passed)
int f(int& x)
{
    x = x+1;
    return x;
}

int main()
{
    int xx = 0;
    cout << f(xx) << '\n'; // write: 1
    cout << xx << '\n';    // write: 1; f() changed the value of xx
    int yy = 7;
    cout << f(yy) << '\n'; // write: 8
    cout << yy << '\n';    // write: 8; f() changed the value of yy
}
```




## Function Overloading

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

