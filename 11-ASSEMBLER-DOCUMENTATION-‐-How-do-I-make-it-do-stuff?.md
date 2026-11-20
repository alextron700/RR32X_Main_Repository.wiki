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