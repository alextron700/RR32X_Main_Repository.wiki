The actual instructions themselves, what they do, acceptable operands, etcetera.

General guidelines:
Destination may be any register with any destination width (Abbreviated as D), Source X and Y (abbreviated as X and Y respectively) may be any register/width combination under source kinds.
whitespace is not meaningful to this
#### 3.0 Basic Opcodes
DBR.SET
```asm
DBR.SET X
```
Sets the Data Bank Register. 
opcode 0x00
IVR.SET
```asm
IVR.SET D, X 
```
Sets an interrupt channel.
Use D to select which channel
The channel in question gets set to (DBR << 32) | X 
opcode 0x01

ADD
```asm
ADD D, X, Y
```
Adds X and Y mod 2^32, putting the result into D
It's operands are assumed signed operands. Sets Carry on unsigned carry-out. Set: Carry-out was 1 1 Clear: Carry-out was 0
Opcode 0x02

ADD.C
```asm
ADD.C D, X, Y
```
Much like the standard ADD, Except it also adds carry-in to the total. 
D = X + Y + Carry 
Opcode 0x03

SUB
```asm
SUB D, X, Y
```
Subtracts X and Y mod 2^32, putting the result into D.
Operands assumed signed. Sets carry if the subtraction needs to borrow.
Set: Borrow Clear: No borrow
Opcode 0x04

SUB.C
```asm
SUB.C D,X,Y
```
Standard subtract but also includes borow-in
D = X - Y - Carry
opcode 0x05

AND
```asm
AND D, X, Y
```
Bitwise ANDs X and Y, putting the result in D.
Opcode 0x06

NAND
```asm
NAND D, X, Y
```
Bitwise NANDs X and Y putting the result in D
Opcode 0x07

OR
```asm
OR D, X, Y
```
Bitwise ORs X and Y, putting the result into D
Opcode 0x08

NOR
```asm
NOR D, X, Y 
```
Bitwise NORs X and Y, putting the result into D
Opcode 0x09

XOR
```asm
XOR D, X, Y
```
Bitwise XORs X and Y putting the result into D
Opcode 0x0A

XNOR
```asm
XNOR D, X, Y
```
Bitwise XNORs X and Y putting the result into D
Opcode 0x0B

NOT
```asm
NOT D, X
```
Bitwise NOTs X, putting the result into D
Opcode 0x0C

NEG
```asm
NEG D, X
```
Bitwise Two's-complement negation of X. Result goes into D. NEG does not change carry
Opcode 0x0D

SHL.C
```asm
SHL.C D, X, Y
```
Logical Shift Left. Bit shifted in comes from carry, and the last bit shifted out is placed into carry. Otherwise shifts X Y bits left, placing the result into D. (Y is treated modulo 32) If Y is 0, this operation does nothing.
Opcode 0x0E

SHR.C
```asm
SHR.C D, X, Y
```
Logical Shift Right, with much the same rules as SHL.C 
Opcode 0x0F
#### 3.1 Advanced Opcodes

SHL.A 
```asm
SHL.A D, X, Y
```
Arithmetic left shift. (Y is treated modulo 32)
Opcode 0x10

SHR.A
```asm
SHR.A D, X, Y 
```
Arithmetic right shift. (Y is treated modulo 32)
Opcode 0x11

ROL
```asm
ROL D, X, Y
```
Bitwise Rotate Left.(Y is treated modulo 32)
Opcode 0x12

ROR
```asm
ROR D, X, Y
```
Bitwise Rotate Right.(Y is treated modulo 32)
Opcode 0x13

MULL
```asm
MULL D, X, Y
```
signed Integer Multiplies X and Y. Low 32 bits of result goes into D. High 32 bits goes into multiply register. Multiply register cannot be overwritten by other instructions.
Opcode 0x14

MULH
```asm
MULH D
```
Returns the contents of the multiply register. Does not clear multiply register. 
Opcode 0x15

DIV
```asm
DIV D, X, Y
```
signed Integer Divides X by Y. If Y is zero, This operation does nothing. 
Puts remainder in divide register. Divide Register cannot be overwritten by other instructions. Execution may be blocked until completion. Quotient goes into D.
Opcode 0x16

REM
```asm
REM D
```
Returns the contents of the divide register. Does not clear divide register.
Opcode 0x17

MULL.U 
```asm
MULL.U D, X, Y
```
Unsigned counterpart to MULL. 
Opcode 0x18

MULH.U
```asm
MULH.U D
```
Unsigned counterpart to MULH
Opcode 0x19

