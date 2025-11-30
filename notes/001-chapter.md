# Setup

https://code.visualstudio.com/docs/cpp/config-mingw

C:\mysys2 --> where I installed MinGW-w64 toolchain
will open a MSYS2 terminal window for you.

Add the path of your MinGW-w64 bin folder to the Windows PATH environment variable by using the following steps:

You have to reopen any console windows for the updated PATH environment variable to be available

These should all work now:

```bash
gcc --version
g++ --version
gdb --version
```

# compiling and running

```
cd code\intro
gcc -o hello hello.c
.\hello
```

# Notes from chapter 1

every character in the code you write corresponds to a byte or several bytes.

- every character corresponds to a number that can be represented with 1 or more bytes
- in ASCII the english characters are 1 byte each

Compilation process:
Preprocessing phase > compilation phase > Assembly phase > Linking phase

gcc -o hello hello.c

- gcc compiler driver reads teh source file hello.c and translates it into an executable object file hello

Preprocessing phase:

- (cpp) is the preprocessor
- it modifies the original C program according to directives that begin with # character
- read the contents of the system header file stdio.h and insert it directly into the program text

Compilation phase:

- (cc1) == compiler
- translates hello.i into hello.s
- hello.s is a text file in assembly-language
- each line has one low level language instruction in textual form

Assembly phase:

- (as) is the asembler translates hello.s into machine language instructions...packaging them into relocatable object program
- creates hello.o
- this is a binary file containing 17 bytes to encode the instructions for functio main

Linking phase:

- standard C library calls are collected and each has a .o file (e.g. printf.o)
- these files are merged into our hello.o file
- the end result is a hello.exe file

GNU is a Unix like system, created by a charity and desigend to be open source.

- gcc and gdb are both GNU tools

v86-64:

- machine language of recent generations of Linux, Mac and Windows

Link time errors:

- static variable vs. global variable?
- static library vs. dynamic library?
- why does the order of libraries matter?
- some linker errors don't appear until run time

Security:

- buffer overflow vulnerabilities

# Hardware Organization of a System

## Buses

- electrical conduits
- carry bytes of information back and forth between components
- bytes carry fixed-size chunks of bytes known as "words"
- the number of bytes in a word (the word size) si a fundamental system parameter that varies across systems
- most machines today have word sizs of either 4 bytes or 8 bytes (64 bits)

## IO Devices

- system's connection to the external world
- e.g. keyboard, mouse, display, disk drive (i.e. disk)
- the executable hello resides on the disk at first, then gets pulled into memory
- IO devices are connected to the IO bus by a controller or an adapter
- Controller
  - chip sets in the device itself or on the system's main printed circuit board (motherboard)
- adapter
  - card that plugs into a slot on the motherboard
- controllers and adapters transfer information back and forth between the IO bus and IO device

## Main Memory

- temporary storage device
- holds program and data it manipulates
- the processor executes the program
- main memory consists of a collection of dynamic random access memory (DRAM) chips
- logically, memory is organized as a linear array of bytes, each with its own unique address (array index) starting at zero
- each of the machine instructions that constitute a program cn consist of a variable number of bytes
- the size of data items that correspond to C program variables vary accoridng to type
- on an x86-64 machine:
  - short: 2 bytes
  - int and float: 4 bytes
  - long and double: 8 bytes

^ wait, so can an abritrarily large number be denoted within 8 bytes?
no, only -2^64 - > 2^64... (not exactly, but near this range)

- BUT you can have arrays of bytes to represent larger numbers with other data types.

## Processor

- CPU
- engine that interprets/executes instructions stored in main memory
- word-sized storage device (register) calld the program counter (PC)
- the PC points at (contains the address of) some machine language instruction in main memory, at any given point in time
- a processor repeatedly exectues the instruction pointed at by the program counter and updates the program counter to point to the next instruction
- a processor has a simple isntruction execution model dfined by its instruction set architecture
- instructions consist of steps
