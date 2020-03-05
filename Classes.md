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


## Classes and Inheritance

### Example 1: Simple example of class inheritance 

This example does not implement **constructors**
```c++
#include <iostream>

using namespace std;

// console class - Parent class
class Console{
    private:
        string name;

    public:
        void setConsoleName(string name){
            this->name = name;
        }

        string getConsoleName(){
            return this->name;
        }
};

// Video Game class - Inherents from Console 

class Game : public Console{
    private:
        string name;
    
    public:
        void setGameName(string name){
            this->name = name;
        }

        string getGameName(){
            return this->name;
        }
};

// Specific video game (pokemon, street Fighter etc,,) class

class StreetFighter : public Game{
    private:
        int id;
        string name;

    public:
        void setCharacterName(string name){
            this->name = name;
        }

        string getCharacterName(){
            return this->name;
        }
};



int main(){

    // Creating Console object (Parent Class)
    Console console_brand;
    console_brand.setConsoleName("Nintendo 64");

    cout << console_brand.getConsoleName() << endl << endl;

    // Object with parent class inheritance
    // The object inherece the setConsoleName() and getConsoleName()
    Game game_name;
    game_name.setGameName("Street Fighter 3");
    game_name.setConsoleName("Play Station 4");

    cout << "vided game   : " << game_name.getGameName()    << endl;
    cout << "console Name : " << game_name.getConsoleName() << endl; 


    // object for video game character: Inherence from Game class, which in turns
    // inherence from Console class

    StreetFighter blanka;
    blanka.setCharacterName("blanka");
    blanka.setGameName("Street Fighter 3");
    blanka.setConsoleName("Play Station 4");

    cout << "\n";
    cout << "Character : " << blanka.getCharacterName() << endl;
    cout << "video Game: " << blanka.getGameName() << endl;
    cout << "Console   : " << blanka.getConsoleName() << endl;

    return 0;

}
```

Output:

```
Nintendo 64

vided game   : Street Fighter 3
console Name : Play Station 4

Character : blanka
video Game: Street Fighter 3
Console   : Play Station 4
```


### Example 2: Simple example of class inheritance with Constructors

```c++
#include <iostream>

using namespace std;

// console class - Parent class
class Console{
    private:
        string name;

    public:
        Console(){
            this->name = "unknown";
        }

        Console(string name){
            this->name = name;
        }

        string getConsoleName(){
            return this->name;
        }
};

// Video Game class - Inherents from Console 

class Game : public Console{
    private:
        string name;
    
    public:

        Game(){
            this->name = "unknown";
        }

        Game(string name){
            this->name = name;
        }

        // this constructor will also call the Console constructor 
        // by passing the parameter that matches one of the parameters in the 
        // Default Game constructor (e.g. console)
        Game(string name, string console) : Console(console){
            this->name = name;
        }

        string getGameName(){
            return this->name;
        }
};

// Specific video game (pokemon, street Fighter etc,,) class

class StreetFighter : public Game{
    private:
        int id;
        string name;

    public:

        StreetFighter(int id, string name){
            this->id   = id;
            this->name = name;
        }

        StreetFighter(int id, string name, string game): Game(game){
            this->id   = id;
            this->name = name;
        }

        StreetFighter(int id, string name, string game, string console):Game(game, console){
            this->id   = id;
            this->name = name;
        }


        string getCharacterName(){
            return this->name;
        }

        int getID(){
            return this->id;
        }

        void print(){
            cout << "character ID: " << this->id << endl;
            cout << "Character   : " << this->name << endl;
            cout << "Video Game  : " << this->getGameName() << endl;
            cout << "Console     : " << this->getConsoleName() << endl << endl;
 
        }
};



int main(){

    // Creating Console object (Parent Class)
    Console console_brand("Nintendo 64");
    //or create object like: (uncomment bolow line)
    //Console console_brand = Console("Nintendo 64");
    

    cout << console_brand.getConsoleName() << endl << endl;

    // Object with parent class inheritance
    // The object inherece the setConsoleName() and getConsoleName()
    Game game_name = Game("Stree Fighter 3"); 
   

    cout << "vided game   : " << game_name.getGameName()    << endl;
    cout << "console Name : " << game_name.getConsoleName() << endl<<endl; 


    // USING the overloaded constructor that calls the parent constructor 
    // Parent constructor : Console
    Game game_name2 = Game("Stree Fighter 3", "Play Station 4"); 

    cout << "vided game   : " << game_name2.getGameName()    << endl;
    cout << "console Name : " << game_name2.getConsoleName() << endl;
    
    
    // object for video game character: Inherence from Game class, which in turns
    // inherence from Console class
    StreetFighter blanka = StreetFighter(27, "Blanka Ultra", "Stree Fighter 3", "Play Station 4");
    StreetFighter ryo(12, "Ryo", "Street Figther 3", "XBox 2"); // object creation way 2

    cout << "\n";
    cout << "Character ID : " << blanka.getID() << endl;
    cout << "Character    : " << blanka.getCharacterName() << endl;
    cout << "video Game   : " << blanka.getGameName() << endl;
    cout << "Console      : " << blanka.getConsoleName() << endl;


    // Using the object print() method 
    cout << endl;
    blanka.print();

    cout << endl;
    ryo.print();

    return 0;

}
```

Output:

```
Nintendo 64

vided game   : Stree Fighter 3
console Name : unknown

vided game   : Stree Fighter 3
console Name : Play Station 4

Character ID : 27
Character    : Blanka Ultra
video Game   : Stree Fighter 3
Console      : Play Station 4

character ID: 27
Character   : Blanka Ultra
Video Game  : Stree Fighter 3
Console     : Play Station 4


character ID: 12
Character   : Ryo
Video Game  : Street Figther 3
Console     : XBox 2
```