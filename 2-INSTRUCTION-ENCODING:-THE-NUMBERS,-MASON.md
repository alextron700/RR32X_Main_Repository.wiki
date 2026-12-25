#### 2.0 main encoding
Instructions can be one, two, or three memory words in size. The layout is one base instruction followed by two optional immediate words. 
There are several layouts used. This is so each instruction has all the information it needs. Unused fields may be ignored. 
The generic 4-byte template is:
```
Section 1:
OOOOOOOOEEDDDDDDSSXXXXXXSSYYYYYY
O - Opcode
E - Destination Width
00 - (W32) - Full 32 bits
01 - (L16) - Low 16 bits
10 - (W08) - eight bits
11 - (H16) - High 16 bits
D - Destination Register 
S - Source Kind x 2 independent fields
00 - (W32)
01 - (L16)
10 - (W08)
11 -Special
If corresponding register is not R3F, case 11 is H16. Else, IMM32. R3F is the only register who cannot be a source using the H16 width specifier.
first imm32 is srcX followed by srcY, except if only srcY is an immediate, in which case srcY is first.
0xC0 == R00(H16)
0xC1 == R01(H16)
...
0xFF == Imm32
X/Y: Source X/Y 

Section 2:
The first byte is the opcode, and tells us what operands to expect.

 If this opcode has no operands, the instruction stops here If this opcode needs one operand: 
And it is D: Consume the next byte, then that's the end of the instruction.
And it is X or Y: if the next byte is 0xFF, consume the following four bytes as an immediate, then the instruction ends. IMPORTANT: Use big-endian byte ordering! If the next byte is not 0xFF, consume it as a register ID and the instruction ends there.

If this opcode has more than one operand, use the destination's width to decide immediate size 
(W08) - 1 byte 
(L16),(H16) - 2 bytes 
(W32) - 4 bytes   

if source X or Y byte has value 0xFF, use the above table to figure out how many bytes the immediate is. Otherwise, consume it as a register ID/Width combo, as detailed in section 1
```
Selecting a width means the instruction will only read or write those specific bits.
Different classes of instruction may overload this format per their needs.
The PC must advance past the base word and any immediate/s.
ALL pointers are calculated in bytes. 



#### 2.1 mixed width arithmetic:
You may freely mix widths in instructions. To facilitate this, a lot of instructions will have an inherent signedness. Most instructions have their operands as unsigned. 
The rules are as simple as:
- Narrow -> Wide (Signed): Sign Extend
- Narrow -> Wide (Unsigned): Zero Extend
- Wide -> Narrow (irrespective of sign): Truncate
Registers must be explicitly tagged with their width unless you intend to use W32, in which case you may, but are not required to, omit. Simply postpend the width.
```asm
R00(W08) ; <- Like this
R00(L16)
R00(H16)
R00(W32)
```
Signaling a width will only write the bits implied by the width. Working width is 32 bits