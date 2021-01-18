An array is a fundamental way of representing a sequence of objects in memory. An array can be allocated statically, on the **stack**, or on the **heap memory**. 

An array of elements of type **char** can be declared like:

```c++
char v[6];    // array of 6 characters
``` 
## 1D Arrays
### Declaring Arrays and Initialization
```
dataType Name[size];
dataType Name[size] = { initializtion }
dataType Name[]     = { initializtion }
```
example:
```C++
int   iArray[5] = {1, 2, 5, 7, 9}
int   iArray[]  = {1, 2, 5, 7, 9}  //same as the previous one
float fArray[5] = {1.2, 3.5, 4.2}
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
```
dataType Name[row_size][col_size] = { {row initi}, {col_init} };
```
example
```C++
int iArray2D[2][3] = { {2, 5, 9}, {6, 9, 15} };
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