DIV.U
```asm
DIV.U D, X, Y
```
Unsigned counterpart of DIV 
opcode 0x1A

REM.U
```asm
REM.U D
```
Unsigned counterpart to REM

opcode 0x1B

INC 
```asm
INC D
```
Adds one to the given register. Does not set carry.
Opcode 0x1D
DEC 
```asm
DEC D
```
Subtracts one from the given register. Does not set carry
Opcode 0x1C

MOV
```asm
MOV D, X
```
Move one register into another. The opcode system means that the register can technically be a load immediate. 
Opcode 0x1D

LDI
```asm
LDI D, X
```
Load an immediate into a register. Due to the opcode system, it can function as a MOV. 
Opcode 0x1E

#### 3.2 Special-Case Opcodes

LDM 
```asm
LDM D, M$[Address]
```
Loads a 32-bit value from into D. Address - the address mode (There are a lot of these) 
opcode 0x1F


LDM_L16 
```asm
LDM_L16 D, M$[Address]
```
Loads a 16-bit value from memory into the low 16 bits of D. 
opcode 0x20

LDM_W08
```asm
LDM_W08 D, M$[Address]
```
Loads a byte into the W08 portion of D. 
opcode 0x21

STM
```asm
STM D, M$[Address]
```
Stores all 32 bits of the D to memory.
opcode 0x22

STM_L16
```asm
STM_L16 D, M$[Address]
```
Stores the low 16 bits of D to memory. 
Opcode 0x23


STM_H16
```asm
STM_H16 D, M$[Address]
```
Stores the high 16 bits of D to memory. 
Opcode 0x24

STM_W08
```asm
STM_W08 D, M$[Address]
```
Stores the W08 portion of D to memory. 
Opcode 0x25

LEA 
```asm
LEA D, M$[Address]
```
Load Effective Address. Takes an address expression and returns the resulting extended pointer:
The bank of the effective address goes into DBR, and the base into D. 
Opcode 0x26

STJ
```asm
STJ Target
```
Calculates and stores a jump target, placing it into the jump register. Uses an alternate encoding template.
Does not branch by itself (Without certain address modes)
opcode 0x27

Jxx
```asm
Jxx X, Y
```
Compares X and Y. If the condition is true, It copies the jump register to the PC, otherwise doing nothing. 
Has a special encoding.
Opcode 0x28

CAL
```asm
CAL Target
```
Stores the address of the instruction immediately after itself (including bank) into the subroutine call mechanism, and sets the PC to the given target. Has the same forms and system as STJ
Opcode 0x29

RET
```asm
RET
```
Restores the PC from the subroutine mechanism, and copies it to the PC
Opcode 0x2A

IRET
```asm
IRET
```
Interrupt return. Simple as that
Opcode 0x2B
#### 3.3 FPU Mk. 1 ( Minimum Floating point instruction set) Opcodes
note: Is just IEEE-754 binary32. (C++ float is good enough)

I2F
```asm
FPU.I2F D, X
```
interpret the input as signed 32-bit integer; convert to binary32 using round-to-nearest, ties-to-even when rounding is necessary.
Opcode 0x2C

ADD
```asm
FPU.ADD D, X, Y
```
Do floating point addition.
Opcode 0x2D

SUB
```asm
FPU.SUB D, X, Y 
```
Floating point subtraction
Opcode 0x2E

MUL
```asm
FPU.MUL D, X, Y
```
Opcode 0x2F

DIV
```asm
FPU.DIV D, X, Y
```
Rejects Division by zero. (Division by plus or minus`0.0f` is a NOP, leaving D untouched)
Opcode 0x30

SQRT
```asm
FPU.SQRT D, X
```
If X is negative, This operation is a NOP. Otherwise, calculates the square root of X, putting the result into D. 
Opcode 0x31

F2I
```asm
FPU.F2I D, X
```
Rounds towards zero, ignores NaN/Inf ( Leaves D unchanged). Will not work if value outside 32-bit signed integer range.
Opcode 0x32

#### 3.4 DMA Mk.2 Opcodes
think of this thing as hardware memcpy on steroids. 
ADDRESS[i] = BASE + (i * STRIDE)

SRCBANK
```asm
DMA.SRCBANK X
```
Sets the source bank of the DMA unit
Opcode 0x33

DSTBANK
```asm
DMA.DSTBANK X
```
Sets the destination bank of the DMA unit
Opcode 0x34

SRCSTRIDE
```asm
DMA.SRCSTRIDE X
```
Sets how far to go between operands. Is signed. Is in words.
Opcode 0x35

