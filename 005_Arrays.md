An array is a fundamental way of representing a sequence of objects in memory. An array can be allocated statically on the **stack**, or in the **heap memory**. 

The elements of an array are of the same data type. For example if an array of integers is declared, then not floats or chars elements are allowed in the array. 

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
```

## Accessing Array elements

Example 1:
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