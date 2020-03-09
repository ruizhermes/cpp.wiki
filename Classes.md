## Classes

- A Class is a user-defined type. It is composed of built-in types, other user-defined types and functions. 

### Class general structure
```C++
class className
{
    private:
        //variables
    protected:
        // variables
    public:
        // Methods
};
```
**private**, **protected**, and **public** are the access specifiers of the class. 

By default, all items defined in a class are **private**. 

An object is created when a variable of a class is declared. 

### Example: Basic class for Complex Number 

```c++
class complex {
private:
    double re, im; // representation: two doubles

public:
    // constructors
    complex(double r, double i) :re{r}, im{i} {} // construct complex from two scalars
    complex(double r) :re{r}, im{0} {}           // construct complex from one scalar
    complex() :re{0}, im{0} {}                   // default complex: {0,0}
    
    // functions/methods
    double real() const { return re; }
    void real(double d) { re=d; }
    double imag() const { return im; }
    void imag(double d) { im=d; }

    // operators (more methods)
    complex& operator+=(complex z) { re+=z.re , im+=z.im; return ∗this; }
    complex& operator−=(complex z) { re−=z.re, im−=z.im; return ∗this; }
    complex& operator∗=(complex); // defined out-of-class somewhere
    complex& operator/=(complex); // defined out-of-class somewhere
};
```

the **const** specifier on the functions returning the **real** and **imaginary** parts indicate that these functions do not modify the object for which they are called.

Declaring an object of class complex:

```c++
complex myComplex(2.0, 1.0); // two parameters passed to the constructor
complex myComplex(3.0);      // one parameter passed to the constructor
```

## Constructors

A constructor has the same name as the class and has **not return type**. For example, in the complex number class, there are three constructors.

```c++
complex(double r, double i); // parameterized constructor
complex(double r);           // parameterized constructor
complex();                   // default constructor
```

There are four types of constructors:
- Default constructor
- Non- Parameterized constructor 
- Parameterized constructor
- Copy constructor


## Overloading Constructors

To overload a class’s constructor, simply declare the various forms it will take and define each action relative to these forms. 


Example:

```c++
// Use overloaded constructors.
#include <iostream>
#include <cstdlib>
#include <ctime>
using namespace std;

class timer{
    private:
        int seconds;
    
    public:
        
        // Overloaded Constructors

        // seconds specified as a string
        timer(char *t) { seconds = atoi(t); }
        // seconds specified as integer
        timer(int t) { seconds = t; }
        // time specified in minutes and seconds
        timer(int min, int sec) { seconds = min*60 + sec; }
        
        void run();
} ;

void timer::run()
{
    clock_t t1;
    t1 = clock();
    
    // dividing by CLOCKS_PER_SEC result in seconds 
    while((clock()/CLOCKS_PER_SEC - t1/CLOCKS_PER_SEC) < seconds);
    
    cout << "\a"; // ring the bell
}

int main()
{
    timer a(10), b("20"), c(1, 10);

    a.run(); // count 10 seconds
    b.run(); // count 20 seconds
    c.run(); // count 1 minute, 10 seconds
    
    return 0;
}
```

The point of overloading constructors is to help programmers handle greater
complexity by allowing objects to be constructed in the most natural manner relative to their specific use.


## Assigning Objects

- If both objects **are of the same type** (that is, both are objects of the same class), then one object may be assigned to another.

- By default, when one object is assigned to another, a bitwise copy of the first object’s data is copied to the second.

Example:

```c++
// Demonstrate object assignment.
#include <iostream>
using namespace std;

class myclass {
    int a, b;
    
    public:
        void setab(int i, int j) { a = i, b = j; }
        void showab();
};
void myclass::showab()
{
    cout << "a is " << a << '\n';
    cout << "b is " << b << '\n';
}

int main()
{
    myclass ob1, ob2;
    
    ob1.setab(10, 20);
    ob2.setab(0, 0);
    
    cout << "ob1 before assignment: \n";
    ob1.showab();
    
    cout << "ob2 before assignment: \n";
    ob2.showab();
    
    cout << '\n';
    
    ob2 = ob1; // assign ob1 to ob2
    
    cout << "ob1 after assignment: \n";
    ob1.showab();
    
    cout << "ob2 after assignment: \n";
    ob2.showab();
    
    return 0;
}
```

## Copy Constructor 

Passing and returning objects to and from a fucntion can cause issues when there is memory in the heap being used by an object. When an object is returned from a function a **temporary** object is created automatically (object that holds the return value). The destruction of this object can cause unexpected behaviours in the program such as a crash. 

