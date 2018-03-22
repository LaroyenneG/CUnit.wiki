# How to install the library ?

## With the source files

## With the dynamic library
1. clone CUnit project.
2. compile with cmake ``$ cmake CMakeLists.txt``.
3. add the .a file in your project with the header source file.
4. add the following line at cmake file ``target_link_libraries(<project name> <library path>)``.