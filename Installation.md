# How to install the library ?

## With the source files
1. clone or download CUnit project.
2. copy `cunit.c` and `cunit.h` files in your project.

## With the dynamic library
1. clone or download CUnit project.
2. compile with cmake ``$ cmake CMakeLists.txt``.
3. add the .a file in your project with the header source file.
4. if you use cmake to compile your project, you can add the following line at cmake file ``target_link_libraries(<project name> <library path>)``.