#### 11.0 - assembler features

The assembler (in this repository) is built with a few features designed for programmer ease of life.

'define' directives - declare a named constant which will be substituted for it's value at assemble time

```asm
define example = 1234
ADD R00, R00, example
; will become ADD R00, R00, 1234
```
C-style naming rules apply.


to declare a label, simply type it's name and end it with a :.
```asm
label:

STJ label
```
to use it, simply write it's name without the :, as seen above. C-style naming rules apply. (I.E Case-sensitive, no spaces, no duplicate definitions, and don't collide with a register name or opcode.)

labels and define directive names must not collide. 

Comments:
```asm
; single-line comments use a ;, like so. 
ADD R00, R01, R02 ; you can also have them on the same line as an instruction
ADD R00, ;but this is illegal , R01,  R02 ; comments may not go mid-instruction. 
```

Immediate notation:
Assembler supports three notations of immediates: Decimal, Hex, and float, which can be used interchangeably. 
```asm
ADD R00, 1234, 0x1234 ; using a hex immediate and a decimal immediate in the same instruction. Perfectly legal.
ADD R00, R01, 1234 ; decimal immediate, allowed range: Signed int32 -2,147,483,648 to +2,147,483,647. Signed.
ADD R00, R01, -97  ; demonstrating negative decimal immediate
ADD R00, R01, 0xABCD ; hexadecimal immediates, note the 0x prefix. Range: 0x00000000 to 0xFFFFFFFF
ADD R00, 1'234, 0xAB'CDEF ; Optionally, you can use an apostrophe (') to separate groups of digits. 
; note that you can omit leading zeroes. 
FPU.ADD R00, R01, 319.12 ; and of course, float immediates. Just beware that we currently support single-precision only.
```

TABLE directive:
```asm
TABLE[1234] ; comment
```
Use a table directive to declare a list of values placed directly into memory. Tables may not contain:
- Opcodes
- Registers
- Other Tables
- Memory Expressions
- Comments ( though they can go on the end)
- Label definitions
- define directives

String Directives:
```asm
TABLE["This declares a normal string. One character per word. Simpler to use but takes more data."]
TABLE[P"This is a packed string. Packs multiple characters into a string. More data efficient but a little more complex to use in code. The assembler will automatically null-terminate both normal and packed strings. Packed strings use up exactly four times less than their normal counterparts. The above is 90 characters. 90 words. This packed string is the same size."] 
``` 
You may not start a line with a string. Strings must be in a table directive. 

#### 11.1 Assembler CLI 



The assembler features a CLI for the user. Here are the commands and what they do:
```
encode_single - use the assembler to validate & encode one instruction
validate_single - use the assembler to validate one instruction, but do not encode it.
assemble_file - assemble an entire file
help - show the list of known commands
exit_program - terminate the program
```