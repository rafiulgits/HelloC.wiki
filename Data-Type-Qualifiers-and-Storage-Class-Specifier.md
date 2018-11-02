### Topic
 * Variable Scope
   * Local
   * Global
 * Type Qualifiers
   * `const`
   * `volatile`
 * Storage Class
   * `extern`
   * `auto`
   * `static`
   * `register`
 
*** 
### Variable Scope

#### `Local variable`
Variable that hasn't any reference outside of the block. Local variable can override the same variable name in locally.
#### `Global variable`
Variable those are available for any block of the code file. Generally global variable are defined at top most section of the code file. But it can be define any where else in code file.
```c
#include <stdio.h>

/*
    global declaration area
*/
char x[] = "global"; // define a global variable

void func(); // function prototypes

int main()
{
    puts(x); // access the global 'x'

    char x[] = "main function"; // override 'x' with new declaration
    puts(x); // override the 'x' as main function local

    func(); // function call

    return 0;
}

void func()
{
    puts(x); // access the global 'x'

    char x[] = "function"; // override 'x' with new declaration
    puts(x);

    label:{
        // new label block
        char x[] = "label"; // override 'x' again
        puts(x);
    }

    puts(x);
}
/*
    output:
    -------
    global
    main function
    global
    function
    label
    function
*/

```

***
### Type Qualifier
#### `const` generally declare for global variable; this state that this variable can't be changed by program or program code. 

```c
const int month = 30;
```
#### `volatile` keyword assign for indicate that a variable can change by the system. A `const` variable also assign with `volatile`. 

```c
const volatile int port = 1202; // constant port address that can be changed by the system
```
***
### Storage Class Specifier
#### `extern`