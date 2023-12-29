An array is a fundamental way of representing a sequence of objects in memory. An array can be allocated statically on the **stack**, or in the **heap memory**. 

The elements of an array are of the same data type. For example if an array of integers is declared, then not floats or chars elements are allowed in the array. 

In C++ the arrays indices start with 0

### Example

Declaring an array of elements of type **char** :

```c++
char v[6];    // array of 6 characters
``` 




## 1D Arrays
### Declaring Arrays and Initialization

```C++
dataType Name[size];
dataType Name[size] = { initializtion }
dataType Name[]     = { initializtion }
```
example:
```C++
int   iArray[5] = {1, 2, 5, 7, 9}
int   iArray[]  = {1, 2, 5, 7, 9}  //same as the previous one
float fArray[5] = {1.2, 3.5, 4.2}
int   iArray[5] = {10, 20, 23,}     // will initialize 3 elements and set the remaing 2 to 0

int iArray[] = {1, 2, 3, 4, 5} // in this case the size of the array will be the same size as the number of elements in initialization
```

## Accessing Array elements

Array's elements are accessed by using the element's index such that:
```c++
iArray[index]
*(iArray + index ) // Pointer format
```
where `index` is the element index in the array. 

### Example
```c++
int   iArray[5] = {1, 2, 5, 7, 9}

printf("%d", iArray[0]); // C
std::cout << iArray[0] << std::endl; // C++

std::cout << *(iArray + 2) << std::endl; // Using pointers
```

To traverse all the elements we can use a for loop, such as in the nex example

### Example
```c++
void print()
{
    int v[] = {0,1,2,3,4,5,6,7,8,9};
    
    for (auto x : v)
        cout << x << '\n';

    for (auto x : {0,1,2,3,4,5,6,7,8,9})
        cout << x << '\n';     
}
```

Example 2:

```c++
void increment()
{
    int v[] = {0,1,2,3,4,5,6,7,8,9};
    
    for (auto& x : v)
        ++x;

}
```

In example 2 a **reference** is used **(auto& x)**. Keep in mind that a **reference** cannot be made to refer to a different object after its initialization. 

<br>

## Arrays Declared in Heap Memory

Lets have the following array declarations
```c++
void main ()
{
    int A[5];
    int *pArray;

    pArray = new int[5]; // C++ syntax

    pArray = (int *)malloc(5*sizeof(int)) // C syntax
}
```
In order to access anything in Heap Memory we need to have a pointer. In the example above we have `*pArray` pointer. This array variable is in the stack memory.

The declaration `pArray = new int[5]` will allocate memory in Heap. The pointer `pArray` will be pointing to the address (beginning address) of the memory allocated by the statement `pArray = new int[5]`.

Remember that we get the memory in Heap when we use the keyword `new`. Otherwise the variables will get the memory in the `stack`. 

The `new` is an operator in C++. 

If we are coding in C, then the syntax `pArray = (int *)malloc(5*sizeof(int))` will allocate the memory in the Heap. 

### Array Resizing

Whenever an array with size is created in Heap or Stack it cannot be resized. The size cannot be changed. 

It is only possible to change the size of an array but only if the array has been declared in Heap memory. If the array was declared in the Stack memory then that will not be possible.  

### Accessing Array Elements In Heap

Accessing is the same syntax as accessing element in the stack
```c++
A[0] = 10;
pArray[0] = 10;

```

### Avoid Memory Leak 

After finishing using the memory in heap, it is enforced to delete the memory if not longer required. This will avoid memory leak problems.

```c++
delete []pArray // C++
free(pArray)    // C
```

<br>

## 2D arrays 
### Declaring 2D Arrays

**Initialization:**
```c++
dataType Name[row_size][col_size] = { {row1_init}, {row2_init} };
dataType Name[][col_size]         = { {row1_int }, {row2_int},..., {rowN_init}};
dataType Name[row_size][col_size] {};
```

In the last array declaration (above), the compiler decides the size of the first dimension (left most) from the set of initializing values. This is seen in the second example below, where the compiler will set the first dimension size equal to 4 (`iArray2D[][3] ==> iArray[4][3]`)


**example**
```C++
int iArray2D[2][3] = { 
                        {2, 5, 9}, 
                        {6, 9, 15} 
                     };

int iArray2D[][3] = { 
                        {2, 5, 9}, 
                        {6, 9, 15}, 
                        {6, 9, 15},
                        {2, 5, 9}
                     };
```

**Accessing multidimentional Arrays**

```C++
for (size_t i = 0; i < row_size; ++i){          // iteration over rows
    for(size_t j = 0; j < col_size; j++){       // iteration over columns
        std::cout << std::setw(4) << iArray[i][j];        
    }
    std::cout<< endl;
}
```

**What it cannot be done when initializing multidimensional arrays**

You cannot let the compiler deduce any dimensions of your multi-dimensional array. The following array declaration is **invalid and will not compile**

```c++
double iArray2D[][] {
                        {2, 5, 9}, 
                        {6, 9, 15}, 
                        {6, 9, 15}
                    };
```