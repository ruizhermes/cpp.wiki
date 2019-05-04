Welcome to the C_plus_plus wiki!
## 1D Arrays
### Declaring Arrays and Initialization
```
dataType Name[size];
dataType Name[size] = { initializtion }
```
example:
```C++
int   iArray[5] = {1, 2, 5, 7, 9}
float fArray[5] = {1.2, 3.5, 4.2}
```
## 2D arrays 
### Declaring 2D Arrays
```
dataType Name[row_size][col_size] = { {row initi}, {col_init} };
```
example
```C++
int iArray2D[2][3] = { {2, 5, 9}, {6, 9, 15} };
```


## Pointers
### Declaring and Initializing Pointers

```C++
int x = 10;
int *p;
p = &x;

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

### Memory allocation and Deallocation (heap memory)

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

## Functions
### Function Declaration and use

A function in C++ has the following format:

```
**return_type Function_Name( Parameter_List){**
    **do something inside the funtion **


    **return <value>**
}
```