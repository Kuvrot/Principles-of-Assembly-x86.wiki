# Assembly Language Principles

## Preface
Since the beginning of computing, assembly language has been necessary to communicate with the computer. We could define it as a human-readable version of machine code. Many consider assembly language to be very old and obsolete, but that's not the case. Having knowledge in assembly language is still necessary, whether for reverse engineering or optimizing projects. And many microprocessors still use assembly language programming today.

This document is aimed at developers who want to understand more deeply how a computer or a Central Processing Unit (CPU) works. The goal of the book is to help the reader overcome any fear that assembly language might cause, as having knowledge in assembly language can be considered fundamental to being a good programmer.

The document arises from the limited amount of resources available for learning any assembly language (compared to other languages).

It is expected that the reader has basic programming knowledge, as assembly language is a difficult language, and it may be necessary to refer to other languages for the reader to understand the concepts mentioned. Additionally, it is necessary to know some terms.

The topics that will cover are: logic gates, computer architecture, and CPU operation, and then proceed to develop 6 simple programs in x86 assembly.

This document is in the public domain, as the author believes that knowledge should be free and available to all. This book, as well as the code used, are also publicly published under [unlicensed](https://github.com/Kuvrot/Principles-of-Assembly-x86?tab=Unlicense-1-ov-file).

The term "public domain" refers to the condition in which a work, whether literary, artistic, musical, or technical, lacks copyright and is available for use without restrictions. In the case of this book and the code used in it, the author has chosen to place them in the public domain.

This means that anyone has the right to access, use, modify, and distribute the content of this book and its source code freely and without legal restrictions. The author holds the conviction that knowledge should be accessible to all, and the public domain promotes collaboration and advancement in the field of programming and computer science.

By releasing the content into the public domain, the aim is to foster an environment of open and collaborative learning, where readers can fully utilize the material without worrying about copyright issues.

## Computer Architecture and CPU

### Introduction
We'll talk a little about computer architecture and the CPU and its operation, but we'll avoid going too deep, assuming that the reader already knows a thing or two about this topic.

### Architecture and the CPU
To demonstrate how a computer works, we need to talk about architectures.
For this, we'll use the most popular architecture in desktop computers, which is the Von Neumann architecture.

![von neumann](https://github.com/Kuvrot/Principles-of-Assembly-x86/assets/23508114/45b7be56-a3b0-4fb8-bc80-12ff146b9699)


- CU (Control Unit): manages and controls the computer.
- ALU (Arithmetic Logic Unit): is responsible for processing data by performing arithmetic (addition, subtraction, multiplication, division) or logical (AND, OR, NOT, etc.) operations.

Memory is responsible for storing data and instructions for later execution, managed by the Control Unit and directed by a counter called Program Counter, so that the Arithmetic Logic Unit can execute the instructions.

In the Von Neumann architecture, the same memory is used to store data and instructions, while in other architectures such as the Harvard architecture, data and instructions have their own memories.

### x86 Architecture
Currently, and for many years, there have been two main architectures, x86 and ARM, both work for different CPU designs. x86 is a CPU architecture based on the CISC (Complex Instruction Set Computing) design, while ARM processors follow a RISC (Reduced Instruction Set Computing) design.

Simply put, CISC uses complex instructions, with the advantage of writing less code, while RISC uses simpler instructions, which increases energy efficiency, with the consequence of requiring more code.

For desktop and laptop computers, the most popular processors are the ones with the x86 architecture, while ARM architecture processors are more commonly used in mobile devices due to their energy efficiency.

### Registers
It is widely known that computers have many memories, including main memory and secondary memory. Where main memory includes RAM and Cache, but there is a much faster memory inside the processor called registers, which are memories integrated into the CPU and are extremely fast. These memories are responsible for storing one data at a time, so if we observe how they work, we can see that they are basically made of flip-flops.

There are several types of registers, but the most important and most commonly used are the General Purpose Registers (GPR), which are registers available for storing information, and they have different capacities. If the registers with the highest capacity of your CPU are 64 bits, then your system is considered 64-bit, that's why there are 32-bit and 64-bit systems.

The registers we will use the most here are the following: `EAX, EBX, ECX, EDX`. These registers are general purpose and have a capacity of 32 bits.

## Assembly Logic
### Syntax
x86 has two syntaxes:
* Intel
* AT&T

Both are widely used, and later on, we'll see a little difference between them, but all the programs worked on here will be done with the **Intel** syntax. Because it's the simplest and is used in **NASM**.

However, it's highly recommended to learn the **AT&T** syntax as well, as it's used when programming inline assembly in C or C++.

The basic syntax would be as follows:
```[instruction] [operand1], [operand2]```

### Instructions
There are several instructions for assembly such as: `mov, add, sub, mul, div`, which allow us to tell the CPU what to do. These instructions have a binary operation code so that the CPU can understand them, and these operation codes are assigned by the CPU manufacturer, so they may vary depending of the manufacturer.

That is, we could imagine that the processor has an internal table that looks similar to this:

*Example value table*
| operation | operation code |
| -- | -- |
| add | 00 |
| sub | 01 |
| mov | 10 |
| ... | ... |

### Example
Suppose you have a CPU with a 32-bit register called ACC, and you have two numbers that you want to add denoted by n1 and n2.

First, move the value of n1 to the ACC register.
`move acc, n1`
Now ACC is storing n1, and then, the addition of n2 will proceed.
`add acc, n2`
So the value of the ACC register is now equal to the addition of n1 and n2.

### Data Types
- byte: 8 bits
- word: 16 bits
- dword: 32 bits
- qword: 64 bits (includes double-precision floating point)
- tword: 80 bits (includes extended double-precision floating point)
- oword: 128 bits

## NASM
NASM (Netwide Assembler) is a free assembler for the Intel x86 platform, where programs will be developed.

### Installation
- Ubuntu: `sudo apt-get -y install nasm`

### Starting the Program
- Ubuntu
	* Assuming our file name is "program.asm"
 ``` nasm -f elf_32 -o program.o program.asm ```
    * Create the executable:
 ``` ld -m elf_i386 -o program program.o```
   * Run the program:
   ```./program```

## Exercises
### Exercise 1: Hello World
In this exercise, the goal is simply to print "Hello world" on the screen.

In the data section, we define the data to be used in the program.

```c
section .data
    msg db "Hello world!" , 0xa
    len equ $- msg
```

`, 0xa` is equal to 10 in decimal, and it translates to `\n` in **ASCII**.

Next, "_start" is indicated as the starting point.

```c
section .text
    global _start:
```

_start can be seen as the `main` function in C or C++.

To print a string on the screen, we first need to set up the registers. We'll be using the registers `EAX`, `EBX`, `ECX`, and `EDX`, which are 32-bit general-purpose registers.

The registers will have the following values:
* eax = 4
* ebx = 1
* ecx = msg (the string)
* edx = len (the length of the string)

The registers must be set up this way because once the registers are configured, we'll make an interruption (`int 0x80`), which will make a system call (syscalls).

If you look at the **syscalls** table for 32-bit systems, you'll see the following:

| NR | syscall name   |
|----|----------------|
| 0  | restart_syscall|
| 1  | exit           |
| 2  | fork           |
| 3  | read           |
| 4  | write          |
| ...| ...            |

The number 4 refers to writing, which is why we assign it to the **eax** register.

The `write` **syscall** requires arguments, which are found in the other registers:

- **ebx** indicates where we want to write; the number 1 indicates that we want to write to the screen.
- **ecx** contains the string we want to print.
- **edx** contains the size of the string we want to print.

```c
_start:
    mov eax , 0x4
    mov ebx , 0x1
    mov ecx , msg
    mov edx , len
``` 

The registers are now configured, but we haven't told the system what to do with them yet. It's as if we have the following variables in C:

```c
int eax = 4, ebx = 1, ecx = msg, int edx = len;
```

The variables are assigned, but nothing has been done with them yet.

For this, we'll make the system call using `int 0x80` for 32-bit systems and `syscall` for 64-bit systems, as follows:

```c
_start:
    mov eax , 0x4
    mov ebx , 0x1
    mov ecx , msg
    mov edx , len
    int 0x80
``` 

This will write our string to the screen.

This could be compared to higher-level languages like C.
```c
printf(1, msg, len);
```
Here, **eax** would be equivalent to `printf()`, and the other registers would be its arguments.


Now, to finish our program, we need to tell the system that we want to exit.

Take another look at the **syscalls** table:

| NR | syscall name |
|----|--------------|
| 0  | restart_syscall|
| 1  | exit          |

Notice that number 1 indicates exiting. We then need to clear the **ebx** register, setting it to 0.

```c
mov eax , 0x1
xor ebx , ebx
```

Note that we're using `xor ebx , ebx` instead of `mov ebx , 0x0`. If you analyze the truth table of **XOR**, you'll see that if both inputs are the same, it returns 0.

| A | B | Output |
|---|---|--------|
| 0 | 0 | 0      |
| 0 | 1 | 1      |
| 1 | 0 | 1      |
| 1 | 1 | 0      |

Using `mov ebx , 0x0` is correct and equally valid, but for a computer, executing an **XOR** gate is faster than the `mov` instruction.

Now we're in the same situation as mentioned earlier, where the registers are configured but we haven't told the system what to do with them. So, we'll make an interrupt to make the system call. This results in:

```c
mov eax , 0x1
xor ebx , ebx
int 0x80
```

With this, our program is finished, as follows:

```c
section .data
    msg db "Hello world!" , 0xa
    len equ $- msg
    
section .text
    global _start:
    
_start:
    mov eax , 0x4
    mov ebx , 0x1
    mov ecx , msg
    mov edx , len
    int 0x80
    
    mov eax , 0x1
    xor ebx , ebx
    int 0x80
```

