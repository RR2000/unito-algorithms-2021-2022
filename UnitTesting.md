# Unit Testing

Automated tests are software "objects" written with the goal of
checking that a portion of an application is correct (according to some
correctness criterion defined in the test itself). When the tested objects
are "small" and self-contained, they are called "units" and their automated
testing is called "unit testing". What a unit is is not precisely defined:
in some contexts it can be a class, in others a small module,
more often single methods, etc.

Automated tests usually prepare an input, call the unit and
check that the output (or any side effect) is correct. The check
is done through assertions that state the expected result;
when these assertions fail, the test is stopped and an appropriate
error message is returned.

The advantages of unit testing are many:

- *debugging*: independent testing of small units of
  code makes it possible to isolate the portion of code containing the bug,
  thus making the problem easier to solve;

- *code quality*: having a test suite that automatically checks the
  correctness of the units gives the peace of mind needed for the code to be
  maintained and cleaned up as often as it should. Suppose for example we have
  a badly written but critical function (for example, a problem in it could
  cause thousands of euros of damage). We know that the function is correct (it
  has always worked perfectly), but it is long, badly written, and contains many
  parts that would be better abstracted so that they can be reused by the
  rest of the application. Without a reliable test suite, the changes needed
  to fix the situation will hardly be made. Having a test
  suite does not necessarily guarantee that no bugs are introduced, but it
  drastically reduces the probability.

  Moreover, writing tests is easier when units are small and well
  focused, and this encourages a better programming style;

- *documentation*: unit tests also provide a (limited) source
  of documentation for the code. They show how the units are meant to
  be used and what the expected relationship between input and output is.

For unit tests to be effective, they must have the
following properties:

- tests must be focused: a unit test must test a single use
  case of a single unit. A test that considers several units or several
  use cases is less useful, because any problem is harder to
  trace back to a small portion of code.

  Examples of correctly focused tests:
    - test of a sort method on an empty array
    - test of a sort method on a given array
    - test of a sort method on an array with all equal elements

  Examples of tests that are not correctly focused:
    - test of a sort method
    - test of how several methods work at the same time

  A poorly focused test can usually be recognised because it contains several assertions.
  Before writing a unit test containing several assertions, it is good to
  check whether it is appropriate to proceed in this direction.

- tests must be independent: the order in which tests are run must not
  affect their result. JUnit enforces this property by reloading
  the whole class in memory before running each test method and by running
  the tests in random order.

  Test independence is important because otherwise a bug could
  be hidden by the run of a previous test. Moreover, debugging
  problems becomes harder because the whole context has to be taken
  into account.

- tests must not require human intervention: tests must be automatic,
  they must not require a human being to inspect the value of a variable
  or what is printed on screen. A passing test must not produce any
  output worth attention, a failed test must allow you to quickly find
  the portion of code to examine.

  Therefore, do not write anything to the console during a test.

Note that writing unit tests is different from writing a
test program for your software. Unit tests are meant to be run
automatically and not to require the user's attention.

## Unit testing in Java

The most used unit testing library in Java is JUnit.

The most recent version of JUnit is JUnit 5. For simplicity, for
this lab we suggest using the previous version, JUnit 4.

In the following, we will refer to JUnit 4.

A test in JUnit
is a method marked with the ```@Test``` annotation. These methods can use
a number of functions provided by the library to check
the correctness of the program. For example:

```Java
import org.junit.Test;
import static org.junit.Assert.assertArrayEquals;

public class TestSorting {
  @Test
  public void testSortEmptyArray() {
    MySortingAlgorithm sorter = new MySortingAlgorithm();
    int[] a = {};
    assertArrayEquals( new int[]{}, sorter.sort(a) );
  }

  @Test
  public void testSortNullArray() {
    MySortingAlgorithm sorter = new MySortingAlgorithm();
    int[] a = null;
    assertArrayEquals( null, sorter.sort(a) );
  }
}
```

JUnit will run the tests in random order, reloading the class
before each single test. In this case the latter operation does not
affect the result. Things would have been different, however, if the test class
had stored data in some instance (or class) variable.

### Compiling and running

You can find the JUnit libraries (junit and hamcrest-core) in the folder `Resources/Java/JUnit`
of this repository. Alternatively, you can download them from the JUnit 4 website (https://junit.org/junit4/),
where you can also find other interesting information.

To compile and run the test classes, you need to add
the JUnit libraries to the Java classpath.

Example (unix):

```csh
setenv CLASSPATH /usr/NFS/Linux/labalgoritmi/lib/junit-4.12.jar:/usr/NFS/Linux/labalgoritmi/lib/hamcrest-core-1.3.jar:.
```

To run the tests you can use the JUnitCore class provided by the
JUnit library. Assuming that the CLASSPATH has been set correctly,
it is enough to run the following command:

```csh
java org.junit.runner.JUnitCore <name of the class to run>
```

Where <name of the class to run> is the class containing the tests. The name must
include the path (i.e., the package) of the class itself.

## Unit testing in C

Unfortunately, in C there is no library that can be called
"standard", and using such libraries usually requires installing additional
software. Given these difficulties, it is allowed to use an ad-hoc program to
run the tests, as long as the test functions are written paying
attention to the points listed above. Those who want to use a library are
free to do so, but it will be their responsibility to install and use
the library correctly. A possible library (which, however, is not
a standard) is Unity. For your convenience, you can find Unity in the folder
`Resources/C/Unity` of this repository. Using Unity in this
lab is optional anyway.

Example of a test program in C:

```C
#include <assert.h>
#include <stdlib.h>
#include "my_sorter.h"

void test_sort_empty_array() {
  int a[] = {};
  assert( a == my_sorter(a, 0) );
}

void test_sort_null_array() {
  int* a = NULL;
  assert( NULL == my_sorter(a, 0) );
}

...

int main(int argc, char** argv) {
  test_sort_empty_array();
  test_sort_null_array();
  ...
}

```

Note that the ```assert``` function used in the example was not designed to
do unit testing in C and provides only very limited features for
it. Given the constraints and problems explained above, an implementation along
the lines shown will nevertheless be considered fully acceptable.
