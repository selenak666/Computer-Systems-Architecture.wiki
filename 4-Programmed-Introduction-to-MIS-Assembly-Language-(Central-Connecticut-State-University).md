## Chapter 4 - Computer System

### Computer system
- a computer system based upon one type of processor chip (say MIPS) look about the same as a system based upon another type of chip (say Pentium)
- The main components of a computer system look about the same regardless of the type of processor chip it based on.
- Different systems have different details, but in general all computers consist of components (processor, memory, controllers, video) connected together with a bus.

<a href="https://ibb.co/0CBxNZm"><img src="https://i.ibb.co/QP84Bnp/component.jpg" alt="component" border="0"></a><br /><a target='_blank' href='https://geojsonlint.com/'></a><br />

- Physically, a bus consists of many parallel wires usually printed (in copper) on the main circuit board of the computer.

- Data signals, clock signals, and control signals are sent on the bus back and forth between components.
- A particular type of bus follows the corresponding standard that describes the signals carried on the bus
- for example The PCI standard  describes the PCI bus used on most current PCs

- The processor continuously executes the machine cycle, executing machine instructions one by one
- Most instructions are for an arithmetical, a logical, or a control operation.
- A machine operation often involves access to main storage or involves an i/o controller.
-  the machine operation puts data and control signals on the bus, and wait for data and control signals to return
- Some machine operations take place entirely inside the processor.
- in this case, the bus is not involved
- These operations are very fast.
- The various components cannot put signals and data on the bus at any arbitrary time
- They must cooperate somehow so their data and signals don't get mixed.

- The way in which devices connected to a bus cooperate is another part of a bus standard.
- I/O controllers receive input and output requests from the central processor, and then and then send device-specific control signals to the corresponding devices
- This frees the central processor from involvement with the details of controlling each device.
-  I/O controllers are needed only for those I/O devices that are part of the system.
- Often the I/O controllers are part of the electronics on the main circuit board (the mother board) of the computer. Sometimes an uncommon device requires its own controller which must be plugged into a connector (an expansion slot) on the mother board.
- I/O controllers are sometimes called device controllers
- The software that directly interacts with a device controller is called a device driver.

### Main Memory
- there is no difference between the memory used to hold programs and the memory used to hold data
- Potentially any byte of main memory can hold part of a program or part of some data.

- in practice, data and instructions are often placed in different sections of memory
- which is a matter of software organization, not a hardware requirement
- Main memory (or main storage, or memory) holds the bit patterns of machine instructions and the bit patterns of data
- Main memory just save bit patterns and return them when requested
- No distinction is made between bit patterns that are intended as instructions and bit patterns that are intended as data.

- The smallest addressable unit of memory is A byte. (on most computer)

<a href="https://imgbb.com/"><img src="https://i.ibb.co/30XwKkG/component.jpg" alt="component" border="0"></a>

### Addresses 
- The MIPS32 processor uses 32-bit addresses.
- The MIPS has an address space of 2<sup>32</sup> bytes.
- which is 4 gigabytes of addressable space (A Gigabyte is 2<sup>30</sup>)
- all of these memory locations would be implemented using memory chips (usually called RAM).
- On modern computers, the full address space is present no matter how much RAM has been installed.
- the operating system work together with RAM, the hard disk, some other special electronics to provide the full 32 bit address space To a user or an applications programmer 
- that it looks as if all 232 bytes of main memory are present.
- This method of providing the full address space by using a combination of RAM memory and the hard disk is called virtual memory.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/pnJkqX5/component.jpg" alt="component" border="0"></a>
- Which is faster: access to physical (RAM) memory or access to the hard disk?
- RAM memory
- Computer systems also have cache memory
- Cache memory is very fast RAM that is inside (or close to) the processor.
- It duplicates sections of main storage that are heavily used by the currently running programs.
- no need for the system bus to get or store data in cache memory
- Access to cache memory is much faster than to normal main memory.
- Most data and instructions are several bytes long and occupy several consecutive memory addresses.
- The memory system merely stores bit patterns that might represent integers or characters or instructions.
- How these patterns are used depends on the programs that use them.
- When first turned on, many computer systems test their RAM by writing various patterns to various locations and then reading the patterns back
