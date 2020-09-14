## Chapter 5 - Characters

- A group of 8 bits is a byte
- A byte typically represent one character
- ASCII is an agreement on what pattern represents what character 
- The DOS command TYPE interprets each byte as an ascii character

- Most files contain information encoded by schemes other than ASCII. ex) Executable files (.exe)
- In ascii code, The patterns 0x00 through 0x1F are called control characters
- controll characters are used to control input and outut devices
- for example, the pattern 0x00 (ie. 0000 0000) is the NUL character which is often used as a marker in collections of data. The pattern 0x0A is the linefeed character (LF), sent to a printer to indicate that it should advance one line.

- Teletype machines were used from 1910 until about 1980 to send and receive characters over telegraph lines. 
- Various mechanical actions of the machine were requested from a distance by sending control characters over the line.

- ASCII chart shows hexa patterns used in ASCII to represent characters.
- assembled code for this assembly code : .asciiz     "ABC abc"
   =>    41 42 43 20 61 62 63 00
- assembled code for this assembly code : .asciiz     "A B"
   =>    41 20 42 00

* last 00 -> to show the end of the string of characaters
* 20 -> represent space " "

- Files is a contiguous blocks of bytes holding bit patterns
- a file is a sequence of bytes on magnetic media such as hard disks or tape
- for efficiency, disk reads and writes are always done in blocks of 128 bytes or more at a time
- what does bit patterns in blocks represent varies depending on what type of file it is
- a file containing bytes that represent characters according to the ASCII convention is called text file
- ASCII characters are wasteful of bits, since only seven of the eight bits are used.
- Executable Fil is A file containing a sequence of bytes. Each byte holds a bit pattern that represents part of a machine instruction for a particular processor. The operating system can load (copy) an executable file into main storage and can then execute the program.
- Word File: A file containing a sequence of bytes holding bit patterns created by the MS Word program, which are understood only by that program (and a few others).
- Binary File (colloquial): a file in which a byte might contain any of the possible 256 patterns (in contrast to a text file in which a byte may only contain one of the 128 ASCII patterns, or fewer).

- Binary file is NOT same as executable file


