### intro
- The architecture of a processor chip : a description of its basic components and its basic operations
- Each type of processor has its own assembly language
- Studying an assembly language means studying the architecture of the corresponding processor
- one (pure)assembly language statement correspond to one basic machine operation
### Fundamentals

- basic machine cycle : 3 steps
>   - fetch the instruction from the address in the PC
>   - increment the program counter
>   - execute the instruction
 
_one machine cycle results in execution of one machine instruction_\
_a modern processor performs millions of machine cycles per second_\
_32-bit processor -> PC holds 32 bit address_\

- machine instructions are executed in sequence. 
- to alter the normal sequence, loops and branches are required
- which one is easier to understand ? machine instruction vs assembly language statement : assembly language statement
- what translates from assembly language statement to machine instruction : assembler
- Enhanced assembly language has one instruction that corresponds to more than one machine instruction

ex)\
`0000 0001 0010 1011 1000 0000 0010 0000    ->     add $t0,$t1,$t2`
- An assembly language program consists of assembly language statements
- Past> to run a program written in FORTRAN(a high level langauge),
>   - use a compiler to translate the program into assembly language. 
>   - Then use an assembler to translate the assembly language into machine language
>   - Finally, load the machine language into the computer's memory and executed your program
- Now > a compiler translate a source program directly into machine language 
- A high level language is independent of architecture
- All programming languages other than machine language must be translated into machine language before they can be executed
-  A high level language requires a specific translator (compiler) for each architecture