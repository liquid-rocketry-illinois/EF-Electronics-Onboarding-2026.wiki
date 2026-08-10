# Pointers

Pointers are a very fundamental part of the C/C++ language, and of computer operations as a whole. They are similar to normal variables, in that they represent some way to access a piece of information. Unlike a normal variable however, pointers don't actually store the information they represent themselves, rather the instructions on how to find the necessary information in your computer's memory.

## Computer Memory

Before discussing pointers, it is important to understand how your computer stores temporary data it is working on. Inside every computer is a subcomponent known as "memory". In a desktop computer/laptop, this subcomponent is more specifically called `RAM`. You have probably heard this term before, mostly in the context of how much `RAM` your computer has, and how increasing the available `RAM` can speed up your computer.

In essence, `RAM` is the scratch paper for your computer. If you are, for example, playing a video game, your computer would put things like the player location, enemy locations, what the player has in its inventory, etc. into `RAM`, that way it can access and update the information about the game. You could store all this information to the disk (permanent data storage), but even with the fastest storage technology available, the slowest ram is still several orders of magnitude faster, so putting temporary, in-use data in `RAM` instead speeds everything up tremendously.

When referring to the amount of `RAM` a computer has, it is typical to give the number in a unit of `bytes` or `gigabytes (GB)` (1 billion bytes). This number refers to how many storage locations are available in `RAM`, each of size 1 byte [^1]. These storage locations are indexed, starting from 0, and ordered sequentially. So the fifth storage location is index `4`, and so on.

This "index" is more commonly referred to as the "address" of that location, and by knowing the address of something, you can access its data. This is precisely what happens when you use a variable in your program.

For every variable, your computer allocates some number of storage spots to store the information for that variable. Whenever you want to read or write from the variable, your computer is actually just going to that address in `RAM` and getting/modifying the data there.

## The Pointer

A pointer is quite literally just a memory address. It stores the "instructions" to access some piece of data, or in other words its location in `RAM`. If you have a variable in your program, a pointer is just another variable that stores the memory location of the first.

In C (and C++), pointers are still typed, like normal variables. This is because the compiler still needs to know what kind of data a pointer is pointing to, because when you dereference (access the data at the memory pointed to) the pointer, you need to know what to do with the data.

Pointers are declared as follows:
``` C
int number = 5;
int* ptr = &number;
```

The first line is declaring an `int` variable `number`. Pointers don't just exist on their own, they need something to point to in order to be useful.

The next line actually declares the pointer itself. It is declared very similarly to a normal variable, except there is a `*` appended to the type [^2]. Next, the value of the pointer is set to `&number`. The `&` operator is called the "memory address" operator, in that it returns the memory address of the variable next to it.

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

Somewhat unintuitively, it will print `5, 6`, and the values of `a` and `b` are actually still what they are originally assigned as. This is because variables in C/C++ are passed by *value*, meaning a copy of the data is passed to a function as its parameters. `a` and `b` themselves are not passed to `swap`, rather the values of `a`, and `b` (so `5` and `6`) are passed.

The `swap` function does correctly swap the values of its parameters `i` and `j`, but `i` and `j` have no actual connection to `a` and `b`, so they remain unmodified.

What we want is to pass to the `swap` function some way to change the values of `a` and `b` themselves, so `swap` needs some way to refer to the original variables. This is where pointers come in.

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

This version does print `6, 5`. The `swap2` function takes in pointers to `a` and `b` instead, and by dereferencing the pointers inside the body of the function, it can modify `a` and `b` directly, and it successfully performs the swap.

## Real Use Cases

The example of a function that swaps the values of 2 variables is not really what pointers get used for. In reality, they are used for cases where you have a function that operates on the data of an outside variable.

For example, imagine we have a struct called `List`, that stores integers. If we want to add numbers to the list, we have to call the function `add`[^3]. However, `add` needs to be able to modify the list itself:

``` C
List l;
add(l, 5);
add(l, 6);
```

If `add` takes in a copy of `List l`, then `l` itself will not be modified when we call `add`. `add` will modify the copy of `l` that gets passed as a parameter, but the original will be left alone. 

Instead, `add` should be declared as taking a pointer to a list, that way it modifies the list we want:
``` C
List l;
add(&l, 5);
add(&l, 6);
```

### Memory Mapped IO Pointers

In a hardware context, pointers are also used to provide a way to interact with the hardware itself from software. Different parts of the hardware are mapped to specific memory addresses, and by using a pointer to read and write data from that memory location, you can directly affect the hardware. To learn more, see the relevant section in [Hardware Programming]()

