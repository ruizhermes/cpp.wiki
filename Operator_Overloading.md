## Operator Overloading

Operator overloading allows you to define the meaning of an operator for a particular class. When an operator is overloaded, none of its original meaning is lost but a **new operation** relative to a specific class, **is defined**.

The general form of an operator function is:

```
type classname::operator#(arg-list)
{
    //operation relative to the classs
}
```

In the template above the **#** is substituded for the operator that is being overloaded (e.g. `type classname::operator+(arg-list)` **+** is being overloade in this example).

The return value is often of the **same type** as the class for which the operator is being overloaded. 

Operator function can be:

1. Members of a class
2. non-Members of a class (often **friend** functions)

## Operator Overloading Using Member Functions

To demonstrate how overloading is done, a class `point_3d` is created where the **+**, **=**, and **++** operators are overloaded. 

```c++
class point_3d{
    private:
        float x, y, z;
    
    public:
        point_3d(){
            this->x = 0.0;
            this->y = 0.0;
            this->z = 0.0;
        }

        point_3d(int x, int y, int z){
            this->x = x;
            this->y = y;
            this->z = z;
        }

        void displayPoint();

        // overloading operator 
        point_3d operator+(const point_3d& pointObject);
        point_3d operator=(const point_3d& pointObject);
        point_3d operator++(); //prefix increment
        point_3d operator++(int notused);
};
```

### overloading definitions for "+" and "=" operators 
```c++
// overloading operator +
point_3d point_3d::operator+(const point_3d& pointObject){
    point_3d temp; 

    temp.x = this->x + pointObject.x;
    temp.y = this->y + pointObject.y;
    temp.z = this->z + pointObject.z;

    return temp;
}

//overloading operator =
point_3d point_3d::operator=(const point_3d& pointObject){

    this->x = pointObject.x;
    this->y = pointObject.y;
    this->z = pointObject.z;

    return *this;
}
```

**Observations**
- `operator+` and `operator=` functions only have one parameter
- When a binary operator is overloaded using a **member function**, only one argument is **explicitly** passed to it. The other argument is **implicitly** passed using the **this** pointer.  
- **this->x** is associated with the object that invokes the function. 
- In the two cases the objects on the left side of the operation causes the call to the operation function as in the following example:

```c++
int main(){

    point_3d p1(0,2, 10);
    point_3d p2(10,20, 30);
    point_3d p3;

    p3 = p1 + p2; 

    return 0;
}
```

where **p1** calls the overloading function for **+** 

- The assignment operator causes one of the arguments to be modified. 
- Most often, the return value of an **overload assignment** operator is the object on the left, after the assigment has been made. In the example above such is the case for **p3**. 

### overloading definitions for prefix and postfix unary "++""

```c++
// overloading operator prefix ++
point_3d point_3d::operator++(){

    this->x++;
    this->y++;
    this->z++;

    return *this;
}

// overloading operator postfix ++
point_3d point_3d::operator++(int notused){

    point_3d temp = *this; // save original value

    x++;
    y++;
    z++;

    return temp;
}
```

The parameter `int notused` is not used by the function. This parameter is simply a way for the compiler to distinguish between the **prefix** and **postfix** forms of the increment operator. 

### Restrictions to overloading operators

1. The precedence of any operator cannot be altered
2. The number of operands required by an operator cannot be alter
3. Operatorn functions cannot have default arguments

### Operators that cannot be overload

**. ,   :: ,  .\* , ?**


## Operator Overloading Using Non-Member Functions

- Non-member functions, including **friend** functions do not have a **this** pointer. 
- When a **friend function** is used to overload an operator, both operands passed explicitly when a **binary** operator is overloaded, and a single operand is passed when **unary** operator is overloaded. 


```C++
class point_3d{
    private:
        float x, y, z;
    
    public:
        point_3d(){
            this->x = 0.0;
            this->y = 0.0;
            this->z = 0.0;
        }

        point_3d(int x, int y, int z){
            this->x = x;
            this->y = y;
            this->z = z;
        }

        void displayPoint();

        // overloading operator 
        friend point_3d operator+(point_3d op1, point_3d op2);
        friend point_3d operator++(point_3d& op1);
        friend point_3d operator++(point_3d& op1, int notused);
};

// Overloading + operator
point_3d operator+(point_3d op1, point_3d op2){
    point_3d temp;

    temp.x = op1.x + op2.x;
    temp.y = op1.y + op2.y;
    temp.z = op1.z + op2.z;

    return temp; 
}

point_3d operator++(point_3d& op1){
    
    op1.x++;
    op1.y++;
    op1.z++;

    return op1;
}

point_3d operator++(point_3d& op1, int notused){
    point_3d temp = op1;

    op1.x++;
    op1.y++;
    op1.z++;

    return temp;
}

```

**One situation in which friend functions are useful to overload operators is when it is desired an object of a built-in type to occur on the left side of a binary operation**

## Overloading [] operator

- the **[ ]** can only be overloaded relative to a class, and only by a **member function**.

- The general form is:

```
type class-name::operator[](int index)
{
    //....
}
```

### Example 1
```c++
// Overload [].
#include <iostream>
using namespace std;

const int SIZE = 3;

class atype {
    private:
        int a[SIZE];

    public:
        atype() {
            register int i;
            for(i=0; i<SIZE; i++) a[i] = i;
        }
        int operator[](int i) {return a[i];}
};

int main()
{
    atype ob;

    cout << ob[2]; // displays 2

    return 0;
}
```

### Example 2: Overloading such that [ ] can be used in both sides of the assignment

Specify the return value of `operator[]()` be a reference

```c++
// Return a reference from [].
#include <iostream>
using namespace std;

const int SIZE = 3;

class atype {
    private:
        int a[SIZE];
    public:
    atype() {
        register int i;
        for(i=0; i<SIZE; i++) a[i] = i;
    }
    int &operator[](int i) {return a[i];}
};

int main()
{
    atype ob;
  
    cout << ob[2]; // displays 2
    cout << " ";
    ob[2] = 25; // [] on left of =
    cout << ob[2]; // now displays 25
  
    return 0;
}
```