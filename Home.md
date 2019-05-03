Welcome to the C_plus_plus wiki!
## 1D Arrays
### Declaring Arrays and Initialization
```
dataType Name[size];
dataType Name[size] = { initializtion }
```
example:
```
int   iArray[5] = {1, 2, 5, 7, 9}
float fArray[5] = {1.2, 3.5, 4.2}
```
## 2D arrays 
### Declaring 2D Arrays
```
dataType Name[row_size][col_size] = { {row initi}, {col_init} };
```
example
```
int iArray2D[2][3] = { {2, 5, 9}, {6, 9, 15} };
```


## Pointers
### Declaring and Initializing Pointers

'''
   int x = 10;
    int *p;
    p = &x;

    cout << " x value : " << x  << endl;

    cout << "\n\n";
    cout << " x addr  : " << &x << endl;
    cout << " p value : " << p  << endl;

    cout << "\n";
    cout << " p ddr   : " << &p << endl;
    
    cout << "\n";
    cout << " *p value: " << *p << endl;
    cout << "\n";

'''