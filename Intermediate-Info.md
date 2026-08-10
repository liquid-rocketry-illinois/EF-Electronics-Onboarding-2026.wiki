# Pointers

Pointers are a very fundamental part of the C/C++ language, and of computer operations as a whole. They are similar to
normal variables, in that they represent some way to access a piece of information. Unlike a normal variable however,
pointers don't actually store the information they represent themselves, rather the instructions on how to find the
necessary information in your computer's memory.

## Computer Memory

Before discussing pointers, it is important to understand how your computer stores temporary data it is working on.
Inside every computer is a subcomponent known as "memory". In a desktop computer/laptop, this subcomponent is more
specifically called `RAM`. You have probably heard this term before, mostly in the context of how much `RAM` your
computer has, and how increasing the available `RAM` can speed up your computer.

In essence, `RAM` is the scratch paper for your computer. If you are, for example, playing a video game, your computer
would put things like the player location, enemy locations, what the player has in its inventory, etc. into `RAM`, that
way it can access and update the information about the game. You could store all this information to the disk (permanent
data storage), but even with the fastest storage technology available, the slowest ram is still several orders of
magnitude faster, so putting temporary, in-use data in `RAM` instead speeds everything up tremendously.

When referring to the amount of `RAM` a computer has, it is typical to give the number in a unit of `bytes` or
`gigabytes (GB)` (1 billion bytes). This number refers to how many storage locations are available in `RAM`, each of
size 1 byte. These storage locations are indexed, starting from 0, and ordered sequentially. So the fifth storage
location is index `4`, and so on.

This "index" is more commonly referred to as the "address" of that location, and by knowing the address of something,
you can access its data. This is precisely what happens when you use a variable in your program.

For every variable, your computer allocates some number of storage spots to store the information for that variable.
Whenever you want to read or write from the variable, your computer is actually just going to that address in `RAM` and
getting/modifying the data there.

## The Pointer

A pointer is quite literally just a memory address. It stores the "instructions" to access some piece of data, or in
other words its location in `RAM`. If you have a variable in your program, a pointer is just another variable that
stores the memory location of the first.

In C (and C++), pointers are still typed, like normal variables. This is because the compiler still needs to know what
kind of data a pointer is pointing to, because when you dereference (access the data at the memory pointed to) the
pointer, you need to know what to do with the data.

Pointers are declared as follows:

``` C
int number = 5;
int* ptr = &number;
```

The first line is declaring an `int` variable `number`. Pointers don't just exist on their own, they need something to
point to in order to be useful.

The next line actually declares the pointer itself. It is declared very similarly to a normal variable, except there is
a `*` appended to the type. Next, the value of the pointer is set to `&number`. The `&` operator is called the "memory
address" operator, in that it returns the memory address of the variable next to it.

We can then dereference and read/write the value of `number` by using another `*` with `ptr`:

``` C
*ptr = 6;
printf("%d, %d", *ptr, number);
```

This will output `6, 6`, since we changed the value of number itself.

### The `swap` function

As an example, consider this code:

``` C
void swap(int i, int j) {
    int temp = i;
    i = j;
    j = temp;
}

int main() {
    int a = 5;
    int b = 6;
    
    swap(a, b);
    
    printf("%d, %d", a, b);
}
```

What will this print out?

Somewhat unintuitively, it will print `5, 6`, and the values of `a` and `b` are actually still what they are originally
assigned as. This is because variables in C/C++ are passed by *value*, meaning a copy of the data is passed to a
function as its parameters. `a` and `b` themselves are not passed to `swap`, rather the values of `a`, and `b` (so `5`
and `6`) are passed.

The `swap` function does correctly swap the values of its parameters `i` and `j`, but `i` and `j` have no actual
connection to `a` and `b`, so they remain unmodified.

What we want is to pass to the `swap` function some way to change the values of `a` and `b` themselves, so `swap` needs
some way to refer to the original variables. This is where pointers come in.

Consider this new function:

``` C
void swap2(int* i, int* j) {
    int temp = *i;
    *i = *j;
    *j = temp;
}

int main() {
    int a = 5;
    int b = 6;
    
    swap(&a, &b);
    
    printf("%d, %d", a, b);
}
```

