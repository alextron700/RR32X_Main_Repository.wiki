#### 2.0 main encoding
Instructions can be one, two, or three memory words in size. The layout is one base instruction followed by two optional immediate words. 
There are several layouts used. This is so each instruction has all the information it needs. Unused fields may be ignored. 
The generic template is:
```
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
followed by 0, 1 or 2 Imm32
```
Selecting a width means the instruction will only read or write those specific bits.
Different classes of instruction may overload this format per their needs.
The PC must advance past the base word and any immediate/s.
ALL pointers are calculated in WORDS. W08,L16,H16 are merely views into a (W32) word. 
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