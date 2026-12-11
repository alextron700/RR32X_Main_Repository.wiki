STJ Calculates and stores a jump target in the jump register
CAL is a subroutine call, pushing return addresses into the stack mechanisms.
Unlike previous revisions, CAL, STJ, LDM, STM all now have one unified addressing scheme, detailed in the previous section. 

Jxx is the conditional branch instruction
#### 5.0 Jxx Conditions:
They overload the second-most significant byte in their encoding
`MIPFUGEL` - F = Float U = Unsigned G = Greater E = Equal L = Less M = Memory I = Increment P = Pre/Post

The current system uses 0x00 to 0xFF for it's condition encoding. However, not the entirety of this space is in use. Of the 256 conditions available, 216 are in use. 

The unused encodings are free for an implementer to use. 
The unused encodings are:
```asm
UnusedCondEncodings:
TABLE[ 0x20, 0x27, 0x28, 0x2F, 0x30, 0x37, 0x40, 0x47, 0x48, 0x4F, 0x50, 0x57, 0x60, 0x67, 0x68, 0x6F, 0x70, 0x70, 0x77, 0x80, 0x87, 0x88, 0x8F, 0xA0, 0xA7, 0xA8, 0xAF, 0xB0, 0xB7, 0xC0, 0xC7, 0xC8, 0xCF, 0xD0, 0xD7, 0xD8, 0xE0, 0xE7, 0xE8, 0xEF, 0xF0, 0xF7 ] 
```



The condition system is as follows:
N.B: The encoding replaces the SECOND byte from the most significant. 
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
1110'0100 - DJGT.RM M$[X], Y; (*X)-- > Y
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
; encoded: 0x1F190102
```