This version does print `6, 5`. The `swap2` function takes in pointers to `a` and `b` instead, and by dereferencing the
pointers inside the body of the function, it can modify `a` and `b` directly, and it successfully performs the swap.

## Real Use Cases

The example of a function that swaps the values of 2 variables is not really what pointers get used for. In reality,
they are used for cases where you have a function that operates on the data of an outside variable.

For example, imagine we have a struct called `List`, that stores integers. If we want to add numbers to the list, we
have to call the function `add`. However, `add` needs to be able to modify the list itself:

``` C
List l;
add(l, 5);
add(l, 6);
```

If `add` takes in a copy of `List l`, then `l` itself will not be modified when we call `add`. `add` will modify the
copy of `l` that gets passed as a parameter, but the original will be left alone.

Instead, `add` should be declared as taking a pointer to a list, that way it modifies the list we want:

``` C
List l;
add(&l, 5);
add(&l, 6);
```

### Memory Mapped IO Pointers

In a hardware context, pointers are also used to provide a way to interact with the hardware itself from software.
Different parts of the hardware are mapped to specific memory addresses, and by using a pointer to read and write data
from that memory location, you can directly affect the hardware. We will discuss this in the in-person workshops.

### Arrays as pointers

Arrays in C don't actually exist, at least in the same way they exist in other programming languages. Take a basic
array:

```C
int numbers[5] = {1, 2, 3, 4, 5};
```

This array here is declared as an array of 5 integers, with the values 1-5. If you look at how this array is laid out in
your computers memory, the five integers are placed consecutively in memory:

