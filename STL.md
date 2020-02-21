# STL 

## Vectors

Vectors are the simplest and most useful way to store data. A sequence of elements that can be accessed by an index.

- Vector knows its size.
- range of vector [**0:v.size()**]
- last element v[**v.size() - 1**]

**Vector functions**

- v.size()
- v.push_back()


Example:

```C++
vector<int> v = {4, 5, 1, 10, 9}; // vector of integers
vector<string> s = {"String1", "String2", "String3"}; // vector of strings
```

A **vector** only accept elements of its declared element type. Otherwise this will cause an error. 

```
s[2] = 10; // error 
v[3] = "hello" //error
```
Declaring a vectors of a specific size without specifying its element values.

```c++
vector<int> v(6);
vector<string> s(6);
```

## Traversing a vector

Traversing vector elements example 1:

```c++
vector<int> v = {4, 5, 3, 2, 1, 10}

for(int i = 0; i < v.size(); i++){
    std::cout << v[i] << '\n';
}
```

Traversing vector elements example 2: (**range-for-loop**)
```c++
vector<int> v = {4, 5, 3, 2, 1, 10}

for(int x : v){  // for each x in v
    std::cout << x << '\n';
}
```
## Vector without specific size

A vector can be started empty and grow its size as we read or compute the desired data. Hence, you need not specify the size of a **vector** in advance. 

### v.push_back() function

- push_back() adds a new element to the vector
- the new element becomes the last element of the vector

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

** Example using Template with containers** 
Bubble sort is used as an example to show how the Template with containers work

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

