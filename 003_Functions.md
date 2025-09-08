# Functions in C++

## Introduction

Functions in C++ are blocks of code designed to perform a specific task. They allow programmers to structure code more efficiently, promote reusability, modularity, and ease of maintenance. Functions are the foundation of procedural programming and are deeply integrated into C++'s object-oriented design as well.

---

## 1. Basic Function Structure

A function in C++ is a reusable block of code that performs a specific task. It takes inputs (called **parameters**), does something with them, and may return an output (called the **return value**).

```cpp
return_type function_name(parameter_list) {
    // function body
    return value; // if return_type is not void
}
```

### Example:

```cpp
int add(int a, int b) {
    return a + b;
}
```

In this example:

- `int` is the return type (this function returns an integer).
- `add` is the name of the function.
- `int a` and `int b` are the input parameters.
- `return a + b;` sends back the sum of the two numbers.

Why use it? This avoids writing the same logic again and again. Instead of writing "a + b" every time, we call `add(a, b)`.

---

## 2. Function Declaration vs. Definition

In C++, you can **declare** a function before you actually write its full logic. This tells the compiler that the function exists.

- **Declaration (Prototype):** Gives the function's name, return type, and parameters without writing the body.
- **Definition:** Provides the actual logic or steps inside the function.

### Example:

```cpp
// Declaration
int multiply(int, int);

// Definition
int multiply(int a, int b) {
    return a * b;
}
```

Why is this useful? It lets you organize code, especially in bigger projects where functions are defined after the place they're used.

---

## 3. Function Parameters

Parameters are like labeled containers that hold the values a function needs to work with. When calling a function, you provide values (called **arguments**) to fill those slots.

### 3.1 Pass by Value

The function gets a **copy** of the argument. Changes to the parameter inside the function do **not** affect the original value.

```cpp
void modify(int x) {
    x = 100;  // Only changes the local copy
}
```

Use this when you don't want the original value to be changed.

### 3.2 Pass by Reference

The function receives a **reference** (an alias) to the original variable. Any change inside the function affects the original value in the `main` function.

Call by reference is used when when the parameter passed to the function need to be modified. Also, when having functions with parameters called by reference, aviod writing complex logic because the code is copied in the main function block, hence if called multiple times then the function code is copied that many times.

When call-by-reference function is used, the function automatically becomes an **in-line function**

**Call-by-Reference Function Structure**

```cpp
return_type function_name(paramter_type &variable_name,...) {
    // function body
    return value; // if return_type is not void
}
```

**Example**

```cpp
#include <iostream>

void changeVariable(int& x);
void swap(int& x, int& y);

int main()
{

    int x = 10;
    int y = 20;

    std::cout <<"Before x = " << x << std::endl;
    changeVariable(x);
    std::cout << "After x = " << x << std::endl;

    std::cout << "Swapping Variables" << std::endl;
    std::cout << "Before swap x = " << x << " y = " << y << std::endl;
    swap(x, y);
    std::cout << "After swap  x = " << x << " y = " << y << std::endl;


    return 0;
}

void swap(int& x, int& y)
{
    int temp;
    temp = y;
    y = x;
    x = temp;
}

void changeVariable(int& x)
{
    x = 2; // Changes the variable value to 2
}
```

Useful when you want the function to update or modify the original variable.

### c. Pass by Pointer

You send the **memory address** of the variable. The function can use that address to change the actual value.

```cpp
void modify(int* x) {
    *x = 100;  // Changes the original value using a pointer
}
```

Pointers are powerful but require more careful handling.

---

## 4. Default Arguments

Sometimes, you want a function to be flexible and still work even if not all the inputs (arguments) are provided by the person or part of the program calling it. In C++, you can assign default values to one or more of the function's parameters. This means if a value is not provided when the function is called, the function will automatically use the default value instead. This helps make your code easier to use and avoids forcing the caller to always provide every argument.

```cpp
void greet(string name = "Guest") {
    cout << "Hello, " << name << endl;
}
```

Calling `greet();` will print "Hello, Guest". If you call `greet("Alex");`, it prints "Hello, Alex".

---

## 5. Function Overloading

You can create multiple functions with the same name but different parameter types or counts.

```cpp
int add(int a, int b) {
    return a + b;
}

double add(double a, double b) {
    return a + b;
}
```

