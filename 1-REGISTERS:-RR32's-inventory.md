#### 1.0 GENERAL PURPOSE REGISTERS: 
there are sixty-four general purpose registers, each 32 bits. Any register may be any operand of any instruction, without any exceptions. 
These are identified solely by a zero-based register ID, and always three characters. By 
R00 to R3F
There are zero implicit roles among these sixty-four registers. By convention, please use hexadecimal identifiers

#### 1.1 SPECIAL PURPOSE REGISTERS:
- PC - Also known as the program counter, this represents the word-addressed base within a bank the first word of the currently executing instruction is. Updates as the final step of any given instruction (32 bits)
- Jump Register - often abbreviated as JR, this holds the full, banked address of a jump target should a branch condition evaluate true. (48 bits)
- EAM - the extended addressing module, this is the collective designation of bank registers, serving as the upper bits of an extended address: Data EAM/ Data bank register: The upper bits for general memory pointers (can be written and read directly), Program EAM/ program bank register: the upper bits of the program counter. Will increment if PC overflows ( That is, one is added to it's current value, will wrap on overflow). Each is 16 bits. ( though implementations may expand this to 32) Should an instruction cross a bank boundary, the program bank register still identifies it. 
- Carry - Represents the carry of certain operations - only a handful of operations use this. 
- Interrupt Vector Registers: Represents the address execution goes to should an interrupt occur. There are 64 total registers, selected using an instruction, which will be detailed later.
- Multiply and divide registers: Holds secondary results from multiply and divide operations. (for multiply, the high bits of the product, and for divide, the remainder)
- Accelerator registers: useful for controlling the accelerators, their exact usage and functionality will be detailed in their own section
- Call stack mechanism: The mechanism by which subroutine return addresses are stored. Wraps on overflow and underflow. Minimum capacity: 256 entries, must act as a stack.  **MUST STORE FULL 48-BIT (OR 64-BIT) EXTENDED POINTERS**. Cannot be viewed or edited like any old buffer. Must initialize empty.
- byte selector register - which byte in a word W08 refers to. Is global.
#### 1.2 Address calculation and reset state
Program Extended Address = (Program Bank Register << 32) | PC
Data Extended Address: (Data Bank Register << 32) | Base
==All registers and mechanisms in 1.0 and 1.1 must be initialized as 0 at boot.==
