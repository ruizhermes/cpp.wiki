# Virtual Functions and Polymorphism

**_polymorphism_** is the term used to describe the process by which **different implementations** of a function can be accessed via the same name. 

In C++ **polymorphism** is suported in run-time and compile-time. Examples of **compile-time** are Operator and Functions overloading. **Run-time** polymorphism is done through the use of derived classes and _virtual functions_.

The foundation of **run-time polymorphism** is the base of class pointer. A **base-class pointer** may also be used to point to an object of any class **derived from** the base-class. 

Example: Assume we have a **base-class** `Base_class` and a **derived-class** `Derived_class`, which derives from `Base_class`. Then we can have the following:

```
Base_class     *p;
Base_class     objBase;
Derived_class  objDerived;
```

The following statements are valid,

```
p = &objBase;
p = &objDerived;
```

It is observed that pointer **p** can point to a **derived object** and can be used to access all the elements of **objDerived** inhereted from **objBase**. **However**, elements specific to **objDerived** cannot be reference with pointer **p**. 

Simple code example:

```c++
#include <iostream>
#include <cstring>

using namespace std;

class Base_class{

    private:
        char author_name[80];

    public:
        void set_author_name(char *s){
            strcpy(author_name, s);
        }
        void display_name(){
            cout << "Author: " << author_name << endl;
        }
};

class Derived_class : public Base_class{

    private:
        char book_title[80];
    
    public:
        void set_book_title(char *s){
            strcpy(book_title, s);
        }

        void display_title_name(){
            cout << "Title: " << book_title << endl;
        }
};

int main(){
    Base_class *bp;
    Base_class objBase;

    Derived_class *dp;
    Derived_class objDerived;

    bp = & objBase;
    bp->set_author_name("Willian Hamilton");
    bp->display_name();
    
    // base pointer pointing to derived object
    bp = &objDerived;
    bp->set_author_name("Tom Climsy");
    bp->display_name();

    cout << "\n\n";

    // Checking that each author name were assigned to the proper object
    objBase.display_name();
    objDerived.display_name();

    cout << "\n\n";
    
    /* set_book_title() and display_title_name() are not part of the base-class
       they are not accessible via the "base pointer" Must be access directly
       or through a pointer to the derived typed
    */

   dp = &objDerived;
   dp->set_book_title("The Temptest");
   bp->display_name();
   dp->display_title_name();

    return 0;
}
```

output:

```
Author: Willian Hamilton
Author: Tom Climsy

Author: Willian Hamilton
Author: Tom Climsy

Author: Tom Climsy
Title: The Temptest
```

As it is observed in the code example the pointer **bp** is able to point to an object of the derived class `Derived_class` as `bp = &objDerived` and is able to access elements of the derived class **that are inhereted from the base-class**. But the base-pointer cannot access the elements that **are specific** to the derived-class `Derived_class`.

**IMPORTANT**: while a base pointer (e.g `Base_class *bp`) can be used to point to any type of **derived object** (e.g. `bp = &objDerived`), the reverse is **NOT TRUE**. An **object of the base-class type** CANNOT be accessed by using a **pointer to a derived-class**

A pointer is incremented and decremented relative to its base type. When base-pointers are pointing to derived objects, incrementing or decrementing will **NOT** make it point to the next derived-object. **Instead** it will point **to the next object of the base-class**

# Function Overriding

Let's have the following code:

```c++
class Base{
    public:
        void display(){
            cout << " display of base class" << '\n';
        }
};

class Derived : public Base {
    public:

};

int main(){

    Base objBase; 
    objBase.display();  // calls display() from Base class

    Derived objDerived;
    objDerived.display()  // calls display() from Base class 
    return  0;
}
```

output:

```
display of base class
display of base class
```

Since `Derived` class has not function `display()` the object `objDerived` inherents from the `Base` class the function `display()`. 

Now the following code implements **FUNCTION OVERRIDING** 

```C++
class Base{
    public:
        void display(){
            cout << " display of base class" << '\n';
        }
};

class Derived : public Base {
    public:
        void display(){
            cout << "display of derived class" << endl; 
        }
};

int main(){

    Base objBase; 
    objBase.display();  // calls display() from Base class

    Derived objDerived;
    objDerived.display()  // calls display() from Derived class 
    return  0;
}
```

output:

```
display of base class
display of derived class
```

In this example `objDerived` calls its own `display()` function (overrides Base class `display()` function) then the base-class one. 

One **IMPORTANT OBSERVATION** is to not confuse **function overriding** with **function overloading**. This difference is seen in the following code snipp:

```c++
class Derived : public Base{
    public:
        void display(int x){            // this is function overloading 
            cout << "Display of derived class " << endl;
        }
};
```