**Remember** that when an object is passed to a function, a **bitwise copy** of that object is made and given to the function parameter. There are cases in which this identical copy (bitwise copy) is not desirable. **An Example** is when the object contains a pointer to allocate memory (e.g. `p = new int[size]`)

The copy constructor only applies to initializations and **does not apply** to assignments. 

Common form of a copy constructor:

```c++
classname (const classname& obj){
    //body of constructor
}
```

### Example: Properly implementing copy constructor

```c++
// Use a copy constructor to construct a parameter.
#include <iostream>
#include <cstdlib>
using namespace std;

class myclass {
    private:
        int *p;
    public:
        myclass(int i); // normal constructor
        myclass(const myclass &ob); // copy constructor
        ~myclass();
        int getval() { return *p; }
};

// Copy constructor.
myclass::myclass(const myclass &obj)
{
    p = new int;
    *p = *obj.p; // copy value
    cout << "Copy constructor called.\n";
}

// Normal Constructor.
myclass::myclass(int i)
{
    cout << "Allocating p\n";
    p = new int;
    *p = i;
}

myclass::~myclass()
{
    cout << "Freeing p\n";
    delete p;
}

// This function takes one object parameter.
void display(myclass ob)
{
    cout << ob.getval() << '\n';
}

int main()
{
    myclass a(10);
    display(a);

    return 0;
}

```

Keep in mind that the **copy constructor** is invoke when a temporary object is created as a result of a function **returning and object**. Refer to the following example.

### Example Copy constructor called with temporary objects

```c++
/* Copy constructor is called when a temporary object
is created as a function return value.
*/
#include <iostream>
using namespace std;

class myclass {
    
    public:
    myclass() { cout << "Normal constructor.\n"; }
    myclass(const myclass &obj) { cout << "Copy constructor.\n"; }
};

myclass f()
{
    myclass ob; // invoke normal constructor
    return ob;  // implicitly invoke copy constructor
}
int main()
{

    myclass a; // invoke normal constructor
    a = f();   // invoke copy constructor
    
    return 0;
}

```
Output:

```
Normal constructor.
Normal constructor.
Copy constructor.
```

## Array of Objects

Array of objects can be created in the same way that an array of any other data type is created. 

### Example

```c++
class Rectangle{
    private:
        int length;
        int width;
    public:
        Rectangle();
        Rectangle(int l, int w);

        int area(){ return length * width; }
        int perimeter(){ return 2*(length + width); }
}

int main(){

    // Declaring array of objects of type Rectangle
    Rectangle array_rectangles[5];

    return 0;
}
```

## Pointers to Objects

The declaration for an **object pointer** is the same as the ones used for any of the common data types (int, float, etc..):

```c++
class_name obj1(init_parameters);   // class object
class_name *objPointer;             // object pointer

objPointer = &obj1;

```

### Example 

```c++
// A simple example using an object pointer.
#include <iostream>
using namespace std;
class P_example {
    int num;
    public:
    void set_num(int val) {num = val;}
    void show_num();
};

void P_example::show_num()
{
    cout << num << "\n";
}

int main()
{
    P_example ob, *p; // declare an object and pointer to it
    ob.set_num(1);    // access ob directly

    ob.show_num();
    p = &ob;       // assign p the address of ob
    p->show_num(); // access ob using pointer

    return 0;
}

```

Accessing the the object that the pointer is pointing to is done with the **->** (arrow) operator. **Note to remember** is that when a pointer is incremented or decremented, it is increased or decreased in such a way that  it will always point to the next element of its **base type**. This is the same when a pointer to an object is **incremented**. 

### Example of object to pointer increment/decrement

Simple class definition used to demonstrate the use of a pointer to an object. As it is observed there are many pieces missing from the class such as Constructors and Destructors. 
```c++
// Incrementing and decrementing an object pointer.
#include <iostream>
using namespace std;
class P_example {
    int num;
public:
    void set_num(int val) {num = val;}
    void show_num();
};

void P_example::show_num()
{
cout << num << "\n";
}

int main()
{

    P_example ob[2], *p;
    ob[0].set_num(10); // access objects directly
    ob[1].set_num(20);
    
    p = &ob[0];    // obtain pointer to first element
    p->show_num(); // show value of ob[0] using pointer
    
    p++;           // advance to next object
    p->show_num(); // show value of ob[1] using pointer
    
    p--;           // retreat to previous object
    p->show_num(); // again show value of ob[0]
    
    return 0;
}
```

Output:

```
10
20
10
```


## Object References

Similar to other data types, object can be reference in the same way. 