### Arrays as pointers

Arrays in C don't actually exist, at least in the same way they exist in other programming languages. Take a basic array:
```C
int numbers[5] = {1, 2, 3, 4, 5};
```

This array here is declared as an array of 5 integers, with the values 1-5. If you look at how this array is laid out in your computers memory, the five integers are placed consecutively in memory:
![memory.png](/electronics/code-things/language/pointers/memory.png)

This array can also be represented as a pointer:
```C
int* array = numbers;
```

This is because, behind the scenes, C tracks arrays as pointers. To the compiler, there is no difference between `array` and `numbers`[^4]. You can even use the same indexing syntax with a pointer:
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

This example shows another important part of pointers: pointer arithmatic. Adding some constant integer to a pointer is a valid operation, and it returns the following value: `ptr + i = (address) + (sizeof(type) * i`, where `address` is the memory address represented by `ptr`, `sizeof(type)` is the size of the datatype the pointer points to, and `i` is the number you are adding to the pointer.

Additionally, whenever you want to pass an array as a parameter to a function, you are actually just passing the pointer that points to the first element in that array. From there, the function can access the elements of the array, and modify them. This means that arrays are actually passed by reference! [^5]

### Strings

Strings are another big use for pointers. In C, strings are often represented as an array of `char`:

```C
char str[] = "Hello World!";
```

Alternatively, you can also define a string with pointer syntax:
```C
const char* str = "Hello World!";
```

Now, we have decayed the char pointer directly to a pointer, and have skipped the array declaration. This shows another important part of pointers: `const` pointers. Take this code:
``` C
const int number = 5;
int* ptr = &number;
```

This code won't compile. If you remember, a pointer contains the type its pointing to. Here, we define `ptr` as a pointer to `int`, but we try to assign it to point to a variable of type `const int`. Since `ptr` is not declared as a `const int`, that means `*ptr = 5` would be valid, and would change the value of `number` even though `number` is declared as `const`!

These kinds of pointers are called *pointer to const*, because they point to some `const` value. This is different from a *const pointer*, however. A *const pointer* is like a normal `const` variable, where the pointer itself is `const`, but the thing it points to may not be `const`:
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

Back to the string example, the reason why we have to declare the string as `const char*` is because the characters themselves are stored inside a read-only section of memory. This is done for various optimization reasons, but regardless that means we are not able to modify the string itself.

### Dynamic Memory Allocation