the definition of `display(int x)` in the preceeding code is considered function overloading and not function overriding. To be overriding the function signatures in both the **base-class** and **derived-class** need to be the same. 

# Virtual Functions

**Run-time polymorphism** is achieve through a combination of two features: 

1. inheritance
2. virtual functions

**VIRTUAL FUNCTION** is a function that is declared as **_virtual_** in the base-class and **re-define** in one or more derived-classes.

A class that includes a **virtual function** is called **_polymorphic class_**. Also applicable to the class that inherits from a base-class that has virtual functions. 

**REMEMBER** it is determined at **run-time** which version of the virtual function is called. 

Once a function is declared as **virtual**, it stays virtual not matter how many layers of derived classes it may pass through. As shown in the next example:

```c++
// Derive from first_d, not base.
// who() is defined in the base-class as virtual
class second_d : public first_d {
    public:
        void who() { // define who() relative to second_d
        cout << "Second derivation\n";
        }
};  
```

## Why Virtual Functions?

**run-time polymorphism**. Polymorphism is essential to object-oriented programming for one reason: It allows a generalized class to specify those functions that will be common to all derivatives of that class, while allowing a derived class to define the specific implementation of some or all of those functions.


Part of the key to **successfully applying polymorphism** is understanding that the base and derived classes form a **hierarchy**, which moves from greater to lesser generalization (base to derived).


### Simple Application Using Virtual Functions

```c++
#include <iostream>
using namespace std;

class figure {
    protected:
        double x, y;
    public:
        void set_dim(double i, double j=0) {
            x = i;
            y = j;
        }
    virtual void show_area() {
        cout << "No area computation defined ";
        cout << "for this class.\n";
    }
} ;

class triangle : public figure {
    public:
        void show_area() {
            cout << "Triangle with height ";
            cout << x << " and base " << y;
            cout << " has an area of ";
            cout << x * 0.5 * y << ".\n";
    }
};

class rectangle : public figure {
    public:
        void show_area() {
            cout << "Rectangle with dimensions ";
            cout << x << " x " << y;
            cout << " has an area of ";
            cout << x * y << ".\n";
        }
};

class circle : public figure {
    public:
        void show_area() {
            cout << "Circle with radius ";
            cout << x;
            cout << " has an area of ";
            cout << 3.14 * x * x << ".\n";
        }
} ;

int main()
{
    figure *p; // create a pointer to base type
    triangle t; // create objects of derived types
    rectangle r;
    circle c;
    
    p = &t;
    p->set_dim(10.0, 5.0);
    p->show_area();
    
    p = &r;
    p->set_dim(10.0, 5.0);
    p->show_area();
    
    p = &c;
    p->set_dim(9.0);
    p->show_area();
    
    return 0;
}

```

Output:

```
Triangle with height 10 and base 5 has an area of 25.
Rectangle with dimensions 10 x 5 has an area of 50.
Circle with radius 9 has an area of 254.34.
```

**Example** 

In this example **IF** function `get_price()` is not declared `virtual` in the base-class, then when it is called by the `derived-class` object will produce the wrong calculation. 
```c++
#include <iostream>
#include <vector>

using namespace std;

class HotelRoom {
public:
    HotelRoom(int bedrooms, int bathrooms) 
    : bedrooms_(bedrooms), bathrooms_(bathrooms) {}
    
    virtual int get_price() {
        return 50*bedrooms_ + 100*bathrooms_;
    }
private:
    int bedrooms_;
    int bathrooms_;
};

class HotelApartment : public HotelRoom {
public:
    HotelApartment(int bedrooms, int bathrooms) 
    : HotelRoom(bedrooms, bathrooms) {}

    int get_price() {
        return HotelRoom::get_price() + 100;
    }
};
```



## Pure Virtual Functions and Abstract Classes

In some circumstances, there will be no meaninful definition of a virtual function inside the base class. It is not uncommon for a virtual function to have no meaninful definition in the context of its base class.

A **_pure virtual function_** is a function declared in a base class that has not definition relative to the base. **As a result the derived type must defined its own version** 

General form to declare a **pure virtual function** 

```
virtual type func-name(parameter-list) = 0;
```

By declaring a virtual function as pure, you force any derived class to define its own implementation. If the class fails to do so, **the compiler will report an error**. 

#### Abstract Class
- has at least one pure virtual function
- One important feature: **there can be not objects of that class** but
- We can create a pointer of an abstract class to **achieve polymorphism** 
     ```c++
        Base *ptr = new Derive();
        ptr -> fun();
    ```
- It must be used only as a base that other classes will inherit 
- The reason it cannot be used to declared an object of its own is:
    - one or more of its function have not definition. 



