# Control Structures in C++

Control structures in C++ determine the flow of program execution. They allow programs to make decisions, repeat actions, and control the sequence in which statements are executed. These structures are essential for writing flexible, efficient, and functional code.

Control structures are categorized into three main types:

1. **Sequential Control Structure**
2. **Selection Control Structure (Decision-Making)**
3. **Repetition Control Structure (Loops)**

---

## 1. Sequential Control Structure

This is the default mode of execution. Statements are executed one after another in the order in which they appear.

### Example:

```cpp
#include <iostream>
using namespace std;

int main() {
    cout << "Starting program..." << endl;
    int a = 5, b = 10;
    int sum = a + b;
    cout << "Sum: " << sum << endl;
    return 0;
}
```

---

## 2. Selection Control Structure

These structures allow the program to make decisions and execute a block of code among multiple options.

### 2.1. if Statement

Executes a block of code if a specified condition is true.

```cpp
int x = 10;
if (x > 5) {
    cout << "x is greater than 5" << endl;
}
```

### 2.2. if-else Statement

Executes one block if the condition is true, another block if it is false.

```cpp
int x = 3;
if (x > 5) {
    cout << "x is greater than 5" << endl;
} else {
    cout << "x is 5 or less" << endl;
}
```

### 2.3. else-if Ladder

Allows checking multiple conditions sequentially.

```cpp
int score = 85;
if (score >= 90) {
    cout << "Grade A" << endl;
} else if (score >= 80) {
    cout << "Grade B" << endl;
} else if (score >= 70) {
    cout << "Grade C" << endl;
} else {
    cout << "Grade F" << endl;
}
```

### 2.4. switch Statement

Useful when comparing a single variable against multiple constant values.

```cpp
int day = 3;
switch (day) {
    case 1:
        cout << "Monday" << endl;
        break;
    case 2:
        cout << "Tuesday" << endl;
        break;
    case 3:
        cout << "Wednesday" << endl;
        break;
    default:
        cout << "Other day" << endl;
        break;
}
```

---

## 3. Repetition Control Structure (Loops)

Loops are used to repeat a block of code multiple times under certain conditions.

### 3.1. for Loop

Used when the number of iterations is known. There are several ways to implement a for loop in C++:

1. Standard for loop

```cpp
for (int i = 1; i <= 5; i++) {
    cout << "Iteration " << i << endl;
}
```

2. for loop with custom step size

```cpp
for (int i = 0; i <= 10; i += 2) {
    cout << i << " ";
}
```

3. for loop in reverse order

```cpp
for (int i = 5; i > 0; i--) {
    cout << "Countdown: " << i << endl;
}
```

4. for loop with omitted initialization

```cpp
int i = 1;
for (; i <= 5; i++) {
    cout << i << endl;
}
```

5. for loop with omitted condition

```cpp
for (int i = 1;; i++) {
    if (i > 5) break;
    cout << i << endl;
}
```

6. for loop with omitted increment

```cpp
for (int i = 1; i <= 5;) {
    cout << i << endl;
    i++;
}
```

7. Infinite for loop (use with caution)

```cpp
for (;;) {
    cout << "This runs forever" << endl;
    break; // to prevent infinite loop in this example
}
```

8. Range-based for loop (C++11 and later)

Useful for iterating over elements in a container like arrays, vectors, or lists.

```cpp
#include <vector>
#include <iostream>
using namespace std;


vector<int> nums = {1, 2, 3, 4, 5};
for (int num : nums) {
    cout << num << " ";
}
```

9. Range-based for loop with references (to avoid copies)

```cpp
vector<int> nums = {1, 2, 3, 4, 5};
for (int& num : nums) {
    num *= 2;
}
```

10. Range-based for loop with const references

```cpp
const vector<string> names = {"Alice", "Bob", "Charlie"};
for (const string& name : names) {
    cout << name << endl;
}
```

### 3.2. while Loop

Used when the condition is checked before executing the loop body.

```cpp
int i = 1;
while (i <= 5) {
    cout << "Iteration " << i << endl;
    i++;
}
```

### 3.3. do-while Loop

Executes the loop body at least once before checking the condition.

```cpp
int i = 1;
do {
    cout << "Iteration " << i << endl;
    i++;
} while (i <= 5);
```

---

## Additional Flow Control Keywords

### break

Used to exit a loop or switch statement prematurely.

```cpp
for (int i = 0; i < 10; i++) {
    if (i == 5) break;
    cout << i << " ";
}
```

### continue

Skips the rest of the loop iteration and proceeds to the next.

```cpp
for (int i = 0; i < 10; i++) {
    if (i % 2 == 0) continue;
    cout << i << " ";
}
```

### return

Used to exit from a function.

```cpp
int square(int x) {
    return x * x;
}
```

---

## Conclusion

Understanding and mastering control structures is fundamental to programming in C++. They form the basis of logic, control flow, and efficiency in all types of applications.
