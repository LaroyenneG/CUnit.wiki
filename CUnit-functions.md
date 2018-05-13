# Assert functions

## Assert equals functions

```C
void ASSERT_TRUE(bool b);

void ASSERT_FALSE(bool b);

void ASSERT_EQUALS_INTEGER(long long e, long long a);

void ASSERT_EQUALS_POINTER(void* e, void* a);

void ASSERT_EQUALS(void* e1,void* e2, bool(*pFunction)(void *, void *));

void ASSERT_EQUALS_STRING(const char* e, const char* a);

void ASSERT_NULL(void* p);

void ASSERT_EQUALS_REAL(long double e, long double a);
```

## Assert not equals fucntions
```C
void ASSERT_NOT_EQUALS_INTEGER(long long e, long long a);

void ASSERT_NOT_EQUALS(void* e1, void* e2, bool(*pFunction)(void *, void *));

void ASSERT_NOT_EQUALS_POINTER(void* e, void* a);

void ASSERT_NOT_EQUALS_REAL(long double e, long double a);

void ASSERT_NOT_NULL(void* p);

void ASSERT_NOT_EQUALS_STRING(const char* e, const char* a);
```

# Usage functions

```C
void ASSERT_FAIL(); //triggers test failure

void CUNIT_ADD_TEST_FUNCTION(void* func, const char* name);

void CUNIT_RUN(); //run all tests

```