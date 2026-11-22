#### 1.0 GENERAL PURPOSE REGISTERS: 
there are sixty-four general purpose registers, each 32 bits. Any register may be any operand of any instruction, anywhere, with only one exception (Exception only applicable in 4 instructions). 
These are identified solely by a zero-based register ID, and always three characters. By 
R00 to R3F
There are zero implicit roles among these sixty-four registers. By convention, please use hexadecimal identifiers

#### 1.1 SPECIAL PURPOSE REGISTERS:
- PC - Also known as the program counter, this represents the word-addressed base within a bank the first word of the currently executing instruction is. Updates as the final step of any given instruction (32 bits)
- Jump Register - often abbreviated as JR, this holds the full, banked address of a jump target should a branch condition evaluate true. (64 bits)
- EAM - the extended addressing module, this is the collective designation of bank registers, serving as the upper bits of an extended address: 
- Data Bank Register: Bank register for general pointer work, implicitly combined with pointers to form an extended pointer
- Code Bank Register: Bank register for the program counter. Automatically combined with PC at instruction fetch to form an extended pointer. Will automatically increment if PC overflows. 32 bits. 
 Note that these two can refer to the same memory. 
- Carry - Represents the carry of certain operations - only a handful of operations use this. 
- Interrupt Vector Registers: Represents the address execution goes to should an interrupt occur. There are 64 total registers, selected using an instruction, which will be detailed later.
- Multiply and divide registers: Holds secondary results from multiply and divide operations. (for multiply, the high bits of the product, and for divide, the remainder)
- Accelerator registers: useful for controlling the accelerators, their exact usage and functionality will be detailed in their own section
- Call stack mechanism: The mechanism by which subroutine return addresses are stored. Wraps on overflow and underflow. Minimum capacity: 256 entries, must act as a stack.  **MUST STORE FULL 64-bit EXTENDED POINTERS**. Cannot be viewed or edited like any old buffer. Must initialize empty. 
If full and another call is made, oldest entry must be overwritten. If a RET is performed with an empty stack, implementations must overflow the opposite direction to overflow.
- byte selector register - which byte in a word W08 refers to. Is global. 2 bits ( 0 to 3). Not automatically modified by byte operations. Only cares about the two least significant bits of given operand. 
#### 1.2 Address calculation and reset state
Program Extended Address = (Program Bank Register << 32) | PC
Data Extended Address: (Data Bank Register << 32) | Base
==All registers and mechanisms in 1.0 and 1.1 must be initialized as 0 at boot.==
