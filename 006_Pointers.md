## Pointers

A **pointer** is a variable that contains a memory address. The address is often the location of the variable the pointer is pointing to. 

```
type *var-name
```


## Declaring and Initializing Pointers

```C++
int x = 10;
int y = 5;

// pointer declaration and initialization
int *p;
p = &x;

// or it could be also done in single line as
int *ip2 = &y;

cout << " x value : " << x  << endl;

cout << "\n\n"
cout << " x addr  : " << &x << endl;
cout << " p value : " << p  << endl;

cout << "\n";
cout << " p ddr   : " << &p << endl;
    
cout << "\n";
cout << " *p value: " << *p << endl;
cout << "\n";

```

## Pointer Base Type is Important !!!

The **base type** of a pointer determines the type of data that the compiler assumes the pointer is pointing to. The pointer variables **must always** point to the correct type of data. 

```c++
int *p;
double f = 19.99;

p = &f  // ERROR: Cannot assign a double pointer to integer pointer
```

Although two pointers must have compatible types in order for one to be assigned to another, you can override this restriction (at your own risk) by using a cast:

```c++
int *p;
double f;

p = (int *) &f; // Technically OK but not the best practice
```
To use a cast for this purpose is questionable, because the base type of a
pointer determines how the compiler treats the data it points to. In this case, even
though **p** is actually pointing to a floating-point value, the compiler still **"thinks"**
that **p** is pointing to an integer. The following code illustrates this issue:

```c++
#include <iostream>
using namespace std;
int main()
{
    double x, y;
    int *p;
    
    x = 123.23;
    p = (int *) &x; // use cast to assign double * to int *
    y = *p;         // What will this do?
    
   cout << y; // What will this print?
    
   return 0;
}
```

**p** (which is an integer pointer) has been assigned the address of **x**
(which is a double). Thus, when **y** is assigned the value pointed to by **p**, **y** receives
only **four bytes of data** (and not the eight required for a double value), because **p** is
an integer pointer. Therefore, the **cout statement** displays **not 123.23**, but a **garbage
value** instead.

## Assigning Through a Pointer

```c++
    int x = 10;
    int *p;
    
    *p = 10;
```

To increment or decrement the value the pointer is pointing to is done with the following sintax:

```c++
(*p)++ // increment 
(*p)-- // decrement 
```

where the parenthesis is required since the **\*** operator has lower precedence than the **++** operator

### Example 

```c++
#include <iostream>
using namespace std;

int main()
{
    int *p, num;
    p = &num;
    *p = 100;
    
    cout << num << ' ';
    (*p)++;
    cout << num << ' ';
    (*p)--;
    cout << num << '\n';

    return 0;
}
```
The code above should output:
```
100 101 100
```
## Pointer Arithmetic 

There are four arithmetic operations:

- ++
- \--
- \+
- \-

Assuming that `ip` is a pointer to an integer and that its value is the address 2000, then:

`ip++` new value will be **2004** and NOT! **2001**, each time the pointer **ip** is incremented, it will point to the **next integer**. 

`ip--` will have a neww value of **1996** 

Each time the pointer is either incremented or decremented, it will point to the memory location of the next (previous) element of its base type. 

`ip = ip + 9` adds an integer to the pointer **ip**. This will make **ip** point to the nineth element of **ip** base type, beyond the one that is currently pointing. Similar analogy is interpreted when subtracting as in `ip = ip - 9` 

Pointers cannot be added between them, but they can subtract one another (if they are of the same type). The remainder will be the number of elements of the base type that **separate** the two pointers.

## Pointers and Arrays

There is a close relationship between pointers and arrays, and frequently a pointer and an array are interchangeable. 

Consider:

```c++
char str[80];
char *p1;

p1 = str;
```

- **p1** is assigned the address of the first element in the **str** array. 
- Access the elements of the **str** array, can be performed for example by `*(p1+4)` notation, where **4** is added to the pointer to access the 5th element of the array. 
- Pointer arithmetic can sometimes be faster than array indexing.

### INDIXING A POITNER

In C++, it is possible to index a pointer as if it were an array. 

```c++
// Indexing a pointer like an array
#include <iostream>
#include <cctype>
using namespace std;

int main()
{
    char str[20] = "hello tom";
    char *p;
    int i;

    p = str;

    // now, index p like an array
    for(i=0; p[i]; i++) 
        p[i] = toupper(p[i]);

    cout << p; // display the string

    return 0;
}
```
Output:
```
HELLO TOM
```

## Memory allocation and Deallocation (heap memory)

It is good practice to de-allocate the memory used by the pointer  
This memory is in the **heap** and needs to be freed.



```C++
    int *p2 = new int[5];

    p2[0] = 12;
    p2[1] = 13;

    cout << p2[1] << endl;
    
    delete []p2; //freeing the memory used by pointer p2
    p = nullptr;
```

## Some Problems Using Pointers

There are 3 common mistakes a programmer might do when working with pointers:

1. **Uninitialized Pointer**
2. **Memory Leak**
3. **Dangling Pointer**

### 1. Uninitilized Pointer

When using uninitialized pointer we potentially can ge a run-time error. The following example explains this

```c++
int *p;

*p = 25;
```
In this case we can see that the pointer is being used without initializing it first. This is an invalid and source of error. The pointer `*p` has some memory that could be garbage or that is not part of the program.

There are 3 ways that we can correct this:

1. If a variable already exist then initialized the pointer to point to that variable
    ```c++
    int x = 10;
    int *p;

    p = &x;
    ```

2. If we know the address for that pointer, we can directly assign the address to the pointer
    ```c++
    int *p;
    p = (int *)0x4F32
    ```

3. Dynamically allocating and assign to the pointer
    ```c++
    int *p;
    p = new int[5];
    ```

With either of the initialization methods, there will not be a **run-time** error and writing the following statement will be valid.

```c++
cout << *p << endl;
```

### 2. Memory Leak

This happens when we allocate memory in the heap and we do not de-allocate that memory. Then this is consired as a **memory leak**.

If we continue allocating memory and not freeing that memory then at one point we might run out of memory. The following code snipet shows how to do this.

```c++
int *p = new int[5];

// some code using the array pointer


delete [] p; //de-allocating the memory
p = NULL;
// or the following assignments
p = 0;
p = nullptr;
```

The logic in the snipet above is that after using the allocated memory, one needs to delete that memory `delete []p` and then assign the pointer to **NULL, or 0, or nullptr**


### 3. Dangling Pointer

This situation will generate a run-time error. The source of this error is caused when there is function that takes a pointer as its only or one of its arguments and deletes the allocated memory, which is used by the pointer in the main function. 

When the control returns to the calling function (main in the snipet below), and we try to access the pointer in main then a run-time error will occur, because the pointer in the main function is trying to access memory that has been deleted.

```c++
void fun(int *q){
    // do something with the pointer q


    delete []q;
}

void main(){

    int *p = new int[5];

    fun(p)

    cout << *p << cout::endl; // run-time error. Memory has been deleted by fun
}
```
