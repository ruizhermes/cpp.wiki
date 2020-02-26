## Installing google test in Ubuntu 16.04

To install perform the following commands in the terminal:
```
sudo apt-get install libgtest-dev
sudo apt-get install cmake
cd /usr/src/gtest
sudo cmake CMakeLists.txt
sudo make
sudo cp *.a /usr/lib
```

## Verifying that **gtest** was installed

```c++
#include <iostream>
#include <gtest/gtest.h>

using namespace std;

int main (int argc, char **argv)
{
    testing::InitGoogleTest(&argc, argv);
    return RUN_ALL_TESTS();
}
```

compile and execute the following in the command line:

```
g++ Test.cpp -lgtest -lgtest_main -pthread
./a.out
```

If not errors, the following output should be displayed:

```
[==========] Running 0 tests from 0 test cases.
[==========] 0 tests from 0 test cases ran. (0 ms total)
[  PASSED  ] 0 tests.
```

### Example 1 

```c++
#include <iostream>
#include <gtest/gtest.h>

using namespace std;


TEST(TestName, Subtest_1){
    ASSERT_FALSE(1 == 2);
}

int main (int argc, char **argv)
{
    testing::InitGoogleTest(&argc, argv);
    return RUN_ALL_TESTS();
}
```

running example 1 above with following commands

```
g++ Test.cpp -lgtest -lgtest_main -pthread
./a.out
```
should give the following results with not errors

```
[==========] Running 1 test from 1 test case.
[----------] Global test environment set-up.
[----------] 1 test from TestName
[ RUN      ] TestName.Subtest_1
[       OK ] TestName.Subtest_1 (0 ms)
[----------] 1 test from TestName (0 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test case ran. (0 ms total)
[  PASSED  ] 1 test.
```

### Example 2

```c++
#include <iostream>
#include <gtest/gtest.h>

using namespace std;


TEST(TestName, Subtest_1){
    ASSERT_FALSE(1 == 2);
}

TEST(TestName, Subtest_2){
    ASSERT_TRUE(1 == 2);
}

int main (int argc, char **argv)
{
    testing::InitGoogleTest(&argc, argv);
    return RUN_ALL_TESTS();
}
```

Executing **example 2** should give a failure on the second test (Subtest_2) as noted with the following output of the test

```
[==========] Running 2 tests from 1 test case.
[----------] Global test environment set-up.
[----------] 2 tests from TestName
[ RUN      ] TestName.Subtest_1
[       OK ] TestName.Subtest_1 (0 ms)
[ RUN      ] TestName.Subtest_2
/home/hermes/sandbox/cpp_scratch/gtest_scratch/sqrt_test.cpp:16: Failure
Value of: 1 == 2
  Actual: false
Expected: true
[  FAILED  ] TestName.Subtest_2 (0 ms)
[----------] 2 tests from TestName (0 ms total)

[----------] Global test environment tear-down
[==========] 2 tests from 1 test case ran. (1 ms total)
[  PASSED  ] 1 test.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] TestName.Subtest_2

```

### Example 3

```c++
#include <iostream>
#include <gtest/gtest.h>

using namespace std;


TEST(TestName, Subtest_1){
    ASSERT_FALSE(1 == 2);
}

TEST(TestName2, Subtest_1){
    ASSERT_TRUE(1 == 2);
}

int main (int argc, char **argv)
{
    testing::InitGoogleTest(&argc, argv);
    return RUN_ALL_TESTS();
}
```

After running the above test we get the following:

```
[==========] Running 2 tests from 2 test cases.
[----------] Global test environment set-up.
[----------] 1 test from TestName
[ RUN      ] TestName.Subtest_1
[       OK ] TestName.Subtest_1 (0 ms)
[----------] 1 test from TestName (0 ms total)

[----------] 1 test from TestName2
[ RUN      ] TestName2.Subtest_1
/home/hermes/sandbox/cpp_scratch/gtest_scratch/sqrt_test.cpp:16: Failure
Value of: 1 == 2
  Actual: false
Expected: true
[  FAILED  ] TestName2.Subtest_1 (0 ms)
[----------] 1 test from TestName2 (0 ms total)

[----------] Global test environment tear-down
[==========] 2 tests from 2 test cases ran. (0 ms total)
[  PASSED  ] 1 test.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] TestName2.Subtest_1
```