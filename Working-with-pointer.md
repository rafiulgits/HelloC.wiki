##### What is pointer?
A pointer is a memory address(virtual) which is actually a integer that carry the location.
##### What is location?
Let define an integer variable in c `int a = 10;`. After defining a variable program will stored this variable in memory
and remember the memory address so that whenever program need this variable 'a' program can access the value of this variable by looking on this memory address. This address is the location of the variable in the memory. This location is a integer number which indicate location. To access this location of the variable use '&' sign before the variable name.
```c
    printf("%d\n", a); // return  the value of a 
    printf("%d\n", &a); // return the address of a
```
What will happen when a variable doesn't initialized with a value? Then the return value of the variable will be a garbage 
value if it is a local variable, if the variable declared as global then initially C assign 0. But the location is created after declare a variable.

Remember when C program take input from user from console it use a function scanf(...) and for output on console use printf(...)
```c
    int x;
    scanf("%d", &x);
    printf("%d", x);
```
why scanf use '&' sign before the variable name?
This indicate that take the value and store it in `&x` location.

***
