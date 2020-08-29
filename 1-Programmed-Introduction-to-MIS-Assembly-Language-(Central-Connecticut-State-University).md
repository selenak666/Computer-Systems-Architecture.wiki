### intro
- [ ] The architecture of a computer is a logical description of its components and its basic operations. 
- [ ] The architecture of a processor chip is a logical description of its components and its basic operations. 
- [ ] Each type of processor has its own assembly language
- [ ] Studying an assembly language means studying the architecture of the corresponding processor
- [ ] one (pure)assembly language statement correspond to one basic machine operation
### Fundamentals

- [ ] basic machine cycle : 3 steps
>   - fetch the instruction from the address in the PC
>   - increment the program counter
>   - execute the instruction
 
_one machine cycle results in execution of one machine instruction_\
_a modern processor performs millions of machine cycles per second_\
_32-bit processor -> PC holds 32 bit address_\

- [ ] machine instructions are executed in sequence. 
- [ ] to alter the normal sequence, loops and branches are required
- [ ] which one is easier to understand ? machine instruction vs assembly language statement : assembly language statement
- [ ] what translates from assembly language statement to machine instruction : assembler
- [ ] Enhanced assembly language has one instruction that corresponds to more than one machine instruction

ex)\
`0000 0001 0010 1011 1000 0000 0010 0000    ->     add $t0,$t1,$t2`
- [ ] An assembly language program consists of assembly language statements
- [ ] Past> to run a program written in FORTRAN(a high level langauge),
>   - use a compiler to translate the program into assembly language. 
>   - Then use an assembler to translate the assembly language into machine language
>   - Finally, load the machine language into the computer's memory and executed your program
- [ ] Now > a compiler translate a source program directly into machine language 
- [ ] A high level language is independent of architecture
- [ ] All programming languages other than machine language must be translated into machine language before they can be executed
- [ ]  A high level language requires a specific translator (compiler) for each architecture
- [ ] The differences between processors are in the details of what operations are done in the "execute" phase of the basic machine cycle. 
- [ ] Assembly language is used where the architecture of the processor must be visible
- [ ] The most common use of assembly language is in programming embedded systems
- [ ] the byte of one machine instruction is stored in main memory
- [ ] the byte in main memory is fetched into a processor as needed
- [ ] data is also stored in main memory
- [ ] most modern computer stores both data and instructions in main memory
- [ ] each byte of main memory has an address
- [ ] an address is an integer that is unique
- [ ] on the MIPS, instructions and data are restricted to the first two billion addresses
- [ ] an emulator is hardware or software that enables one computer system (called the host) to behave like another computer system (called the guest)
- [ ] The emulated machine cycle involves perhaps thousands of program statements. 
- [ ] because each simulated machine cycle requires the execution of many instructions on the host processor
- [ ] So emulators run much slower than the processor they are emulating. 
- [ ] An emulator running on the processor it is emulating is often used for debugging.
- [ ] assembly language was used for combining(linking) individually assembled separate source files into one full executable.
- [ ] an assembler assemble a source file into an object module
- [ ] An object module is a file that contains a machine language program that is not quite ready to run because it miss some things.
- [ ] such as not completely translated, memory locations for code and data might not be assigned, and more code is needed before the program is complete etc
- [ ]  An assembler creates an object module for each source file of assembly language. 
- [ ] A library is a collection of object modules which can be linked to the object module of your program. 
***
- [ ] Each type of processor has its own assembly language. 
- [ ] but Each individual processor Machine language is an engineering decision that is unique to each processor family it belongs to.