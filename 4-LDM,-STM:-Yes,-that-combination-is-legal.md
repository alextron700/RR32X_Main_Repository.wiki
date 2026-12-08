#### 4.0 overview
LDM and STM Offer a wide variety of address modes. This section serves to document the system. This architecture is word-based.
N.B Any LDM in this section can be substituted for a STM and vise versa. Also note that, as above, any register seen here is purely an example and can be substituted for any register. Immediates can be substituted for literally any other immediate.
N.B: If this were a standard byte-based machine, this would be a big-endian architecture.

Implementations shall not reorder memory operations from program order. Memory operations must happen in program order.

ALL EFFECTIVE-ADDRESS CALCULATIONS ARE IN WORDS ONLY. OFFSETS ARE SIGNED INT32 ONLY
#### 4.1 BANK MODES
Implicit - Use the current bank
Immediate - Use an immediate to set the bank
Register - Use a register to set the bank
Bounceback - go to a given bank, do one memory operation, then return.
Immediate and Register use a separate EAM.SET
```asm
DBR.SET 0x1234 ; immediate bank mode
DBR.SET R00 ; register bank mode
```
The Bounceback mode is the only case in the entire ISA where orthogonality doesn't work. Nowhere else are you restricted to a single register (R00).
The trick of bounceback it to temporarily make R00 into a "Far Bank Register", and that "far bank register temporarily overrides CBR/DBR.
```asm
; move your target bank into R00
LDI R00, newBank
MOV R00, R01
STM M$[FBR:(R01)], R02 ; now do the thing.
```

**For load and store, the bank register is DBR For STJ and CAL, it's CBR**
```asm
LDM R00 M$[FBR:(R01 + R02)(W32)]; 0x1C000101, note the colon between BB(R00) and (R01). That separates a bank mode from the base mode.
LDM R00 M$[FBR:(R01 + R02)(W32)]; 0x1C000101
STM M$[FBR:(R01 + R02)(W32)] R00; 0x1C010100
LDM R00 M$[R01] ;a nothing-fancy address mode for comparison
```
N.B: Bounceback will still restore bank, even if the access itself fails for some reason.
Simply omit any extra fluff if you don't need it.
To encode a memory operand, some bits are re-used to encode the memory operand.
The addressing system has changed under the unified addressing scheme, allowing memory operations and control flow to use the same addressing modes.
To this end, the unified addressing system has two subsystems which can be used interchangeably.

The encoding is:
```
OOOOOOOO'SADDDDDD'MMBBBBBB'MMIIIIII
O: Opcode
S: System
A: Banked
D: data/destination
M: Mode
B: Base
I: Index
```
For STJ and CAL, ignore the D field.

To encode the mode, we treat the M bits as one four-bit field
#### 4.2 SYSTEM A - INTEL-STYLE
**RECOMMENDED USE: POINTER TRAVERSAL**
**System A is recommended for finding data by relationships, such as linked structures, virtual dispatch tables, iterators, trees, lists**


System A consists of a single formula, here we chop parts we don't need out, like how intel's base + index * scale + displacement system.
Under this system, if the index is omitted, simply have the base and index field be the same.
Because of this, it is illegal to have the base and index register be the same, With one exception.


The += operator is a side effect operator. You can have at most one of them per expression. If it is present, the value immediately to the right of it to the value immediately to it's left, storing the result in the left-hand operand.
FOR EXAMPLE:
```asm
LDM R00, M$[PC + R01 += R02]
; R01 = R01 + R02
; EA = PC + R01;
```


Unlike intel, our address calculation is not base + index * scale + displacement. Instead it is (Using C-style notation):
```
EA = PC + *(Base += Index) + Displacement
```
or, in RR32X notation:
```
EA = PC + M$[Base += Index] + Displacement
```
There are 32 legal combinations available for programmers to pick from. To keep each entry short, please observe the following shorthand:
```
P - PC
B - Base
I - Index
D - Displacement
```

M = 0

