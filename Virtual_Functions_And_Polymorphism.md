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