This is useful when the logic is similar, but the inputs might be different. The compiler chooses the right one based on the arguments.

---

## 6. Inline Functions

When a function is small, calling it repeatedly can cause tiny delays. An **inline function** tells the compiler: "Instead of calling this function, just paste its code where it's used."

```cpp
inline int square(int x) {
    return x * x;
}
```

This can make programs slightly faster but can increase code size.

---

## 7. Recursive Functions

A **recursive function** is a function that calls **itself**.

```cpp
int factorial(int n) {
    if (n <= 1) return 1;
    return n * factorial(n - 1);
}
```

This is used for problems that can be broken into smaller, similar problems (like computing factorial, Fibonacci, etc.).

Important: Always make sure the recursion has a **base case** (a stopping condition), or it will run forever.

---

## 8. Lambda Functions (C++11 and later)

A **lambda** is a small, unnamed function that you can write in-line. It's mostly used for short, simple tasks like sorting or filtering data.

```cpp
auto add = [](int a, int b) { return a + b; };
cout << add(3, 4);  // Outputs 7
```

Think of it like a quick, one-time function that you don't want to write separately.

---

## 9. Function Pointers

Function pointers are variables that store the address of a function. Just like you can point to variables using pointers, you can also point to functions, allowing indirect function calls. This is particularly useful in scenarios where the function to be executed is determined at runtime.

### Basic Syntax:

```cpp
return_type (*pointer_name)(parameter_list);
```

### Example:

```cpp
int multiply(int a, int b) {
    return a * b;
}

int (*funcPtr)(int, int) = multiply;
cout << funcPtr(2, 3);  // Outputs 6
```

### Beginner Explanation:

In this example, we're doing two important things:

1. We define a function pointer `funcPtr` that can point to any function that takes two `int` values and returns an `int`. We assign it the address of the `multiply` function.

2. We then use `funcPtr` to call the `multiply` function indirectly, just like you would call the function directly. So `funcPtr(2, 3)` is the same as calling `multiply(2, 3)`, which returns `6`.

This approach lets us treat functions like data — we can store them in variables, pass them around, and call them when needed. This is very useful when we want our code to choose what function to use at **runtime**, based on user input or other logic.

### Function Pointer Use Cases:

- **Callback Mechanisms:** You can pass a function pointer to another function, enabling it to call back the function.
- **Dynamic Function Selection:** In programs that require multiple processing strategies, function pointers allow you to dynamically choose the processing function at runtime.
- **Event Handling Systems:** Common in GUI and embedded systems where actions are taken in response to certain events.
- **Plugin Architectures:** They enable calling user-defined functions from libraries or external modules without recompiling code.

### Example with Function as Parameter:

```cpp
void executeOperation(int x, int y, int (*operation)(int, int)) {
    cout << "Result: " << operation(x, y) << endl;
}

int add(int a, int b) { return a + b; }
int subtract(int a, int b) { return a - b; }

executeOperation(5, 3, add);       // Outputs 8
executeOperation(5, 3, subtract);  // Outputs 2
```

Function pointers make your code more flexible and extensible by enabling decoupling of function execution from hardcoded function calls.

---

## 10. Const Functions (for Member Functions)

When a function is part of a class, and you want to make sure that calling this function will **not** change any member variables of the class, you can declare it as `const`.

```cpp
class MyClass {
public:
    int getValue() const {
        return value;
    }
private:
    int value = 10;
};
```

This helps protect the data inside objects and makes sure that the function only **reads** values but doesn’t **modify** them.

---

## 11. Function Templates

Templates let you create functions that work with any type. Instead of writing different versions of the same function for `int`, `double`, etc., you write it once using a **template**.

```cpp
template <typename T>
T max(T a, T b) {
    return (a > b) ? a : b;
}
```

Now you can call `max(3, 7)` or `max(3.5, 2.1)`, and the compiler will figure out the right type.

This makes your code shorter, cleaner, and easier to reuse.

---

## Conclusion

Understanding functions in C++ is essential to mastering the language. They form the basis of procedural and modular programming and integrate seamlessly into object-oriented and template-based designs. Proper usage of functions promotes code reuse, maintainability, and clarity.

Even if you're completely new to programming, getting comfortable with functions is a great first step toward writing powerful and organized code.