![array image](https://github.com/liquid-rocketry-illinois/Electronics-Onboarding-2026/blob/a904b11ae47216aa08ceb96ce1f9249b7e008908/wiki-images/memory.png?raw=true)

This array can also be represented as a pointer:

```C
int* array = numbers;
```

This is because, behind the scenes, C tracks arrays as pointers. To the compiler, there is no difference between `array`
and `numbers`. You can even use the same indexing syntax with a pointer:

``` C
// The following are all the same:
int first = array[0];
int first2 = numbers[0];
int first3 = *array;
int first4 = *numbers;

int last = array[4];
int last2 = numbers[4];
int last3 = *(array + 4);
int last4 = *(numbers + 4);
```

> [!NOTE]
> In reality, there are some small differences. The primary one is the result of using the `sizeof` operator on the two
> symbols. `sizeof(array)` will return the size of a pointer; nothing related to the array itself. However,
`sizeof(numbers)` will return the total bytes taken by the array, and so the length of the array can be calculated with
`sizeof(numbers) / sizeof(int)`. Otherwise, there are no differences between `numbers` and `array`.


This example shows another important part of pointers: pointer arithmetic. Adding some constant integer to a pointer is
a valid operation, and it returns the following value: `ptr + i = (address) + (sizeof(type) * i)`, where `address` is
the memory address represented by `ptr`, `sizeof(type)` is the size of the datatype the pointer points to, and `i` is
the number you are adding to the pointer.

Additionally, whenever you want to pass an array as a parameter to a function, you are actually just passing the pointer
that points to the first element in that array. From there, the function can access the elements of the array, and
modify them. This means that arrays are actually passed by reference!

> [!NOTE]
> In reality, arrays are still passed by value. But since the array is represented by the pointer to the first index,
> that *pointer* is passed by value. In practice, this does look like the array is passed by reference.

### Strings

Strings are another big use for pointers. In C, strings are often represented as an array of `char`:

```C
char str[] = "Hello World!";
```

Alternatively, you can also define a string with pointer syntax:

```C
const char* str = "Hello World!";
```

Now, we have decayed the char pointer directly to a pointer, and have skipped the array declaration. This shows another
important part of pointers: `const` pointers. Take this code:

``` C
const int number = 5;
int* ptr = &number;
```

This code won't compile. If you remember, a pointer contains the type its pointing to. Here, we define `ptr` as a
pointer to `int`, but we try to assign it to point to a variable of type `const int`. Since `ptr` is not declared as a
`const int`, that means `*ptr = 5` would be valid, and would change the value of `number` even though `number` is
declared as `const`!

These kinds of pointers are called *pointer to const*, because they point to some `const` value. This is different from
a *const pointer*, however. A *const pointer* is like a normal `const` variable, where the pointer itself is `const`,
but the thing it points to may not be `const`:

```C
int number2 = 5;
int number3 = 6;
int* const ptr = &number2;
*ptr = 4; // OK!
ptr = &number3; // Not OK!
```

We can see here, in order to declare a *const pointer*, we put the `const` keyword after the star.

We can also have *const pointer to const*:

```C
const int* const ptr2 = &number2;
*ptr2 = 1; // Not OK!
ptr2 = &number3; // Not OK!
```

Back to the string example, the reason why we have to declare the string as `const char*` is because the characters
themselves are stored inside a read-only section of memory. This is done for various optimization reasons, but
regardless that means we are not able to modify the string itself.

### Dynamic Memory Allocation

Another major use for pointers is dynamic memory allocation. See the dedicated section
on [Memory Management](#memory-management).

## The Null Pointer

Sometimes, you want to declare a pointer variable, but you dont yet have something for it to point to. In this case, you
need some extra value you can assign to it that indicates to both you and the computer that this isnt actually a valid
pointer.

For this, we have the null pointer. By setting any pointer to point to `0`, you indicate that it isnt actually pointing
to anything. This also means that if you try and dereference a null pointer, the computer will throw an error, and your
program will crash:

``` C
int* ptr = NULL;
*ptr = 5; // This will crash the program!
```

Typically, we don't directly use the value `0` to create a null pointer, rather we use the
`NULL` [macro](#preprocessor). This is because `0` is not *necessarily* the value of a null pointer on all systems, it
is just the most common.

In C++, there actually exists a dedicated `nullptr` keyword for creating null pointers:

```C++
int* ptr = nullptr;
```

It is best practice to use `NULL` in C, and `nullptr` in C++ rather than assigning 0 directly.

Null pointers are very useful for if you are waiting for the pointer value from some other part of the code, or you are
trying to detect exceptional behavior. For example, some functions will return a pointer to some datatype, but sometimes
they will return a null pointer, and this indicates some kind of error occured and the function output is not actually
valid.

# Memory Management

C and C++ lack a the automatic memory management techniques of other languages like Java or Python, where you have a
background garbage collector that cleans up any memory sections that you were using but let go of. This means that you
have to be careful with some types of variables and making sure to let the computer know you are finished with their
memory. Otherwise you will keep holding onto its memory until the program terminates, even though you're not using it.

There are 2 types of ways variables are allocated to memory, and this comes down to the fact that sometimes the compiler
knows ahead of time how much you need so it is able to allocate that for you on the runtime stack. Other times, the
necessary amount of memory is not known until runtime, so you have to manage the memory yourself.

## Statically Allocated Memory

There are two regions in `RAM` where the memory for variables is allocated.

The first section is called the stack, or the runtime stack. If you know anything about data structures, this really is
a literal stack structure in your computer's memory. This stack contains all the necessary information about the running
program, including some types of variables, function calls, and several other important bits of information. The stack
is the easiest place to allocate a variable, since the compiler will actually do it for you. However, that stack is
quite limited in size, usually to a few megabytes at most.

In most cases, you and the compiler know exactly how much memory you need for a variable at compile time. Whenever you
declare an `int`, or a `float`, or most structs and classes, it is possible to directly calculate exactly how much
memory these things take up. From there, the compiler can plan exactly how the stack will be laid out, and where
everything will go.

## Dynamic/Heap Memory

The other memory section is called the heap. The heap is much larger than the stack; in fact it can grow as big as your
computer has memory to spare. This is where any datatypes with unknown sizes are allocated, since to obtain memory from
the heap you must ask the operating system for it and from there the OS will figure out where to fit your data in. The
OS returns to you a pointer to where it has allocated your memory. The downside to this is that once you are finished
with the memory, you must manually notify the OS so that it can be reclaimed and reused for other processes.

Lets take an example:

```C

int main() {
    int num_chars = 0; // Stack allocated
    printf("Enter number of characters in name: ");
    scanf("%d", &num_chars);
    
    // Allocate the number of characters in name + 1 null terminator
    char* name = malloc(num_chars + 1); 
    
    printf("\nEnter name: ");
    scanf("%s", name);
    
    printf("Your name is: %s", name);
    
    // Return memory to OS
    free(name);
}

```

This program simply asks for the users name, then prints it out to the screen. However, the user could type in any
number of characters for their name, so we first ask for how long the name so that we can create an appropriately sized
buffer.

Fun fact: the variable `name` itself is actually stack allocated, in that a pointer type does have a known size (8 bytes
on PC, 4 on MCU). However, the data its *pointing* to has an unknown size, hence why we need to allocate dynamic memory.

In the end, we also need to make sure we call `free` on the pointer, so we can indicate to the OS that we are done with
it and that memory can be reclaimed. If we forget to do this step, we will end up with a memory leak where the memory is
still allocated, but nothing is using it and it can't be de-alloacted.

In reality, when your program exits the OS automatically de-allocated all memory associated with your program, so you
dont have to worry about small cases like this. The bigger issue is when you need dynamic memory allocation in something
like a loop. Say that I want the above example to run repeatedly, forever. I want to keep asking for the users name and
printing it to the screen. But lets also say I forget the call to `free`. What happens as the loop goes on to infinity?

On each iteration, some memory is allocated to store the users name. However, after many many iterations, we have
allocated space for lots of names but we have never freed the space from the previous name. The `name` pointer keeps
getting overwritten with the new memory location on each `malloc`, but we don't actually properly clean up the old
location. Eventually, we will have allocated the entire computer's worth of `RAM`, and the computer will likely crash.
This is what is referred to by a "memory leak".

## C++ Dynamic Memory

Dynamic memory in C++ works mostly the same way as in C, but instead of calling `malloc` with the exact number of bytes
you need, the compiler will figure it out for you.

For example, say I have this structure:

```C++
struct Structure {
    int i1;
    float f1;
    char c1;
};
```

Lets say that I want to allocate this in the heap. Instead of having to figure out the number of bytes in `Structure`
and passing that as a call to `malloc`, C++ includes a few new keywords:

```C++
// Allocate
Structure* s = new Structure();

delete s;
```

The keywords `new` and `delete` replace `malloc` and `free`, and the pointers returned by each are effectively
equivalent. The latter option is still available to be used in the event you are using a C library within a C++ program,
but you must be careful to **never mix** allocations and deallocations (i.e. dont use `new` to allocate and `free` to
de-allocate, vice versa). In practice this is very easy to avoid.

When working in C++ though, you should generally avoid using `malloc` and `free`, since these will not call
constructors/destructors for objects.

# Preprocessor

Every now and then, it may be necessary to communicate some extra information to the compiler about your code. Perhaps
you are wanting to be able to use some external code, or maybe you want to test for certain conditions to determine what
sections need to be included, or maybe you want to be able to control what kinds of errors and warnings your compiler
messages about.

These kinds of things are available through what are called "preprocessor directives". These are one of the first things
evaluated during the compilation process, and they are simple modifications directly to the text of your code.

All of these directives start with a `#`, and indicate some kind of extra information to the compiler

## Include

The most common and recognizable of the directives is `#include`. You will see this in even the most simple of hello
world programs, since this is how you import in parts of the standard library such as `printf` (or `std::cout` in
C++).

The `#include` directive takes a single argument: the name or path to a file, wrapped in either double quotes or angle
brackets. This file is typically a [header file](#header-files), but it can technically be any file on your computer. In
order for the compiler to find the file you are referencing, it must be in the compilers *include path*, which you can
learn more about in the [Compilation Process](https://example.com). The difference between the quoted and angle
bracketed syntax is not supremely important, but it is discussed in the Compilation Process.

Whenever the compiler encounters the `#include` directive, it simply copies the contents of the file at the location of
the directive. It is a direct copy; no changes are made to the version inserted into your code whatsoever.

This is typically used in the context of header files, as including a header file like this copies in forward
declarations for functions, making them available for you to use.

However, this isn't limited to strictly headers, though. You could also, for example, import a list of numbers into your
code. Take file `numbers.txt`:

```
1, 2, 3, 4, 5, 6, 7, 8
```

In our code, we could write:

``` C
int numbers[] = {
#include "numbers.txt"
};
```

and this would be completely valid.

## `#define` and macros

The `#define` directive is a little more complicated than the previous. It allows you to define a symbol (a variable
name) that whenever the compiler encounters the symbol, it text replaces it with what the symbol is
defined as.

For example, if I am using the number pi in my project in many places I don't necessarily want to have to type out
`3.141592.....` every time I want to use it. However, storing pi in memory at runtime is a waste of memory. Instead, I
could define pi as a macro:

```C
#define PI 3.1415926f
```

Then, in my code, I can reference pi whenever I want:

```C
float circumfrence = 2 * PI;
```

When the compiler sees the above line, it recognizes that `PI` is a defined macro, and it performs a text replace with
the value of the macro. This has the bonus of saving the teeny bit of memory of storing pi in a runtime variable, since
now the value is baked in to the code itself. In fact, this is how the actual C math library provides pi to you!

Alternatively, macros can also take parameters like functions. For example, if I have to print sets of 2 integers to
the screen at a time, but I don't want to type `printf` a bunch, I could define a custom symbol that does it for me:

```C
#define INT_PRINTF(a, b) printf("%d, %d", a, b)
```

Then, whenever I use this macro in my code, I can provide it with two integers and those will get filled in for `a` and
`b`. It is important to note though that the replacement happens at *compile time*, so there is no actual
`INT_PRINTF` function that you can reference anywhere. It exists purely as a convenience for you to use as a shorthand.

Macros can also be defined from the compiler command line (
see [compiler syntax](https://example.com). This is very useful for turning program features on or off, and is used
frequently in many scenarios, like below.

## `#if`, `#ifdef`

Another common use for macros is for *conditional compilation*. Take the case when you are making a program designed to
work on both Windows and Linux. There may be some code in your program that is platform dependent; i.e. some section of
code depends on APIs that differ between the two operating systems (an example might include graphics, or networking,
etc.).

You dont want to have to keep two different versions of your code around for the different systems, especially if the
problematic section is only a few lines.

By using `#if` and `#ifdef`, you can detect if a macro is present, then only compile specific sections.

For example, Windows will automatically define the `_WIN32` macro in all files, and Linux compilers will automatically
define the `__linux__` macro.

So, if I had some platform-dependent code, I could write something like this:

```C
<some code here>

#ifdef _WIN32
<windows code here>
#endif

#ifdef __linux__
<linux code here>
#endif

<some code here>
```

You can see each section of platform code is wrapped in an `ifdef/endif` pair, and these sections are only activated if
the corresponding macro has been defined. You can check for specific values of a macro, and do other, fancier boolean
statements, but this simple definition-checking is very common.

There are a lot more variants of conditional macros which all accomplish similar things, but at the end of the day
they all boil down to either enabling or disabling some section of code. You can even stick other directives like
includes or defines inside these blocks too, so you could conditionally include a header, or define a macro differently
depending on some external variables.

Another place conditionals are used like this is something like microcontroller libraries, like the STM32 HAL. The HAL
is designed to be usable on many, if not all of STs microcontrollers, and so they need a way to detect what MCU you're
compiling for and enable specific sections of code that pertain to that MCU.

If you look at the sources and headers for the HAL, you will see a lot of this kind of macro usage.

## Other directives

There are many other directives available for use, but they are not nearly as relevant or well-used as the ones above.

For example, the `#pragma once` directive can act as an alternative
to [header guards](#header-guards), and `#warning` and `#error`
can be used to intentionally emit a warning or error at a specific line of code, with a specific message.

# Header Files

Header files are the primary method for including external library code into your own project. As mentioned in the
[preprocessor section](#preprocessor), the `#include` directive copies the target file into your own source file, one to
one.

The main objective is to provide an easy mechanism for making forward-declarations for external functions available to
your own code. For example, it would be hard to know what the exact function signature for `printf` is between various
macros potentially changing its definition, and the reliance on lots of other compiler/library implementation details.
So instead of having to type out a forward declaration, the `stdio.h` header can be included, which contains the
correct `printf` signature.

A simplified example of this looks as follows:

``` C
#include <stdio.h>

int main() {
    int a = 5;
    myfunction(a);
    return 0;
}

void myfunction(int i) {
    printf("%d", i);
}
```

This code will fail to compile. The compiler reads the source code from top to bottom, and when it arrives at line 5,
`myfunction` has not yet been declared, so it will throw a compile error. To fix this, we would need to insert a forward
declaration for `myfunction` before main:

```C
void myfunction(int i);
```

This forward declaration notifies the compiler that somewhere in the code exists a function named `myfunction` that
takes a single `int` parameter and returns `void` (the actual call to the function is then resolved during
the [linking process]()). Then, when the compiler reaches line 5, it is aware of the `myfunction` function, and so it
can compile the code correctly.

In the case of something like `printf`, the forward declaration is in the `stdio.h` header, and the actual
implementation of `printf` is somewhere among the pre-compiled C standard library that gets linked into the program.

## So whats the difference from a source file?

In contrast to header files, source files contain the actual *implementation* for a function. One way you can think
about it is that source files contain your code, and header files are a convenience feature for letting other source
files know what functions you have, so they can use them too.

This makes the most sense with a concrete example. Take the code for
LRI's [Rocket Control Interface](https://github.com/liquid-rocketry-illinois/LRI-RCI-CPP). Under the `src` folder, you
can see a collection of `.cpp` files containing the actual C++ implementation. Under the `include` folder, you can see a
matching header file for every source file. These headers are how the functions contained in the C++ files are exposed
to the rest of the program. This is not the only way to organize your code, but it is one way that clearly links
function forward declarations to where their implementations are.

You may notice that in some cases, not everything from a source file is present in the header file. This is another way
headers are useful; they allow you to selectively choose what you actually want to have available to the rest of the
program.

## Header Guards

Consider a project with three files:

`header1.h`:

```C
... some very useful stuff ...
```

`header2.h`:

```C
#include "header1.h"

... some very useful stuff that depends on the content of header1.h ...
```

`main.c`:

```C

#include "header1.h"
#include "header2.h"

int main() {
    ... some very awesome code that uses 
    stuff from both header1 and header2...

    return 0;
}
```

Here we have a piece of code that relies on the contents of both `header1.h` and `header2.h`. However, note that
`header2.h` also includes `header1.h`. If you recall from the section
on [preprocessor directives](#preprocessor), the `#include` directive directly copies and pastes the contents of one
file at the location of the directive. The compiler will first hit line 1, where it will see that it needs to include
the contents of `header1` at that location.

However, the interesting behavior is when we go to include `header2`. The compiler will paste in the contents for
`header2`, but it will see that `header2` has its own includes, namely `header1`. So, it will for a second time copy in
the contents of `header1`. While this won't break anything since `header1` just contains some forward declarations which
*can* be repeated, it is wasteful and ends up double copying code. While this may not be an issue for small, lightweight
headers, this becomes a problem if `header1` includes a bunch of other headers, which may also include other headers,
and so on and so forth until you have several thousand lines that get duplicated. Not to mention the headers included by
`header1` may also end up getting duplicated within each inclusion of `header1`, so you can end up with code repeated
many times where it is completely unnecessary.

To counteract this, we use _header guards_ to prevent a header file from being re-copied if it has already been included
before. Header guards are actually very simple, and use some preprocessor directives we are already familiar with. Take
these alternate versions of `header1` and `header2`:

`header1.h`:

```C
#ifndef HEADER1_H
#define HEADER1_H

... some very useful stuff ...

#endif
```

`header2.h`:

```C
#ifndef HEADER2_H
#define HEADER2_H

... some very useful stuff ...

#endif
```

Now, the first time the compiler pastes `header1` into `main.c`, it sees that the macro `HEADER1_H` has not already been
defined, so it is free to include the rest of the contents. It also now defines `HEADER1_H`. The next time around when
`header1` is included via `header2`, the compiler sees that `HEADER1_H` has already been defined, and so the entire body
of the `ifndef` at the top of `header1` can be completely omitted, thus stopping any code from getting duplicated. Those
3 lines together are what are known as a header guard. All header files in your project should utilize header
guards.

> [!NOTE]
> You may also see some people compact their header guard to a single line: `#pragma once`. This is very nice and
> convenient, however it is not actually standard C/C++ and appears nowhere in the standards for the languages. As such,
> it is technically a compiler-specific feature, and not something that needs to be universally supported (although you
> will find this feature in all major compilers including MSVC, GCC, and clang). As such, we in LRI will not use this
> syntax, since we aim to produce standards-compliant code.

## Appropriate Uses of Headers

The most common mistake to make with header files is putting function definitions in a header, like so (include guards
omitted for brevity):

`header.h`:

```C
#include <stdio.h>

void myfunction(int i) {
    printf("number: %d", i);
}
```

This is **very bad!!** Recall that the intention of header files is that they are included in *multiple* files to
provide convenient *forward declarations* for functions and variables. If you write a full definition for a function in
a header, then include this header in 2 different source files, you will get errors when compiling the program that
there are 2 functions with the same name. This class of errors are known as linkage errors, since they occur during
the [linking process]().

This happens for a very simple reason: remember that headers are simply copied into the sources files in which they are
included. So in the situation above, you will end up with 2 source files which both contain a full implementation for
`myfunction`. The compiler (technically the linker) sees that there are two functions with the exact same name, and
throws an error. If a lead sees implementation in a header, we will ask you to fix it!

### Inline Functions

If you don't know what an inline function is, feel free to ignore this section.

Inlining a function is a way of telling the compiler that instead of emitting a function call when it encounters one in
the code, it should put the implementation for a function in its place. This is handy for small functions that are just
a simple getter or setter. Being able to use the body of the function directly without the stack setup/teardown
overhead can offer some speed bonuses.

However, some programmers are tempted to declare all their functions inline, that way they can put function definitions
into header files. This is standards-compliant, but it is bad practice and inlining so many functions can have negative
impacts on binary size, especially if the inlined function is large and used frequently.

Generally, you should avoid the inline keyword, since in most cases the compiler will inline things behind the scenes
anyway if it determines it is worthwhile.

### Constants

One thing that is good to put in a header file are compile-time constants. These are constants that get replaced into
the actual text of your program and not embedded into the runtime application, so there are no linkage errors to worry
about!

One example of an acceptable constant to place in a header file is anything declared with `#define`, since all of these
constants/macros get replaced at compile time. That means having `#define MYVAR 5` in two places won't create linkage
errors, since macros are local to the [translation unit]().

C++ introduces another class of compile-time constants that are acceptable in headers: [constexpr]() variables. Click
the link to learn more.

One type of constant that you cannot place in a header is anything declared as regular `const`. This is because `const`
variables are still present at runtime, thus are still suceptible to linkage errors.

### Some Exceptions

Like all things C/C++, there are a few exceptions to the above rule of no-definitions-in-headers, but these you should
still not rely on.

The first, as mentioned above, is that inlined functions can be in headers without causing issues. Generally speaking
though, it is best to avoid inlining.

Finally, the last major exception is class members. For whatever reason, class member functions defined in the class
definition itself (i.e. within the `class {}` section) are also OK to include in the header.

Even with these exceptions, it is still best to avoid relying on them. For simplicity and readability sake, put
your definitions in source files, and don't even bother worrying about whether putting a definition in a header will
cause problems.

However, as is tradition in C++, there is an exception to this exception, which is [templates](). Unlike regular
functions, the actual definition for a template (also called a specialization) is generated and tracked by the compiler,
so it will ensure there is only one definition for you. As part of this, it is required that the templated definition
is available to all source files, so template definitions *must* be placed in headers.

## Issues with header files

Unfortunately, header files are not a perfect system. Headers were introduces back in the 80s with the initial version
of C and have not been updated since in order to maintain backwards compatability, so the header system is quite
dated. There have been a few attempts to introduce a more modern imports system like in Java or Python (namely C++20
modules), but support for them has been overwhelmingly lackluster.

The main problem with headers is that you have to keep track of definitions in multiple places, and if a single header
file changes you now have to recompile all sources that depend on it even if they dont depend on the exact change
within.

