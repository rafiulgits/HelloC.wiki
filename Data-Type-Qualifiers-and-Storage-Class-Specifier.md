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
Local variables are initialize with garbage value.
#### `Global variable`
Variable those are available for any block of the code file. Generally global variable are defined at top most section of the code file. But it can be define any where else in code file. Global variables are initialize with 0(integer) or NULL(characters)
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
 * `A declaretion declare the name and the type of an object`
 * `A definition cause the storage to be allocated for the object` 
`object may have many declaration but there can be only one definition.`
#### `extern` 
The principal of `extern` is to specify that an object is declared with external linkage elsewhere in the program. Variable may be defined letter in the same code file (globally) or any other file of the program (Project files).

##### `illigle or garbage:`
```c
#include <stdio.h>

int main()
{
    char s[];
    puts(s);
    return 0;
}
char s[] = "Hello";
```
##### `correct:`
```c
#include <stdio.h>

int main()
{
    extern char s[];
    puts(s);
    return 0;
}
char s[] = "Hello";
```
##### `extern` checking sequence `current file -> other files of ame project`

#### `static`
##### `static variables are initial with zero`
Variables declared with `static` are the parmanent variable of their block or file. General local variables are predefined as `auto` which indicate that the variable will create and release in a block each time the block called and act like a fresh declared value.

When a `local` variable assigned with `static` keyword the variable parmently declared for this local block and each time it can remember its previous value. 
```c
```
Each time `x` initialize with a same garbage value and