0: B
```asm
LDM R00, M$[R01] ; 0x1C000101
STJ M$[R01] ; 0x1E000101
STM M$[R01], R00 ;0x1D000101
CAL M$[R01] ; 0x20000101
```
M = 0

1: B + I
```asm
LDM R03, M$[R01 + R02] ; 0x1C030102
STJ M$[R01 + R02] ; 0x1E000102
STM M$[R01 + R02], R00 ; 0x1D000102
CAL M$[R01 + R02] ; 0x20000102
```
M = 1

2: B + D
```asm
LDM R00, M$[R01 + 1234] ; 0x1C000141 000004D2
STJ M$[R01 + 1234] ; 0x1E000141 000004D2
STM M$[R01 + 1234], R03 ; 0x1D030141 000004D2
CAL M$[R01 + 1234] ; 0x20000141 000004D2
```

M = 1

3: B + I + D
```asm
LDM R00, M$[R01 + R02 + 1234] ;0x1C000142 000004D2
STJ M$[R01 + R02 + 1234] ;0x1E000142 000004D2
STM M$[R01 + R02 + 1234], R00 ; 0x1D000142 000004D2
CAL M$[R01 + R02 + 1234] ; 0x20000142 000004D2
```
M = 2

4: B += I
```asm
LDM R00, M$[R01 += R02] ;0x1C000182
STJ M$[R01 += R02] ; 0x1E000182
STM M$[R01 += R02], R00 ; 0x1D000182
CAL M$[R01 += R02] ; 0x1D000182
```
M = 2

5: B += B ; the only case where a duplicate is allowed
```asm
LDM R00, M$[R01 += R01] ;0x1C000181
STJ M$[R01 += R01] ; 0x1E000182
STM M$[R01 += R01], R00 ; 0x1D000182
CAL M$[R01 += R01] ; 0x1D000182
```
M = 3

6: B += D
```asm
LDM R00, M$[R01 += 1234] ; 0x1C000181 000004D2
STJ M$[R01 += 1234]; 0x1E000181 00004D2
STM M$[R01 += 1234], R00 ; 0x1D000181 00004D2
CAL M$[R01 += 1234] ; 0x20000181 000004D2
```
M = 3

7: B += I + D
```asm
LDM R00, M$[R01 += R02 + 1234] ; 0x1C0001C2 000004D2
STJ M$[R01 += R02 + 1234]; 0x1E0001C2 00004D2
STM M$[R01 += R02 + 1234], R00 ; 0x1D0001C2 00004D2
CAL M$[R01 += R02 + 1234] ; 0x200001C2 000004D2
```
M = 4

8: M$[B]
```asm
LDM R00, M$[M$[R01]] ; 0x1C004101
STJ M$[M$[R01]] ; 0x1E004101
STM M$[M$[R01]], R00 ;0x1D004101
CAL M$[M$[R01]] ; 0x20004101
```
M = 4

9: M$[B + I]
```asm
LDM R03, M$[M$[R01 + R02]] ; 0x1C034102
STJ M$[M$[R01 + R02]] ; 0x1E004102
STM M$[M$[R01 + R02]], R00 ; 0x1D004102
CAL M$[M$[R01 + R02]] ; 0x20004102
```
M = 5

10: M$[B + I] + D
```asm
LDM R00, M$[M$[R01 + R02] + 1234] ; 0x1C004142 000004D2
STJ M$[M$[R01 + R02] + 1234] ; 0x1E004142 000004D2
STM M$[M$[R01 + R02] + 1234], R03 ; 0x1D034142 000004D2
CAL M$[M$[R01 + R02] + 1234] ; 0x20004142 000004D2
```

M = 5

11: M$[B] + D
```asm
LDM R00, M$[M$[R01] + 1234] ;0x1C004141 000004D2
STJ M$[M$[R01] + 1234] ;0x1E004141 000004D2
STM M$[M$[R01] + 1234], R00 ; 0x1D004141 000004D2
CAL M$[M$[R01] + 1234] ; 0x20004141 000004D2
```
M = 6

