# STL 

## Vectors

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

