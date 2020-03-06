# Friend Functions 

Friend functions allow a class **non-member** function to access private members of its class by declaring the function a **friend** of the class. 

Example 1:

```c++
// Demonstrate a friend function.
#include <iostream>
using namespace std;

class myclass {
        int a, b;   
    public:
        myclass(int i, int j) { a=i; b=j; }
        friend int sum(myclass x); // sum() is a friend of myclass
};

// Note: sum() is not a member function of any class.
int sum(myclass x)
{
    /* Because sum() is a friend of myclass, it can
    directly access a and b. */
    return x.a + x.b;
}

int main()
{
    myclass n(3, 4);

    cout << sum(n);

    return 0;

}
```

### Things to observe from Example 1

- Function `sum(myclass x)` is not a member of the class `myclass`
- Because is a friend function it access private variables `a` and `b`
- Function `sum()` is called normal like any other non-class member fucntion.
- Typically, a friend function is passed one or more objects of the class for which it is a **friend**, `myclass x` in this example. 

### Some Reasons to have "friend funtions" 

1. Can be useful for overloading certain types of operators.
2. Simplify the creation of some types of I/O functions
3. In some cases **two or more classes** may contain members that are interrelated reltative to other parts of your program. 

An example of point reason 3 is shown in the following simple program:

```c++
// Use a friend function.
#include <iostream>
using namespace std;

const int IDLE=0;
const int INUSE=1;

class C2; // forward declaration

class C1 {
    int status; // IDLE if off, INUSE if on screen
    // ...
    public:
        void set_status(int state);
        friend int idle(C1 a, C2 b);
};

class C2 {
    int status; // IDLE if off, INUSE if on screen
    // ...

    public:
        void set_status(int state);
        friend int idle(C1 a, C2 b);
};

void C1::set_status(int state)
{
    status = state;
}

void C2::set_status(int state)
{
    status = state;
}

// idle( ) is a friend of C1 and C2.
int idle(C1 a, C2 b)
{
    if(a.status || b.status) 
        return 0;
    else 
        return 1;
}

int main()
{
    C1 x;
    C2 y;
    
    x.set_status(IDLE);
    y.set_status(IDLE);
    
    if(idle(x, y)) 
        cout << "Screen Can Be Used.\n";
    else 
        cout << "Pop-up In Use.\n";
    
    x.set_status(INUSE);
    
    if(idle(x, y)) 
        cout << "Screen Can Be Used.\n";
    else 
        cout << "Pop-up In Use.\n";
    
    return 0;
}


```