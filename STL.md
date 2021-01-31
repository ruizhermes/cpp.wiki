# STL 

## Vectors


Vectors are like arrays but dynamic. Their size can be increase or reduce depending on the current needs. In other words, there's no need to know the number of elements a `vector<data_type>` will store in advance, at compile time and runtime.

### Vector declaration/definition

```c++
std::vector<data_type> variableName
std::vector<data_type> variableName(N) // vector with N elements
```

**Example** 

```C++
vector<int>		v;  // no need to specify the vector size
vector<int> 	v = {4, 5, 1, 10, 9}; // vector of integers
vector<int> 	v {4, 5, 1, 10, 9}; // vector of integers
vector<string>  s = {"String1", "String2", "String3"}; // vector
vector<string>  s {"String1", "String2", "String3"}; // vector of strings
vector<double> values(20) // vector with 20 double values - all 0s
vector<long> numbers(20, 99L) // vector with 20 long values - all 99
```
A **vector** only accept elements of its declared element type. Otherwise this will cause an error. 

```c++
s[2] = 10; // error 
v[3] = "hello" //error
```

**Observation:** When creating vectors with a predefine number of elements, the `{ }` is not used. When braces are used to initialize a vector, the compiler interprets it as a **sequence** of initial values. **Read** comments of the following example.

```c++
vector<double> values{20}; // vector contain 1 single double element
vector<long> values{13, 33L}; // vector contains 2 Long values
```
In the first if we wanted a vector with 20 elements this will not allocate memory for 20 elements but it will be a vector with one element only. Similar logic for the second example. 

**Some advantages of vectors**

- Vector knows its size.
- range of vector [**0:v.size()**]
- last element v[**v.size() - 1**]
- two `vector<>` containers can be compared using `<, >, <=, ==, and != ` operators
- assigning one `vector1<>` to another `vector2<>` copies all elements of `vector1<>` to `vector2<>` but overrides any elements that might have been there before. 
- vectors can be stored inside other **containers** (e.g. vector of vectors)


**Vector functions**

- v.size()
- v.push_back()
- v.front()
- v.back()
- v.assign({ })
- v.empty()   -- do not confuse this one with `clear()` this checks if a vector is empty. 
- v.clear()   -- this empties/clears all elements of the vector.
- v.pop_back()

### Traversing a vector

**Traversing vector elements example 1:**

```c++
vector<int> v = {4, 5, 3, 2, 1, 10}

for(int i = 0; i < v.size(); i++){
    std::cout << v[i] << '\n';
}
```

**Traversing vector elements example 2: (range-for-loop)**
```c++
vector<int> v = {4, 5, 3, 2, 1, 10}

for(int x : v){  // for each x in v
    std::cout << x << '\n';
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


**Example 1 Using Vectors**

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

**Example 2 Using Vectors**

```C++
int main() {

	//Vector container
	vector<int> aVec;

	//List container.
	list<double> myList;


	aVec.push_back(5);
	aVec.push_back(4);
	aVec.push_back(3);
	aVec.push_back(2);
	aVec.push_back(1);

	myList.push_back(5.954);
	myList.push_back(4.873);
	myList.push_back(3.135);
	myList.push_back(2.851);
	myList.push_back(1.9999);


	//Display and sort vector

	cout << "Vector before sorting " << endl;
	for (vector<int>::iterator it = aVec.begin(); it != aVec.end(); it++) {
		cout << *it;
	}
	cout << endl << endl;


	bubbleSort(aVec.begin(), aVec.end());

	//print sorted vector
	cout << "Sorted vector is " << endl;
	for (vector<int>::iterator it = aVec.begin(); it != aVec.end();it++) {
		cout << *it;
	}
	cout << endl << endl;

	//Display and sort list
	cout << "List before sorting " << endl;
	for (list<double>::iterator it = myList.begin(); it != myList.end(); it++) {
		cout << *it << " ";
	}
	cout << endl << endl;

	bubbleSort(myList.begin(), myList.end());

	//print sorted list 
	cout << "Sorted list is " << endl;
	for (list<double>::iterator it = myList.begin(); it != myList.end(); it++) {
		cout << *it << " ";
	}
	cout << endl << endl;

	return 0;
}
```


## Some algorithms implemented with VECTORS

**Bubble Sort Algorithm with vector**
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

**Using containers with Template classes in bubble sort**

```C++
template<typename TContainer>
void bubbleSort(TContainer begin,TContainer end) {
	from(TContainer i = begin;i != end;i++) {
		for(TContainer j = begin;j != i;j++) {
			if(*i < *j) {
				std::swap(*i,*j);
			}
		}
	} 
}

```

