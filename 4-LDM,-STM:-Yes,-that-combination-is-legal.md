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
LDM R00 M$[FBR:(R01 + R02)]; 0x1F000101, note the colon between BB(R00) and (R01). That separates a bank mode from the base mode.
LDM R00 M$[FBR:(R01 + R02)]; 0x1F000101
STM M$[FBR:(R01 + R02)] R00; 0x1F010100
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
LDM R00, M$[R01] ; 0x1F000101
STJ M$[R01] ; 0x27000101
STM R00, M$[R01] ;0x22900101
CAL M$[R01] ; 0x29000101
```
M = 0

1: B + I
```asm
LDM R03, M$[R01 + R02] ; 0x1F030102
STJ M$[R01 + R02] ; 0x27000102
STM R00, M$[R01 + R02]; 0x22900102
CAL M$[R01 + R02] ; 0x29000102
```
M = 1

2: B + D
```asm
LDM R00, M$[R01 + 1234] ; 0x1F000141 000004D2
STJ M$[R01 + 1234] ; 0x27000141 000004D2
STM R03, M$[R01 + 1234] ; 0x22930141 000004D2
CAL M$[R01 + 1234] ; 0x29000141 000004D2
```

M = 1

3: B + I + D
```asm
LDM R00, M$[R01 + R02 + 1234] ;0x1F000142 000004D2
STJ M$[R01 + R02 + 1234] ;0x27000142 000004D2
STM R00, M$[R01 + R02 + 1234] ; 0x22900142 000004D2
CAL M$[R01 + R02 + 1234] ; 0x29000142 000004D2
```
M = 2

4: B += I
```asm
LDM R00, M$[R01 += R02] ;0x1F000182
STJ M$[R01 += R02] ; 0x27000182
STM R00,M$[R01 += R02] ; 0x22900182
CAL M$[R01 += R02] ; 0x22900182
```
M = 2

5: B += B ; the only case where a duplicate is allowed
```asm
LDM R00, M$[R01 += R01] ;0x1F000181
STJ M$[R01 += R01] ; 0x27000182
STM R00, M$[R01 += R01] ; 0x22900182
CAL M$[R01 += R01] ; 0x22900182
```
M = 3

6: B += D
```asm
LDM R00, M$[R01 += 1234] ; 0x1F000181 000004D2
STJ M$[R01 += 1234]; 0x27000181 00004D2
STM M$[R01 += 1234], R00 ; 0x22900181 00004D2
CAL M$[R01 += 1234] ; 0x29000181 000004D2
```
M = 3

7: B += I + D
```asm
LDM R00, M$[R01 += R02 + 1234] ; 0x1F0001F2 000004D2
STJ M$[R01 += R02 + 1234]; 0x270001F2 00004D2
STM R00, M$[R01 += R02 + 1234] ; 0x229001F2 00004D2
CAL M$[R01 += R02 + 1234] ; 0x290001F2 000004D2
```
M = 4

8: M$[B]
```asm
LDM R00, M$[M$[R01]] ; 0x1F004101
STJ M$[M$[R01]] ; 0x27004101
STM R00, M$[M$[R01]] ;0x22904101
CAL M$[M$[R01]] ; 0x29004101
```
M = 4

9: M$[B + I]
```asm
LDM R03, M$[M$[R01 + R02]] ; 0x1F034102
STJ M$[M$[R01 + R02]] ; 0x27004102
STM R00, M$[M$[R01 + R02]] ; 0x22904102
CAL M$[M$[R01 + R02]] ; 0x29004102
```
M = 5

10: M$[B + I] + D
```asm
LDM R00, M$[M$[R01 + R02] + 1234] ; 0x1F004142 000004D2
STJ M$[M$[R01 + R02] + 1234] ; 0x27004142 000004D2
STM R03, M$[M$[R01 + R02] + 1234] ; 0x22934142 000004D2
CAL M$[M$[R01 + R02] + 1234] ; 0x29004142 000004D2
```

M = 5

11: M$[B] + D
```asm
LDM R00, M$[M$[R01] + 1234] ;0x1F004141 000004D2
STJ M$[M$[R01] + 1234] ;0x27004141 000004D2
STM R00,M$[M$[R01] + 1234] ; 0x22904141 000004D2
CAL M$[M$[R01] + 1234] ; 0x29004141 000004D2
```
M = 6

12: M$[B += I]
```asm
LDM R00, M$[M$[R01 += R02]] ;0x1F004182
STJ M$[M$[R01 += R02]] ; 0x27004182
STM R00, M$[M$[R01 += R02]]; 0x22904182
CAL M$[M$[R01 += R02]] ; 0x22904182
```
M = 6

13: M$[B += I] + D
```asm
LDM R00, M$[M$[R01 += R02] + 1234] ;0x1F004182 000004D2
STJ M$[M$[R01 += R02] + 1234] ; 0x27004182 000004D2
STM R00, M$[M$[R01 += R02] + 1234]; 0x22904182 000004D2
CAL M$[M$[R01 += R02] + 1234] ; 0x22904182 000004D2
```
M = 7

14: M$[B] += D
```asm
LDM R00, M$[M$[R01] += 1234] ; 0x1F0041F1 000004D2
STJ M$[M$[R01] += 1234]; 0x270041F1 00004D2
STM R00, M$[M$[R01] += 1234]; 0x229041F1 00004D2
CAL M$[M$[R01] += 1234] ; 0x290041F1 000004D2
```
M = 7

15: M$[B]+=I
```asm
LDM R00, M$[M$[R01] += R02] ; 0x1F0041F2
STJ M$[M$[R01] += R02]; 0x270041F2 00004D2
STM R00, M$[M$[R01] += R02]; 0x229041F1 00004D2
CAL M$[M$[R01]+= R02] ; 0x290041F2 000004D2
```

M = 8

16: P + B
```asm
LDM R00, M$[PC + R01] ; 0x1F008101
STJ M$[PC + R01] ;0x27008101
STM R00, M$[PC + R01] ;0x22908101
CAL M$[PC + R01] ;0x290008101
```

M = 8

17: P + B + I
```asm
LDM R00, M$[PC + R01 + R02] ; 0x1F008102
STJ M$[PC + R01 + R02] ; 0x27008102
STM R00, M$[PC + R01 + R02] ; 0x22908102
CAL M$[PC + R01 + R02] ; 0x1F0008102
```
M = 9

18: P + B + I + D
```asm
LDM R00, M$[PC + R01 + R02 + 1234] ; 0x1F008142 000004D2
STJ M$[PC + R01 + R02 + 1234] ; 0x27008142 000004D2
STM R00, M$[PC + R01 + R02 + 1234] ; 0x22908142 000004D2
CAL M$[PC + R01 + R02 + 1234] ; 0x29008142 000004D2
```
M = 9

19: P + B + D
```asm
LDM R00, M$[PC + R01 + 1234] ; 0x1F008141 000004D2
STJ M$[PC + R01 + 1234] ; 0x27008141 000004D2
STM R00, M$[PC + R01 + 1234] ;0x22908141 000004D2
CAL M$[PC + R01 + 1234] ; 0x29008141 000004D2
```

M = A

29: P + B += I
```asm
LDM R00, M$[PC + R01 += R02] ; 0x1F008182
STJ M$[PC + R01 += R02] ;0x27008182
STM R00, M$[PC + R01 += R02] ; 0x22908182
CAL M$[PC + R01 += R02] ; 0x29008182
```
M = A

21: P += B
```asm
LDM R00, M$[PC += R01]
STJ M$[PC += R01]
STM R00, M$[PC += R01] ; 0x22908181
CAL M$[PC += R01]
```
M = B

22: P + B += I + D
```asm
LDM R00, M$[PC + R01 += R02 + 1234]
STJ M$[PC + R01 += R02 + 1234]
STM R00, M$[PC + R01 += R02 + 1234]; 0x229081F2 000004D2
CAL M$[PC + R01 += R02 + 1234]
```
M = B

23: P + B += D
```asm
LDM R00, M$[PC + R01 += 1234]
STJ M$[PC + R01 += 1234]
STM R00, M$[PC + R01 += 1234]
CAL M$[PC + R01 += 1234]
```
M = C

24: P + M$[B]
```asm
LDM R00, M$[PC + M$[R01]]
STJ M$[PC + M$[R01]]
STM R00, M$[PC + M$[R01]]
CAL M$[PC + M$[R01]]
```
M = C

25: P + M$[B + I]
```asm
LDM R00, M$[PC + M$[R01 + R02]]
STJ M$[PC + M$[R01 + R02]]
STM R00, M$[PC + M$[R01 + R02]]
CAL M$[PC + M$[R01 + R02]]
```
M = D

26: P + M$[B + I] + D
```asm
LDM R00, M$[PC + M$[R01 + R02] + 1234]
STJ M$[PC + M$[R01 + R02] + 1234]
STM R00, M$[PC + M$[R01 + R02] + 1234]
CAL M$[PC + M$[R01 + R02] + 1234]
```

M = D

27: P + M$[B] + D
```asm
LDM R00, M$[PC + M$[R01] + 1234]
STJ M$[PC + M$[R01] + 1234]
STM R00, M$[PC + M$[R01] + 1234]
CAL M$[PC + M$[R01] + 1234]
```
M = E

28: P + M$[B += I]
```asm
LDM R00, M$[PC + M$[R01 += R02]]
STJ M$[PC + M$[R01 += R02]]
STM R00,M$[PC + M$[R01 += R02]]
CAL M$[PC + M$[R01 += R02]]
```
M = E

29: P += M$[B]
```asm
LDM R00, M$[PC += M$[R01]]
STJ M$[PC += M$[R01]]
STM R00, M$[PC += M$[R01]]
CAL M$[PC += M$[R01]]
```

M = F

30: P + M$[B += D]
```asm
LDM R00, M$[PC + M$[R01 += 1234]]
STJ M$[PC + M$[R01 += 1234]]
STM R00, M$[PC + M$[R01 += 1234]]
CAL M$[PC + M$[R01 += 1234]]
```

M = F

31: P + M$[B += I] + D
```asm
LDM R00, M$[PC + M$[R01 += R02] + 1234]
STJ M$[PC + M$[R01 += R02] + 1234]
STM R00, M$[PC + M$[R01 += R02] + 1234]
CAL M$[PC + M$[R01 += R02] + 1234]
```
#### 4.3 SYSTEM B - Crazy shit
**RECOMMENDED USE: LOOKUPS **
**System B is recommended for finding data in lookups like jump tables, lookup tables, relocation tables, arrays, dispatch tables**
This system has 16 calculations to pick from. Under this system, duplicates are allowed with operands.

M bits
```
---> HIGH 2 bits
|
|/
LOW 2 bits
```
|X| 0 Register|1 Immediate|2 PC|3 Extras|
|-|--------|---------|--|---------------|
|0 X| Reg | Imm | PC | Reg + Reg * Imm16 + Imm16|
|1 X + Register| Reg + Reg | Imm + Reg | PC + Reg | PC + Reg * Imm16 + Imm16 |
|2 M$[X + Register]| M$[Reg + Reg] | M$[Imm + Reg] | M$[PC + Reg] | Imm : Imm|
|3 M$[X] + Register| M$[Reg] + Reg | M$[Imm] + Reg | M$[PC] + Reg | Reg + (Reg  % Imm) |

NOTE:
Imm is usually 32-bit, but Imm16, as should be obvious, is a 16-bit immediate. 

Examples
```asm
; R01 = opcode
LDM R02, M$[M$[PC] + R01]
STJ M$[PC + R02]
JMP
;Equivalent: goto jumpTable[opcode]
CAL M$[M$[PC] + R01] ; functionTable[index]();
LDM_W08 R00, M$[(R01 + R02)] ; value = bytes[index];
LDM R00, M$[M$[0x1000] + R01] ;value = table[index];
LDM R00, M$[M$[PC + R01]]; target = *(relocationBase + offset)
LDM R00, M$[R01 + R02 * 50 + 19]
STM R01, M$[PC + R04 * 7 + -12]
LDM R03, M$[0x01234567 : 0x89ABCDEF]
STM R01, M$[R02 + (R03 % 50)] 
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