DSTSTRIDE
```asm
DMA.DSTSTRIDE X
```
How far to advance between elements of the destination. Also signed. Also in words
Opcode 0x36

DMA
```asm
DMA D, X, Y
```
Sets the DMA unit into motion. D sets the destination, X the source, Y the count. Returns immediately. Will ignore any orders until completion. Setting count to 0 completes the job instantly. Will work while the CPU does other things. All of D,X, Y are unsigned..
Opcode 0x37

GETCOUNT
```asm
DMA.GETCOUNT D
```
returns the number of words left to move (words not yet read)
Opcode 0x38
#### 3.5 Vector Unit Mk.3 Opcodes
this thing's whole flow is bulk arithmetic. Capacity is implementation-defined. Implementations encouraged to provide at least 256 entries. This unit must be able to run while the main CPU does something else. Issuing new orders  while the vector unit operates is PROHIBITED. (Will ignore new orders.)(Applies to every operation in this section, except GETGO). if count is 0, VU operation completes immediately.
Address[i] = base + (i * stride)

BANK
```asm
VOP.BANK X
```
The bank to use for the current vector operation. Affects all vector operations after this.
Opcode 0x39

STRIDE
```asm 
VOP.STRIDE X
```
How far to go between elements. Is signed. in words. 
Opcode 0x3A

COUNT
```asm
VOP.COUNT X
```
How many elements to operate on, specifically the amount requested. Effective across all vector operations. Is unsigned.
Opcode 0x3B

SET
```asm
VOP.SET OP
```
The operation to perform.
the minimum acceptable set is: ADD, SUB, MUL, AND, OR, XOR, SHL, SHR. Wraps at 32 bits. Shift amounts are mod 32, SHL and SHR are logical. Should be present regardless of capacity. 
Opcode 0x3C

LDVA
```asm
LDVA M$[X]
```
Loads a buffer starting at the given address (Calculated with X and VOP.BANK) into the vector accumulator, up to max(min(capacity, count),0) elements. 
Opcode 0x3D

GO
```asm
VOP.GO M$[X]
```
starting at the given address, iterate through the buffer, using the vector accumulator as one operand, and memory as the other, placing results back into the vector accumulator. The accumulator is taken to be the right-hand input of input, with memory being the left-hand. it will work on max(min(capacity, count),0) elements. It obeys stride. It CANNOT write to memory. 
Opcode 0x3E

STVA
```asm
STVA M$[X]
```
Stores the vector accumulator like LDVA
Opcode 0x3F

GETGO
```asm
VOP.GETGO D
```
If Vector Unit is running, return 1. Otherwise, return 0.

Opcode 0x40
#### 3.6 Miscellaneous 

DBR.GET 
```asm
DBR.GET D
```
Returns the contents of the data bank register
Opcode 0x41

IVR.GET
```asm
IVR.GET D,X
```
Use X to select the channel.
Returns the base component of the selected vector channel into D.
Opcode 0x42

IVR.GETBANK
```asm
IVR.GETBANK D, X
```
Use X to select the channel.
Returns the bank component of the selected vector channel into D.
Opcode 0x43

BRK
```asm
BRK Jxx X, Y
```
Sets a breakpoint. Stops execution until an interrupt is asserted. The part in brackets is optional, and uses normal Jxx syntax. The part in brackets is useful if you need a conditional breakpoint. Will not activate if the condition is false. Will advance after interrupt is resolved. 
Opcode 0x44

CMS 
```asm
CMS Jxx M$[X] M$[Y]
```
If comparing X and Y in memory under the given condition is true, exchange the two positions in memory ( compared BEFORE swap). Jxx sets the condition. If either access is invalid, it will compare garbage. guaranteed indivisible throughout the operation, for all observers. If a comparison with garbage turns out true, CMS WILL attempt to exchange the values. 
N.B: Garbage is not a specific value, but the general notion of a nonsense value.
Will set carry if successful. Be sure to clear carry before using.
Opcode 0x45

SYSREQ
```asm
SYSREQ
```
Like a syscall on an intel-style processor. Software-controlled interrupt. How you get the service ID or arguments and returns is up to the programmer.
Opcode 0x46


BYTESEL
```asm 
BYTESEL X
```
Changes the byte in a word (W08) refers to. By default, W08 is the least significant, at index 0. X is mod 4. Sets the byte selector register
Opcode: 0x47


HLT
```asm
HLT
```
bring the processor to a halt. Requires reset to get out of.
Opcode 0x48


#### 3.7 Unallocated opcodes
Extensions are free to add additional opcodes. Unless that happens, the rest of the opcode space is unallocated 