12: M$[B += I]
```asm
LDM R00, M$[M$[R01 += R02]] ;0x1C004182
STJ M$[M$[R01 += R02]] ; 0x1E004182
STM M$[M$[R01 += R02]], R00 ; 0x1D004182
CAL M$[M$[R01 += R02]] ; 0x1D004182
```
M = 6

13: M$[B += I] + D
```asm
LDM R00, M$[M$[R01 += R02] + 1234] ;0x1C004182 000004D2
STJ M$[M$[R01 += R02] + 1234] ; 0x1E004182 000004D2
STM M$[M$[R01 += R02] + 1234], R00 ; 0x1D004182 000004D2
CAL M$[M$[R01 += R02] + 1234] ; 0x1D004182 000004D2
```
M = 7

14: M$[B] += D
```asm
LDM R00, M$[M$[R01] += 1234] ; 0x1C0041C1 000004D2
STJ M$[M$[R01] += 1234]; 0x1E0041C1 00004D2
STM M$[M$[R01] += 1234], R00 ; 0x1D0041C1 00004D2
CAL M$[M$[R01] += 1234] ; 0x200041C1 000004D2
```
M = 7

15: M$[B]+=I
```asm
LDM R00, M$[M$[R01] += R02] ; 0x1C0041C2
STJ M$[M$[R01] += R02]; 0x1E0041C2 00004D2
STM M$[M$[R01] += R02], R00 ; 0x1D0041C1 00004D2
CAL M$[M$[R01]+= R02] ; 0x200041C2 000004D2
```

M = 8

16: P + B
```asm
LDM R00, M$[PC + R01] ; 0x1C008101
STJ M$[PC + R01] ;0x1E008101
STM M$[PC + R01], R00 ;0x1D008101
CAL M$[PC + R01] ;0x200008101
```

M = 8

17: P + B + I
```asm
LDM R00, M$[PC + R01 + R02] ; 0x1C008102
STJ M$[PC + R01 + R02] ; 0x1E008102
STM M$[PC + R01 + R02], R00 ; 0x1D008102
CAL M$[PC + R01 + R02] ; 0x1F0008102
```
M = 9

18: P + B + I + D
```asm
LDM R00, M$[PC + R01 + R02 + 1234] ; 0x1C008142 000004D2
STJ M$[PC + R01 + R02 + 1234] ; 0x1E008142 000004D2
STM M$[PC + R01 + R02 + 1234], R00 ; 0x1D008142 000004D2
CAL M$[PC + R01 + R02 + 1234] ; 0x20008142 000004D2
```
M = 9

19: P + B + D
```asm
LDM R00, M$[PC + R01 + 1234] ; 0x1C008141 000004D2
STJ M$[PC + R01 + 1234] ; 0x1E008141 000004D2
STM M$[PC + R01 + 1234], R00 ;0x1D008141 000004D2
CAL M$[PC + R01 + 1234] ; 0x20008141 000004D2
```

M = A

20: P + B += I
```asm
LDM R00, M$[PC + R01 += R02] ; 0x1C008182
STJ M$[PC + R01 += R02] ;0x1E008182
STM M$[PC + R01 += R02], R00 ; 0x1D008182
CAL M$[PC + R01 += R02] ; 0x20008182
```
M = A

21: P += B
```asm
LDM R00, M$[PC += R01] 
STJ M$[PC += R01]
STM M$[PC += R01], R00 ; 0x1D008181
CAL M$[PC += R01]
```
M = B

22: P + B += I + D
```asm
LDM R00, M$[PC + R01 += R02 + 1234] 
STJ M$[PC + R01 += R02 + 1234]
STM M$[PC + R01 += R02 + 1234], R00 ; 0x1D0081C2 000004D2
CAL M$[PC + R01 += R02 + 1234]
```
M = B

23: P + B += D
```asm
LDM R00, M$[PC + R01 += 1234]
STJ M$[PC + R01 += 1234]
STM M$[PC + R01 += 1234], R00
CAL M$[PC + R01 += 1234]
```
M = C

