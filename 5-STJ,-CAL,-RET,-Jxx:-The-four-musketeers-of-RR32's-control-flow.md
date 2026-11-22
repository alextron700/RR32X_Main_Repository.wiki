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
`MIPFUGEL` - F = Float U = Unsigned G = Greater E = Equal L = Less M = Memory I = Increment P = Pre/Post

The condition system is as follows:
```asm
0000'0000 - NIL - branch never
; MAIN COMPARISONS
0000'0001 - JLT X,Y; SIGNED INTEGER COMPARISON
0000'0010 - JEQ X,Y
0000'0011 - JLE X,Y
0000'0100 - JGT X,Y
0000'0101 - JNE X,Y
0000'0110 - JGE X,Y
0000'1001 - JLT.U X,Y; UNSIGNED INTEGER COMPARISON
0001'0001 - JLT.F X,Y; FLOAT COMPARISON N.B: Any condition involving NaN is implementation-defined.
0001'1001 - JLT.FA X,Y; FLOAT COMPARISON (ABSOLUTE VALUES)
; New Mk.9 Condition expansion:
0001'1000 - JMS X,Y ; Jump if Mask Set (X & Y) == Y
0001'1111 - JMC X,Y ; Jump if Mask Clear (X & Y) == 0

1000'0001 - JLT.M M$[X], Y  ; (*X) < Y
0100'0001 - IJLT X, Y ; X++ < Y
0010'0001 - DJLT X,Y ; X-- < Y
0110'0001 - IJLT.R X,Y ;++X < Y
1110'0001 - IJLT.RM M$[X], Y ;(*X)++ < Y
1010'0001 - DJLT.M X, Y ; (*X)-- < Y
0100'0010 - IJEQ X, Y 
0100'0100 - DJGT X, Y ; X-- > Y
0110'0100 - DJGT.R X, Y ; --X > Y
1100'0100 - DJGT.M M$[X], Y; (*X)-- > Y
0010'0100 - IJGT X, Y ; X++ > Y
1010'0100 - IJGT.M M$[X], Y; *(X++) > Y
1100'0100 - DJGT.M M$[X], Y; *(X--) > Y
1110'0100 - DJGT.RM M$[X], Y; (*X)-- > Y
0110'0100 - IJGT X, Y
0100'0011 - IJLE X, Y
0100'0101 - DJNE X, Y
0101'1000 - IJMS X, Y
0101'1111 - DJMC X, Y
1111'1111 - DJMC.RM M$[X], Y  (*(X--) & Y ) == 0 
; you should be able to figure out the rest
;UNCONDITIONAL
0000'0111 - JMP
;THESE THINGS
0000'1000 - JCC - Jump carry clear
0000'1111 - JCS  - Jump carry set
0001'0000 - JVF X - Jump if valid float (Not NaN) (Unused field ignored)
0001'0111 - JFN X - Jump if float finite (Not NaN, Not +/- infinity)
```
Each conditional primitive has a so-called "home" direction. 
This is the direction they go in when I = 1, and P = 0. 
let's use JGT as our example.

JGT's "Home" direction is decrement. Hence:
0100'0100 - DJGT X, Y ; effectively X-- > Y

if I = 1 and P = 1 you can make the post-modify a pre-modify
0110'0100 - DJGT.R X, Y; --X > Y

if I = 0 And P = 1, you go the opposite way to the "Home" direction.
0010'0100 IJGT X, Y; X++ > Y 

Now. This meaning changes if we set the M bit
Observe: 
1000'0100 JGT.M M$[X], Y; *X > Y
1100'0100 DJGT.M M$[X], Y ; (*X)-- > Y
1010'0100 IJGT.M M$[X], Y ; (*X)++ > Y
1110'0100 DJGT.RM M$[X], Y ; *(X--) > Y

```asm
JLT.FA R01, R02
; encoded: 0x1E190102
```