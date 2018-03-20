
***

```c
#include "cunit.h"


void test1() {

    ASSERT_EQUALS_REAL(0.5660, 0.5660);

    ASSERT_NOT_EQUALS_REAL(0.56600100, 0.56610200);
}


void test2() {

    ASSERT_EQUALS_INTEGER(1593666, 1593666);
    
    ASSERT_NOT_EQUALS_STRING("toto", "tutu");

    ASSERT_EQUALS_STRING("titi", "titi");
}


void test3() {

    ASSERT_FALSE(true);
}


int main(void) {

    CUNIT_ADD_TEST_FUNCTION(&test1, "My test 1");

    CUNIT_ADD_TEST_FUNCTION(&test2, "My test 2");

    CUNIT_ADD_TEST_FUNCTION(&test3, "My test 3");


    CUNIT_RUN();


    return 0;
}
```

# Execution result

## stdout file
```txt

[TEST N°1 My test 1 : success]
[TEST N°2 My test 2 : success]
[TEST N°3 My test 3 : failed]

CUnit result :
                                3 tests done
                                1 tests failed
                                2 tests passed
```
## stderr file
```txt
Assertion Failure
        Exepected       : false
        Actual          : true
at /home/toto/main.c:32
```




***

