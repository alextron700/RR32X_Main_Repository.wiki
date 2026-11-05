STJ and CAL can use addressing modes of their own to calculate where to go when it's time to branch. CAL saves the instruction AFTER itself as a full 64-bit extended address.
N.B: Bank used is stored in the data bank register.

For every STJ/CAL mode except short pointer, the final address is DataBank:CalculatedBase. Short pointers use the program bank register
The system is as follows:
#### 5.0 BASE MODES:
00 - Register
```asm
STJ R01
;0x1A010000
CAL R01
;0x1F010000
```
01 - Immediate
```asm
STJ 0x12345678
0x1A400000 12345678
```
10 - PC
```asm
STJ PC
0x1A800000
```
11 -Short pointer - this is the reason why STJ and CAL have four opcodes each.
Short pointer is a short-range relative-to-the-PC-at-the-current-instruction branch. As such it should take up less space. The range is simply signed 16-bit. And simply select the opcode to use based on the high 2 bits of the register ID
- 1A / 1F - 00
- 1B / 20 - 01
- 1C/ 21 - 10
- 1D/ 22 - 11
In assembly, they all syntax similarly.
With the offset located in the low 16 bits. Short pointers are the exception to the general machinery, and are constrained to be within the current bank.
```asm
STJ [[PC-1+R3F]]
0x1DFFFFFF

STJ PC+19 ; how to write short-pointer
CAL PC-12
```
#### 5.1 OFFSET MODES:
00 - None
01 - Pointer, Indexed
```asm
CAL M$[R00 + R01]
0x1F100100
```
10 - Indirect Indexed
```asm
STJ M$[[R00] + R01]
0x1F200100
```
11 -Indexed Indirect
```asm
CAL M$[[R00 + R01]]
0x1F300100
```
Jxx is our conditional branch instruction
#### 5.2 Jxx Conditions:
They overload the second-most significant byte in their encoding
`___FUGEL` - F = Float U = Unsigned G = Greater E = Equal L = Less _ = unused
The condition system is as follows:
```asm
00000 - NIL - branch never
; MAIN COMPARISONS
00001 - JLT X,Y; SIGNED INTEGER COMPARISON
00010 - JEQ X,Y
00011 - JLE X,Y
00100 - JGT X,Y
00101 - JNE X,Y
00110 - JGE X,Y
01001 - JLT.U X,Y; UNSIGNED INTEGER COMPARISON
10001 - JLT.F X,Y; FLOAT COMPARISON N.B: Any condition involving NaN is implementation-defined.
11001 - JLT.FA X,Y; FLOAT COMPARISON (ABSOLUTE VALUES)
;UNCONDITIONAL
00111 - JMP
;THESE THINGS
01000 - JCC - Jump carry clear
01111 - JCS  - Jump carry set
10000 - JVF X - Jump if valid float (Not NaN) (Unused field ignored)
10111 - JFN X - Jump if float finite (Not NaN, Not +/- infinity)
```
Additional encodings may be used for future comparisons
```asm
JLT.FA R01, R02
; encoded: 0x1E1A0102
```