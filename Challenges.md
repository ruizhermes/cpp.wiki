### Challenge 001 

complete the function parseInts(string str) that parses an input string `str` consisting of comma-separted integers. Function returns a vector of `int` representing the integers 

Funtion to complete:

```c++
vector<int> parseInts(string str) {
	// Complete this function
}
```

Example:

Input:
```
23,4,56
```
Output:
```
23
4
56
```

```c++
vector<int> parseInts(string str) {
	// Complete this function
    stringstream ss(str);
    int iValue;

    vector<int> return_values;

    while(ss >> iValue){
        return_values.push_back(iValue);
        if(ss.peek() == ',')
            ss.ignore();
        
    }
    
    return return_values;
}

int main() {
    string str;
    cin >> str;
    vector<int> integers = parseInts(str);
    for(int i = 0; i < integers.size(); i++) {
        cout << integers[i] << "\n";
    }
    
    return 0;
}
```