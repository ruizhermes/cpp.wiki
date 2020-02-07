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
### Function Declaration and Use

A function in C++ has the following format:

```
return_type Function_Name( Parameter_List)
{
    
       do something inside the funtion

       return <value>
}
```

Example:

```C++

#include <iostream>
using namespace std;

// Declaring function Prototype 
int add_integers(int, int);

int main()
{
    int x = 10; 
    int y = 20;
    int z = 0;

    // calling the function    
    z = add_integers(x, y);

    cout << " Adding x and y results in: " << z << endl;

    return 0;
}

// Declaring the functions below the main()
int add_integers(int x, int y)
{
    return x + y;
}
```

### Function Overloading

Multiple functions can have the same name but they will be chosen when called from the main() function via the number of arguments and argument data types.

```C++

#include <iostream>
using namespace std;

// Function Overloading examples
float add(float, float);
float add(float, float, float);
int   add(int, int);

int main()
{

    // Function overloading example 
    cout << "sum of 2 floats is: " << add(2.5f, 1.2f) << endl;
    cout << "sum of 3 floats is: " << add(2.5f, 1.2f, 1.1f) << endl;
    cout << "sum of 2 integer is: " << add(2, 2) << endl;

    return 0;
}

// Declaring the functions below the main()
float add(float x, float y)
{
    return x + y;
}

float add(float x, float y, float z)
{
    return x + y + z;
}

int add(int x, int y)
{
    return x + y;
}

```

### Function Template
Function templates are functions that can operate with **generic types**

Format:
```
template<class identifier> 
function declaration
```

Examples:
```C++
template<class myType>
myType GetMax( myType a, myType b)
{
    return (a > b)? a:b;
}
 
template<class T>
T maxValue(T x, T y)
{
    if(x > y)
        return x;
    else
        return y;
}

int main()
{
    int   c = maxValue(10, 5);
    float d = maxValue(10.5f, 4.3f);
    
    int i=5;
    int j=6;
    float l = 10.3, m = 2.3;
    int k, r;
    
    k = GetMax<int>(i,j);
    r = GetMax<float>(l,m);

    return 0;
}
```

## Classes

Class general format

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

## STL 
### Vectors

Vectors are like arrays but dynamic. Their size can be increase or reduce depending on the current needs. 

```C++
#include <iostream>
#include <vector>

using namespace std;


int main(){

    vector<int> v = {10, 20, 30, 40};

    cout<<"Initial Vector"<<endl;
    cout<<"[ ";
    for(int x: v){
        cout<< x << " " ;
    }
    cout<<" ]";
    cout <<"\n\n";
    
    // Adding elements to the end of the vector
    cout<<"Adding elements to the vector"<<endl;
    v.push_back(50);
    v.push_back(60);

    cout<<"[ ";
    for(int x: v){
        cout<<x << " " ;
    }
    cout<<" ]";
    cout <<"\n\n";
    
    // Removing elements of the array
    // The elements are removed from the back of the vector
    // THe last element should be removed [ 60 ] from this example
    cout<<"Removing elements from the vector\nlast element is removed"<<endl;
    v.pop_back();
    
    cout<<"[ ";
    for(int x: v){
        cout<<x << " " ;
    }
    cout<<" ]";
    cout <<"\n\n";



    return 0;
}

```

### Iterators

```C++
std::vector<int> myvec;
from(std::vector<int>::iterator i = myvec.begin();i != myvec.end();i++) {
	for(std::vector<int>::iterator j = myvec.begin();j != i;j++) {
		if(*i < *j) {
			std::swap(*i,*j);
		}
	}
} 
```

