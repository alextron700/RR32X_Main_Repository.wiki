#### 4.0 overview
LDM and STM Offer a wide variety of address modes. This section serves to document the system. This architecture is word-based. 
N.B Any LDM in this section can be substituted for a STM and vise versa. Also note that, as above, any register seen here is purely an example and can be substituted for any register. Immediates can be substituted for literally any other immediate.
N.B: If this were a standard byte-based machine, this would be a big-endian architecture.

Implementations shall not reorder memory operations from program order. Memory operations must happen in program order.

ALL EFFECTIVE-ADDRESS CALCULATIONS ARE IN WORDS ONLY. ANY INDEX VALUE (RIGHT-MOST OPERAND IN THE M$[]) IS TO BE TREATED AS SIGNED. WRAPS MOD 2^32
#### 4.1 BANK MODES
Implicit - Use the current bank
Immediate - Use an immediate to set the bank
Register - Use a register to set the bank
Bounceback - go to a given bank, do one memory operation, then return. 
Immediate and Register use a separate EAM.SET
```asm
EAM.SET 0x1234 ; immediate bank mode
EAM.SET R00 ; register bank mode
```
Bounceback mode has a special case, where it is encoded as part of the LDM or STM instruction.
The highest 2 bits of the opcode are used to select LDM or STM, and the remaining six select the register, as seen here: 

```asm
LDM R00 M$[BB(R3F):(R01)]; 0x7F000101, note the colon between BB(R3F) and (R01). That seperates a bank mode from the base mode. 
LDM R00 M$[BB(R02):(R01)]; 0x42000101
STM M$[BB(R3F):(R01)] R00; 0xBF010100
LDM R00 M$[R01] ;a nothing-fancy address mode for comparison
LDM R00 M$[BB(R02):R01] ; also valid, I guess
```
N.B: Bounceback will still restore bank, even if the access itself fails for some reason.
Simply omit any extra fluff if you don't need it.
To encode a memory operand, some bits are re-used to encode the memory operand.
MMBBBBBBAAIIIIII
M - Mode
B - Base Register
A - Access
I - Index Register
#### 4.2 BASE MODES
M Bits:
00 - Register (With optional Register Index)
```asm
; Without register index
LDM R00 M$[R01] ; to signal no index, simply have the base register twice in the encoding
;0x18000101
;EA = R01
; with register index
LDM R00 M$[R01 + R02]
;0x18000102
;EA = R01 + R02 (R02 here is treated as signed)
STM M$[R00] R01
;0x19000001
STM M$[R00 + R02] R01
;0x19000201
STM M$[R00 + R02] 0x12345678 ; STM can store an immediate
```
01 - Immediate 
```asm
STM M$[0x12345678] R01
; EA = 0x12345678
;0x19400001 0x12345678
```
10 - PC Indexed with register (PC refers to address of current instruction)
```asm
LDM R0A M$[PC + R04]
; EA = PC + R04 (R04 here is treated as signed)
;0x180A8004
```
11 - Indexed Indirect
```asm
STM M$[[R01 + R02]] R03 ; note the extra set of brackets
; EA1 = R01 + R02 (R02 here is being treated as signed)
; EA2 = M$[EA1]
; EA = EA2
;0x19C10203
```
#### 4.3 ACCESS MODES
Simply place the access type on the rightmost end, inside the square brackets. Round brackets must be used to visually separate sections.
00 - W32
```asm
LDM R00 M$[R01 W32]; without brackets (Not Allowed)
LDM R00 M$[(R01)(W32)]; with brackets. much clearer.
;0x18000101
```
01 - L16
```asm
STM M$[(R01)(L16)] R00
;0x19014100
STM M$[R01] R00(L16)
;0x19010140
STM M$[(R01)(L16)] R00(L16)
;0x19014140
; other bits retain their value before the operation for both loads and stores.
```
10 - W08
```asm
LDM R00 M$[(R01)(W08)] 
;0x18018100
;  other bits retain their value before the operation
; byte written is dicteted by BYTESEL
```
11 - Extra mode
```
; See Below
```
#### 4.4 EXTRA MODES
These are extra behaviors are here to supplement the base modes.
BASE MODE, EXTRA MODE
Register W/ Optional Register Index: Super Update 
```asm
LDM R00 M$[R01 += R02]
;0x180001C2
; EA = R01
; // do memory op
; R01 = R01 + R02 (R02 is treated as a signed int32)
; update still occurs regardless of operation success
```
Immediate: Register Indexed with immediate
```asm
STM M$[R01 + 0x12345678] R03
0x1941C003 0x12345678
;EA = R01 + 0x12345678 ; immediate treated as signed
```
PC Indexed with register:(H16)
```asm
LDM R00 M$[(PC + R01)(H16)]
0x180080C1 
```
Indexed Indirect: Indirect Indexed
``` asm
STM M$[[R01] + R02] R00 ; note the difference in square brackets
STM M$[[R01 + R02]] R00 ; for comparison
;Indirect Indexed calculation:
;EA1 = R01
;EA2 = M$[R01] + R02
;EA = EA2
```

#### 4.5 Memory Ordering and Visibility
FAILURE: should a load or store operation fail for some reason, RR32 does not define any response. Implementations may define a response. 
CPU/VU/DMA ordering: Arbitration is implementation defined, but completed stores must be visible to subsequent reads (Including instruction fetch)