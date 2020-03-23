

## Classes and Inheritance

The general form for inheritance is:

```
class dervied-class : access base-class{
    // body of new class
}
```

where **access** determines the status of the base-class members inside the derived class. If the **access specifier** is not used then it is **private** by default. The access specifier is one of the folloiwing:

| access specifier | Meaning |
|------------------|-------------|
| **public** | all public members of the base class will also be public members of the derived class. Yet the **derived-class** has not access to private members of the base-class. | 
|**private** | All public members of the **base-class** become private members of the **derived-class** |
|**protected**| The protected specifier makes members of the base class become **protected** in the derived class, this means that protected elements will not be accessible outside the scope of the derived class ( such as in **main( )** ) |


## Access Specifier 

```c++
class Base{
    private:
        int a;
    protected:
        int b;
    public: 
        int c;
};

class Derived : Base {
    public:
        void funDerived(){
            a = 1;  // This cannot be accessed
            b = 2;  // OK to access
            c = 3;  // OK to access
        }
};

int main(){
    Base obj;

    obj.a = 15;   // Can't be access
    obj.b = 20;   // Can't be access
    obj.c = 45;   // OK to access   

    return 0;
}
```

### Access Specifier Accessing Table
| | Private | Protected | Public |
|---|:-:|:-:|:-:|
|inside class |  OK | OK | OK |
|inside derived class | ---------  | OK | OK |
| object |--------- | ---------| OK |   
## Inheriting Multiple Base Classes

It is possible for a derived class to inherit from two or more classess. This is implemented as follow:
```c++

class Base1{
    // content 
};

class Base2{
    //content
};

class Derived : public Base1, public Base2{
    //content
};

```



### Example: Class inheritance 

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

# Constructors and Destructors in Inheritance

Two questions arise with constructors and destructors in inheritance. (1) **When are base class and derived class constructor and destructor called?** and (2) **How can parameters be passed to a base-class constructor?**


### Example

```C++
#include <iostream>
using namespace std;

class Base{
    public:
        Base(){
            cout << "Default Base Class constructor " << endl;
        }
        Base(int x){
            cout << "Parameter of Base Class: " << x << endl; 
        }
};

class Derived : public Base{
    
    public:
        Derived(){
            cout << "Default Derived Class Constructor" << "\n";
        }
        Derived(int a){
            cout << "Parameter of Derived Class: " << a << endl;
        }
};
```

### Understanding constructor calls 

**case 1**
```c++
int main(){

    Derived d;

    return 0;
}
```
Ouput:
```
Default Base Class Constructor 
Default Derived Class Constructor
```

In this example the order in which the constructors are called are: 
1. Base class default constructor is called first, then
2. Derived class default constructor is called second

**case 2**
```c++
int main(){

    Derived d(10);

    return 0;
}
```
output:
```
Default Base Class Constructor 
Parameter of Derived Class: 10
```

In **case 2** the call order for the constructors is:

1. Base Class default constructor is called first, then
2. Parameterized Derived Class constructor is called

In general when an object of a derived class is created, the base-class constructor is called first, followed by the constructor of the derived class. When the **derived object** is **destroyed**, its destructor is called first, followed by the destructor of the base class. 


### How do we call the parameterized constructor of the base-class?

In order to call the parameterized constructor of the **base-class** the following **constructor** sinxtax is used in the derived class:

```
Derived-constructor(derived-class-parms, base-class-parms) : Base-class1(arg-list),
                                                             Base-class2(arg-list),
                                                             Base-classN(arg-list)
{
    // content of derived constructor
}
```
Using the same example above we implement the following constructor in `class Derived` as follow:

```c++
Derived(int a, int x) : Base(x){
    cout << "Parameter of Derived Class: " << a << endl;
}
```

Using the new parameterized constructor

```c++
Derived d3(10, 20);
```

will generate the following output:

```
Parameter of Base Class: 20
Parameter of Derived Class: 10
```

Notice that in the derived constructor, the **base-class** constructor is called with ` : Base(x)` where `x` is the parameter for the **base-class parameterized** constructor. 

As it is observed from the output of the program the constructor calls are done as:
1. Parameterized constructor of **derived-class** is called `Derived(int a, int x) : Base(x)` but not executed
2. Then, the **base-class** parameterized constructor is called `Base(int x)`
3. After the **base-class** parameterized constructor is executed, it returns to call the **derived-class** parameterized constructor. 

**In general**, the constructor of the **derived-class** must declare the parameter(s) that its class requires, as well as any requred by the **base-class**. 

It is important to understand that arguments to a base-class constructor are passed via arguments to the derived class' constructor. **Therefore**, even if a derived-class' constructor **does not use** any arguments, it still **MUST DECLARE** one or more arguments if the base-class takes one or more arguments. 





### Example: Class inheritance with Constructors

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
        Game(string name, string consoleName) : Console(consoleName){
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

# Types of Inheritance
1. Simple / Single

[[images/Inheritance/Simple_Single_Inheritance.png]]

2. Hierarchical 

[[images/Inheritance/Simple_Single_Inheritance.png]]

3. Multi-level 
4. Multiple 

### Ambiguity when Inherting 
# Virtual Functions and Polymorphism