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
    complex& operator+=(complex z) { re+=z.re , im+=z.im; return ∗this; } // add to re and im
                                                                          // and return the result
    complex& operator−=(complex z) { re−=z.re, im−=z.im; return ∗this; }
    complex& operator∗=(complex); // defined out-of-class somewhere
    complex& operator/=(complex); // defined out-of-class somewhere
};
```

the **const** specifier on the functions returning the **real** and **imaginary** parts indicate that these functions do not modify the object for which they are called.