24: P + M$[B]
```asm
LDM R00, M$[PC + M$[R01]]
STJ M$[PC + M$[R01]]
STM M$[PC + M$[R01]], R00
CAL M$[PC + M$[R01]]
```
M = C

25: P + M$[B + I]
```asm
LDM R00, M$[PC + M$[R01 + R02]]
STJ M$[PC + M$[R01 + R02]]
STM M$[PC + M$[R01 + R02]], R00
CAL M$[PC + M$[R01 + R02]]
```
M = D

26: P + M$[B + I] + D
```asm
LDM R00, M$[PC + M$[R01 + R02] + 1234]
STJ M$[PC + M$[R01 + R02] + 1234]
STM M$[PC + M$[R01 + R02] + 1234], R00
CAL M$[PC + M$[R01 + R02] + 1234]
```

M = D

27: P + M$[B] + D
```asm
LDM R00, M$[PC + M$[R01] + 1234]
STJ M$[PC + M$[R01] + 1234]
STM M$[PC + M$[R01] + 1234], R00
CAL M$[PC + M$[R01] + 1234]
```
M = E

28: P + M$[B += I]
```asm
LDM R00, M$[PC + M$[R01 += R02]]
STJ M$[PC + M$[R01 += R02]]
STM M$[PC + M$[R01 += R02]], R00
CAL M$[PC + M$[R01 += R02]]
```
M = E

29: P += M$[B]
```asm
LDM R00, M$[PC += M$[R01]]
STJ M$[PC += M$[R01]]
STM M$[PC += M$[R01]], R00
CAL M$[PC += M$[R01]]
```

M = F

30: P + M$[B += D]
```asm
LDM R00, M$[PC + M$[R01 += 1234]]
STJ M$[PC + M$[R01 += 1234]]
STM M$[PC + M$[R01 += 1234]], R00
CAL M$[PC + M$[R01 += 1234]]
```

M = F

31: P + M$[B += I] + D
```asm
LDM R00, M$[PC + M$[R01 += R02] + 1234]
STJ M$[PC + M$[R01 += R02] + 1234]
STM M$[PC + M$[R01 += R02] + 1234], R00
CAL M$[PC + M$[R01 += R02] + 1234]
```
#### 4.3 SYSTEM B - Crazy shit
**RECOMMENDED USE: LOOKUPS **
**System B is recommended for finding data in lookups like jump tables, lookup tables, relocation tables, arrays, dispatch tables**
This system has 16 calculations to pick from. Under this system, duplicates are allowed with operands.

M bits
```
---> LOW 2 bits
|
|/
HIGH 2 bits
```
|X| 0 Register|1 Immediate|2 PC|3 width-specified|
|-|--------|---------|--|---------------|
|0 X| Reg | imm | PC | (Reg + Reg)(W32)|
|1 X + Register| Reg + Reg | Imm + Reg | PC + Reg | (Reg + Reg)(H16) |
|2 M$[X + Register]| M$[Reg + Reg] | M$[Imm + Reg] | M$[PC + Reg] | (Reg + Reg)(L16)|
|3 M$[X] + Register| M$[Reg] + Reg | M$[Imm] + Reg | M$[PC] + Reg |(Reg + Reg) (W08)|


Examples
```asm
; R01 = opcode
LDM R02, M$[M$[PC] + R01]
STJ M$[PC + R02]
JMP
;Equivalent: goto jumpTable[opcode]
CAL M$[M$[PC] + R01] ; functionTable[index]();
LDM R00, M$[(R01 + R02)(W08)] ; value = bytes[index];
LDM R00, M$[M$[0x1000] + R01] ;value = table[index];
LDM R00, M$[M$[PC + R01]]; target = *(relocationBase + offset)
CAL PC 
CAL 0x1234
CAL R01
STJ PC
STJ 0x1234
STJ R01
```




#### 4.4 Memory Ordering and Visibility
FAILURE: should a load or store operation fail for some reason, RR32 does not define any response. Implementations may define a response.
CPU/VU/DMA ordering: Arbitration is implementation defined, but completed stores must be visible to subsequent reads (Including instruction fetch)