Another major use for pointers is dynamic memory allocation. See the dedicated section on [Memory Management](#dynamic-memory).

## The Null Pointer

Sometimes, you want to declare a pointer variable, but you dont yet have something for it to point to. In this case, you need some extra value you can assign to it that indicates to both you and the computer that this isnt actually a valid pointer.

For this, we have the null pointer. By setting any pointer to point to `0`, you indicate that it isnt actually pointing to anything. This also means that if you try and dereference a null pointer, the computer will throw an error, and your program will crash:

``` C
int* ptr = NULL;
*ptr = 5; // This will crash the program!
```

Typically, we don't directly use the value `0` to create a null pointer, rather we use the `NULL` [macro](#preprocessor). This is because `0` is not *necessarily* the value of a null pointer on all systems, it is just the most common.

In C++, there actually exists a dedicated `nullptr` keyword for creating null pointers:

```C++
int* ptr = nullptr;
```

It is best practice to use `NULL` in C, and `nullptr` in C++ rather than assigning 0 directly.

Null pointers are very useful for if you are waiting for the pointer value from some other part of the code, or you are trying to detect exceptional behavior. For example, some functions will return a pointer to some datatype, but sometimes they will return a null pointer, and this indicates some kind of error occured and the function output is not actually valid.

# Memory Management

---
title: Memory Management
description: Static vs Dynamic memory allocation
published: false
date: 2025-12-14T21:30:08.234Z
tags: electronics, c++, c
editor: markdown
dateCreated: 2025-12-04T00:31:26.975Z
---

# Memory Management

C and C++ lack a the automatic memory management techniques of other languages like Java or Python, where you have a background garbage collector that cleans up any memory sections that you were using but let go of. This means that you have to be careful with some types of variables and making sure to let the computer know you are finished with their memory. Otherwise you will keep holding onto its memory until the program terminates, even though you're not using it. 

There are 2 types of ways variables are allocated to memory, and this comes down to the fact that sometimes the compiler knows ahead of time how much you need so it is able to allocate that for you on the runtime stack. Other times, the necessary amount of memory is not known until runtime, so you have to manage the memory yourself.

## Statically Allocated Memory

There are two regions in `RAM` where the memory for variables is allocated.

The first section is called the stack, or the runtime stack. If you know anything about data structures, this really is a literal stack structure in your computer's memory. This stack contains all the necessary information about the running program, including some types of variables, function calls, and several other important bits of information. The stack is the easiest place to allocate a variable, since the compiler will actually do it for you. However, that stack is quite limited in size, usually to a few megabytes at most. 

In most cases, you and the compiler know exactly how much memory you need for a variable at compile time. Whenever you declare an `int`, or a `float`, or most structs and classes, it is possible to directly calculate exactly how much memory these things take up. From there, the compiler can plan exactly how the stack will be laid out, and where everything will go.

## Dynamic/Heap Memory

The other memory section is called the heap. The heap is much larger than the stack; in fact it can grow as big as your computer has memory to spare. This is where any datatypes with unknown sizes are allocated, since to obtain memory from the heap you must ask the operating system for it and from there the OS will figure out where to fit your data in. The OS returns to you a pointer to where it has allocated your memory. The downside to this is that once you are finished with the memory, you must manually notify the OS so that it can be reclaimed and reused for other processes.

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

This program simply asks for the users name, then prints it out to the screen. However, the user could type in any number of characters for their name, so we first ask for how long the name so that we can create an appropriately sized buffer.

Fun fact: the variable `name` itself is actually stack allocated, in that a pointer type does have a known size (8 bytes on PC, 4 on MCU). However, the data its *pointing* to has an unknown size, hence why we need to allocate dynamic memory. 

In the end, we also need to make sure we call `free` on the pointer, so we can indicate to the OS that we are done with it and that memory can be reclaimed. If we forget to do this step, we will end up with a memory leak where the memory is still allocated, but nothing is using it and it can't be de-alloacted.

In reality, when your program exits the OS automatically de-allocated all memory associated with your program, so you dont have to worry about small cases like this. The bigger issue is when you need dynamic memory allocation in something like a loop. Say that I want the above example to run repeatedly, forever. I want to keep asking for the users name and printing it to the screen. But lets also say I forget the call to `free`. What happens as the loop goes on to infinity?

On each iteration, some memory is allocated to store the users name. However, after many many iterations, we have allocated space for lots of names but we have never freed the space from the previous name. The `name` pointer keeps getting overwritten with the new memory location on each `malloc`, but we don't actually properly clean up the old location. Eventually, we will have allocated the entire computer's worth of `RAM`, and the computer will likely crash. This is what is referred to by a "memory leak".

## C++ Dynamic Memory

Dynamic memory in C++ works mostly the same way as in C, but instead of calling `malloc` with the exact number of bytes you need, the compiler will figure it out for you.

For example, say I have this structure:

```C++
struct Structure {
    int i1;
    float f1;
    char c1;
};
```

Lets say that I want to allocate this in the heap. Instead of having to figure out the number of bytes in `Structure` and passing that as a call to `malloc`, C++ includes a few new keywords:

```C++
// Allocate
Structure* s = new Structure();

delete s;
```

The keywords `new` and `delete` replace `malloc` and `free`, and the pointers returned by each are effectively equivalent. The latter option is still available to be used in the event you are using a C library within a C++ program, but you must be careful to **never mix** allocations and deallocations (i.e. dont use `new` to allocate and `free` to de-allocate, vice versa). In practice this is very easy to avoid.

When working in C++ though, you should generally avoid using `malloc` and `free`, since these will not call constructors/destructors for objects. 


[^1]: It's a lot more complicated than "every address is 1 byte wide" but we'll stick with this for now

[^2]: There are a lot of disagreements on whether the `*` should be attached to the type or to the variable name (whether the star is left- or right-aligned). This is because in cases when you declare multiple variables on one line, if you want all of the variables to be pointers you need to put the star next to all of them. Otherwise the subsequent variables will be declared as non-pointers

[^3]: In C++, having these other functions that modify structs for us is not necessary, as structs and classes can have member functions. However, C does not have these features, hence why we have a struct that gets modified by some other function.

[^4]: In reality, there are some small differences. The primary one is the result of using the `sizeof` operator on the two symbols. `sizeof(array)` will return the size of a pointer; nothing related to the array itself. However, `sizeof(numbers)` will return the total bytes taken by the array, and so the length of the array can be calculated with `sizeof(numbers) / sizeof(int)`. Otherwise, there are no differences between `numbers` and `array`.

[^5]: In reality, arrays are still passed by value. But since the array is represented by the pointer to the first index, that *pointer* is passed by value. In practice, this does look like the array is passed by reference.
