
#### 10.0 Purpose
This is a suite of tests to ensure that an implementation behaves correctly. Each test should produce a simple pass/fail result. </p>
The order in which they are performed does not matter. <br>
These Compliance tests will only cover the behavior specified above. Implementation-specific behavior is not covered.<br>
N.B: For any instruction encoded in hex, to get the assembly counterpart, use sections 3, 4, 5.</p>
#### 10.1 Testing parameters
Each test will specify the relevant parts of the initial CPU state necessary for determining the result expected. Irrelevant state should be omitted. Any state not specified in a test must not affect the result. Tests shall be fully self-contained.
#### 10.2 Test format
Each test must specify the following where relevant:

Test ID: A unique Identifier for the test
Initial State: Relevant initial state for the CPU, memory, and device state.
Test Program: The sequence of instructions to execute, expressed in assembly
Expected results: the final state expected at the end of a test, including registers, memory, and other.
Pass condition: What must be true for the test to pass. 
#### 10.3 Categories of test
A purely organizational category of test. Here they are:

Instruction Encoding
Integer Arithmetic and Logic
Floating point operations
Memory operations
control flow
Interrupts
DMA
Vector Unit

#### 10.4 Test Outcomes
Each test shall produce one of two results: **pass** or **fail**
A test passes when all specified expected results are met. A test fails when one or more specified expected results are not met.
Tests shall not require a particular result for implementation-defined behavior unless that behavior is explicitly specified by the test.
#### 10.5 The actual tests
##### 10.5.0 Instruction Encoding


###### ENC-001: Basic Single-Word Instruction
Initial State


`R00 = 0x00000005`

`R01 = 0x00000005`

`PC = 0x00000100`

**Test Instruction**
Word address | Machine Word
---|---
`0x00000100` | `0x02020001`


Decoding

Field | Expected value
-- | --
Opcode | `0x02 (ADD)`
Destination width | 00 (W32)
Destination register | `R02`
Source X kind | 00 (W32)
Source X register | `R00`
Source Y kind | 00 (W32)
Source Y register | `R01`
Instruction length | 1 word


Expected Result:
`PC == 0x00000101`
`R02 == 0x0000000A`

###### ENC-002: Immediate Source Y

Initial State

`PC = 0x00000100`

`R00 = 0x00000005`

Test Instructions
Word address | Machine word
-- | --
`0x00000100` | `0x020200C0`
0x00000101 | 0x00000005

Expected Decoding
Feild | Expected value 
----|----
Opcode |` 0x02 (ADD)`
Destination| `R02(W32)`
Source X| `R00(W32)`
Source Y| `Imm32 (0x00000005)`
Instruction Length| 2 words


Expected Result 
`R02 == 0x0000000A`

`PC == 0x00000102`



###### ENC-003: Two Immediate Sources
Initial State
`PC = 0x00000100`
Test Instructions

Word address | Machine word
-- | --
`0x00000100` | `0x0202C0C0`
`0x00000101` | `0x00000002`
`0x00000102` | `0x00000003`

Expected Decoding
Feild | Value
-----|-----
Opcode| `0x02 (ADD)`
Destination| `R02(W32)`
Source X| `Imm32 (0x00000002)`
Source Y| `Imm32 (0x00000003)`
Instruction length| 3 words


Expected Result
`R02 == 0x00000005`

`PC == 0x00000103`


###### ENC-004: W08 Destination Preserves Upper Bits

Initial State
`PC = 0x00000100`

`R00 = 0x00000012`

`R01 = 0x00000034`

`R02 = 0xAABBCCDD`

Test Instructions
Word address | Machine word
-- | --
0x00000100 | 0x02820001

Expected Decoding
Field | Value
----|----
Opcode|` 0x02 (ADD) `
Destination| `R02(W08)`
Source X|` R00(W32)`
Source Y|` R01(W32)`
Instruction length|1 word

Expected Result
`R02 == 0xAABBCC46`

`PC == 0x00000101`


###### ENC-005: L16 Destination Preserves Upper Half
`PC = 0x00000100`
`R00 = 0x00001234`
`R01 = 0x00005678`
`R02 = 0xAABBCCDD`
Test Instructions
Word address | Machine word
-- | --
`0x00000100 `| `0x02420001`

Expected Decoding
Field | Value
----|----
Opcode| `0x02 (ADD)`
Destination| `R02(L16)`
Source X| `R00(W32)`
Source Y| `R01(W32)`
Instruction length| 1 word


Expected Result
`R02 == 0xAABB68AC`

`PC == 0x00000101`

###### ENC-006: W08 Source Reads Low Byte
(NOTE: Because of BYTESEL, this is only the default) 

Initial State
`PC = 0x00000100`
`R00 = 0x12345678`
`R01 = 0x87654321`
`R02 = 0x00000000`

Test Instructions
Word address | Machine word
-- | --
0x00000100 | 0x02028081

Expected Decoding
Field | Value
----|----
Opcode| `0x02 ADD`
Destination| `R02(W32)`
Source X| `R00(W08)`
Source Y| `R01(W08)`
Instruction length| 1 word

Expected Result

`R02 == 0x00000099`
`PC == 0x00000101`


#### ENC-007: L16 Sources Read Low Halfwords<
Initial State
`PC = 0x00000100`
`R00 = 0x12345678`
`R01 = 0x87654321`
`R02 = 0x00000000`
Test Instructions

Word address | Machine word
-- | --
0x00000100 | 0x02024041

Expected Decoding
Field | Value
----|----
Opcode | `0x02 ADD`
Destination| `R02(W32)`
Source X| `R00(L16)`
Source Y| `R01(L16)`
Instruction length| 1 word

Expected Result:

`R02 == 0x00009999`
`PC == 0x00000101`


###### ENC-008 Immediate Source X and Ignored Register ID
Initial State
`PC = 0x00000100`

`R01 = 0x00000005`

`R02 = 0x00000000`

Test Instructions
Word address | Machine word
-- | --
0x00000100 | 0x0202FF01
0x00000101 | 0x00000007

Expected Decoding
Field | Value
----|----
Opcode| `0x02 ADD`
Destination | `R02(W32)`
Source X | `Imm32 (0x00000007)`
Source Y | `R01(W32)`
Instruction length| 2 words

The source X register-ID field is ignored when an immediate is signaled .

Expected Result:
`R02 == 0x0000000C`

`PC == 0x00000102`

###### ENC-009: Immediate Source Y and Ignored Register ID
Initial State
`PC = 0x00000100`
`R00 = 0x00000005`
`R02 = 0x00000000`
Test Instructions
Word address | Machine word
-- | --
0x00000100 | 0x020200FF
0x00000101 | 0x00000007

Expected Decoding
Field | Value
----|----
Opcode| `0x02 ADD`
Destination|`R02(H16)`
Source X| `R00(W32)`
Source Y| `R01(W32)`
Instruction length| 1 word

Expected Result

`R02 == 0x68ACCCDD`


10.5.1 Integer Arithmetic And Logic


INT-001: ADD Unsigned Carry-Out
Initial State
- `R00 = 0xFFFFFFFF`
- `R01 = 0x00000001`
- `Carry = 0`
```asm
ADD R02, R00, R01
```
Expected Result
- R02 = 0x00000000
- Carry = 1


INT-002: ADD Signed Overflow Without Carry
Initial State
- `R00 = 0x7FFFFFFF`
- `R01 = 0x00000001`
- `Carry = 0`
```asm
ADD R02, R00,R01
```

Expected Result
- `R02 = 0x80000000`
- `Carry = 0`

INT-003: ADD.C Carry-In
Initial State
- `R00 = 0xFFFFFFFF`
- `R01 = 0x00000001`
- `Carry = 0`
```asm
ADD R03, R01, R00
ADD.C R02, R02, 0
```
Expected Result
- `R02 == 0x00000001`
- `Carry == 0`


INT-004: SUB Borrow
Initial State
- `R00 = 0x00000003`
- `R01 = 0x00000005`
- `Carry = 0`
Instruction:
```asm
SUB R02, R00, R01
```
Expected Result
- `R02 == -2`
- `Carry == 1`


INT-005: SUB.C Borrow
Initial State
- `R00 = 0x00000003`
- `R01 = 0x00000005`
- `Carry = 0`
```asm 
SUB R03, R00, R01
SUB.C R02, R02, 0 
``` 
Expected Result
- `R02 == -1`
- `Carry = 0`


INT-006: SUB.C No Borrow
Initial State
- `R00 = 0x00000003`
- `R01 = 0x00000002`
- `R02 = 0x00000006`
- `Carry = 1`

```asm
SUB R03, R00, R01
SUB.C R02, R02,0 
```
Expected Result
- `R02 == 6`
- `Carry == 0`

###### INT-007: NEG Preserves Carry
Initial State

`R00 = 0x00000001`

`Carry =1`

Instruction:
```asm
NEG R00, R00
```
Expected Result
`R02 = 0xFFFFFFFF`
`Carry = 1`


Bitwise Logic
For INT-008 through INT-013, use these initial values:</span></p><ul><li><code dir="ltr">R00 = 0xF0F00F0F</code><span>\</span></li><li><code dir="ltr">R01 = 0x0FF00FF0</code><span>\</span></li></ul><div><div><div>
Test | Instruction word | Expected R02
-- | -- | --
INT-008: AND | 0x06020001 | 0x00F00F00
INT-009: NAND | 0x07020001 | 0xFF0FF0FF
INT-010: OR | 0x08020001 | 0xFFF00FFF
INT-011: NOR | 0x09020001 | 0x000FF000
INT-012: XOR | 0x0A020001 | 0xFF0000FF
INT-013: XNOR | 0x0B020001 | 0x00FFFF00

</div></div></div><!--EndFragment-->
</body>
</html>
##### INT-009: NOT
<p><strong>Initial State</strong></p>
<ul>
<li><code>R00 = 0xF0F00F0F</code><br>
</li>
</ul>
<p><strong>Instruction:</strong> <code>0x0C020000</code></p>
<p><strong>Expected Result</strong></p>
<ul>
<li><code>R02 = 0x0F0FF0F0</code><br>
</li>
</ul>
<h6 data-heading="Shifts and Rotations">Shifts and Rotations</h6>
<h6 data-heading="INT-002: SHL.C Carry-In and Carry-Out">INT-010: SHL.C Carry-In and Carry-Out</h6>
<p><strong>Initial State</strong></p>
<ul>
<li><code>R00 = 0x80000001</code><br>
</li>
<li><code>R01 = 0x00000001</code><br>
</li>
<li>Carry = <code>1</code><br>
</li>
</ul>
<p><strong>Instruction:</strong> <code>0x0E020001</code></p>
<p><strong>Expected Result</strong></p>
<ul>
<li><code>R02 = 0x00000003</code><br>
</li>
<li>Carry = <code>1</code><br>
</li>
</ul>
<h6 data-heading="INT-003: SHR.A Sign Extension">INT-011: SHR.A Sign Extension</h6>
<p><strong>Initial State</strong></p>
<ul>
<li><code>R00 = 0x80000000</code><br>
</li>
<li><code>R01 = 0x00000001</code><br>
</li>
<li>Carry = <code>1</code><br>
</li>
</ul>
<p><strong>Instruction:</strong> <code>0x11020001</code></p>
<p><strong>Expected Result</strong></p>
<ul>
<li><code>R02 = 0xC0000000</code><br>
</li>
<li>Carry remains <code>1</code><br>
</li>
</ul>
<h6 data-heading="Multiplication and Division">Multiplication and Division</h6>
<h6 data-heading="INT-012: MULL High and Low Results">INT-012: MULL High and Low Results</h6>
<p><strong>Initial State</strong></p>
<ul>
<li><code>R00 = 0xFFFFFFFF</code><br>
</li>
<li><code>R01 = 0x00000002</code><br>
</li>
</ul>
<p><strong>Instruction:</strong> <code>0x14020001</code></p>
<p><strong>Expected Result</strong></p>
<ul>
<li><code>R02 = 0xFFFFFFFE</code><br>
</li>
<li>Multiply register = <code>0x00000001</code><br>
</li>
</ul>
<h6 data-heading="INT-013: DIV Quotient and Remainder">INT-013: DIV Quotient and Remainder</h6>
<p><strong>Initial State</strong></p>
<ul>
<li><code>R00 = 0x00000011</code><br>
</li>
<li><code>R01 = 0x00000005</code><br>
</li>
</ul>
<p><strong>Instruction:</strong> <code>0x16020001</code></p>
<p><strong>Expected Result</strong></p>
<ul>
<li><code>R02 = 0x00000003</code><br>
</li>
<li>Divide register = <code>0x00000002</code><br>
</li>
</ul>
<h6 data-heading="INT-014: DIV by Zero">INT-014: DIV by Zero</h6>
<p><strong>Initial State</strong></p>
<ul>
<li><code>R00 = 0x12345678</code><br>
</li>
<li><code>R01 = 0x00000000</code><br>
</li>
<li><code>R02 = 0xABCDEF01</code><br>
</li>
<li>Divide register = <code>0x87654321</code><br>
</li>
</ul>
<p><strong>Instruction:</strong> <code>0x16020001</code></p>
<p><strong>Expected Result</strong></p>
<ul>
<li><code>R02 = 0xABCDEF01</code><br>
</li>
<li>Divide register = <code>0x87654321</code><br>
</li>
</ul>
<h5 data-heading="10.5.2 Floating point operations">10.5.2 Floating point operations</h5>
<h6 data-heading="FPU-001: I2F Positive Integer">FPU-001: I2F Positive Integer</h6>
<p><strong>Initial State</strong></p>
<ul>
<li><code>R00 = 0x0000002A</code> (signed integer 42)<br>
PC = <code>0x00000100</code></li>
</ul>
<p><strong>Instruction:</strong> <code>0x23020000</code></p>
<p><strong>Expected Result</strong></p>
<ul>
<li><code>R02 = 0x42280000</code> (42.0f)<br>
</li>
<li><code>PC = 0x00000101</code><br>
</li>
</ul>
<h6 data-heading="FPU-002: I2F Negative Integer">FPU-002: I2F Negative Integer</h6>
<p><strong>Initial State</strong></p>
<ul>
<li><code>R00 = 0xFFFFFFD6</code> (signed integer −42)<br>
PC = <code>0x00000100</code></li>
</ul>
<p><strong>Instruction:</strong> <code>0x29020000</code></p>
<p><strong>Expected Result</strong></p>
<ul>
<li><code>R02 = 0xC2280000</code> (−42.0f)<br>
</li>
<li><code>PC = 0x00000101</code><br>
</li>
</ul>
<h6 data-heading="FPU-003: Addition">FPU-003: Addition</h6>
<p><strong>Initial State</strong></p>
<ul>
<li><code>R00 = 0x3FC00000</code> (1.5f)<br>
</li>
<li><code>R01 = 0x40100000</code> (2.25f)<br>
</li>
</ul>
<p><strong>Instruction:</strong> <code>0x24020001</code></p>
<p><strong>Expected Result</strong></p>
<ul>
<li><code>R02 = 0x40700000</code> (3.75f)<br>
</li>
</ul>
<h6 data-heading="FPU-004: Subtraction">FPU-004: Subtraction</h6>
<p><strong>Initial State</strong></p>
<ul>
<li><code>R00 = 0x40100000</code> (2.25f)<br>
</li>
<li><code>R01 = 0x3FC00000</code> (1.5f)<br>
</li>
</ul>
<p><strong>Instruction:</strong> <code>0x25020001</code></p>
<p><strong>Expected Result</strong></p>
<ul>
<li><code>R02 = 0x3F400000</code> (0.75f)<br>
</li>
</ul>
<h6 data-heading="FPU-005: Multiplication">FPU-005: Multiplication</h6>
<p><strong>Initial State</strong></p>
<ul>
<li><code>R00 = 0x3FC00000</code> (1.5f)<br>
</li>
<li><code>R01 = 0x40000000</code> (2.0f)<br>
</li>
</ul>
<p><strong>Instruction:</strong> <code>0x26020001</code></p>
<p><strong>Expected Result</strong></p>
<ul>
<li><code>R02 = 0x40400000</code> (3.0f)<br>
</li>
</ul>
<h6 data-heading="FPU-006: Division">FPU-006: Division</h6>
<p><strong>Initial State</strong></p>
<ul>
<li><code>R00 = 0x40400000</code> (3.0f)<br>
</li>
<li><code>R01 = 0x40000000</code> (2.0f)<br>
</li>
</ul>
<p><strong>Instruction:</strong> <code>0x27020001</code></p>
<p><strong>Expected Result</strong></p>
<ul>
<li><code>R02 = 0x3FC00000</code> (1.5f)<br>
</li>
</ul>
<h6 data-heading="FPU-007: Division by Zero">FPU-007: Division by Zero</h6>
<p><strong>Initial State</strong></p>
<ul>
<li><code>R00 = 0x3F800000</code> (1.0f)<br>
</li>
<li><code>R01 = 0x00000000</code> (+0.0f)<br>
</li>
<li><code>R02 = 0x12345678</code><br>
</li>
</ul>
<p><strong>Instruction:</strong> <code>0x27020001</code></p>
<p><strong>Expected Result</strong></p>
<ul>
<li><code>R02 = 0x12345678</code> (unchanged)<br>
</li>
</ul>
<h6 data-heading="FPU-008: F2I Truncates Positive Fraction">FPU-008: F2I Truncates Positive Fraction</h6>
<p><strong>Initial State</strong></p>
<ul>
<li><code>R00 = 0x4079999A</code> (approximately 3.9f)<br>
</li>
</ul>
<p><strong>Instruction:</strong> <code>0x29020000</code></p>
<p><strong>Expected Result</strong></p>
<ul>
<li><code>R02 = 0x00000003</code><br>
</li>
</ul>
<h6 data-heading="FPU-009: F2I Truncates Negative Fraction">FPU-009: F2I Truncates Negative Fraction</h6>
<p><strong>Initial State</strong></p>
<ul>
<li><code>R00 = 0xC079999A</code> (approximately −3.9f)<br>
</li>
</ul>
<p><strong>Instruction:</strong> <code>0x29020000</code></p>
<p><strong>Expected Result</strong></p>
<ul>
<li><code>R02 = 0xFFFFFFFD</code> (−3)<br>
</li>
</ul>
<h6 data-heading="FPU-010: F2I NaN Input">FPU-010: F2I NaN Input</h6>
<p><strong>Initial State</strong></p>
<ul>
<li><code>R00 = 0x7FC00000</code> (quiet NaN)<br>
</li>
<li><code>R02 = 0x12345678</code><br>
</li>
</ul>
<p><strong>Instruction:</strong> <code>0x29020000</code></p>
<p><strong>Expected Result</strong></p>
<ul>
<li><code>R02 = 0x12345678</code> (unchanged)<br>
</li>
</ul>
<h6 data-heading="FPU-011: F2I Infinity Input">FPU-011: F2I Infinity Input</h6>
<p><strong>Initial State</strong></p>
<ul>
<li><code>R00 = 0x7F800000</code> (+infinity)<br>
</li>
<li><code>R02 = 0x12345678</code><br>
</li>
</ul>
<p><strong>Instruction:</strong> <code>0x29020000</code></p>
<p><strong>Expected Result</strong></p>
<ul>
<li><code>R02 = 0x12345678</code> (unchanged)<br>
</li>
</ul>
<h6 data-heading="FPU-012: F2I Out-of-Range Input">FPU-012: F2I Out-of-Range Input</h6>
<p><strong>Initial State</strong></p>
<ul>
<li><code>R00 = 0x4F000000</code> (2147483648.0f, outside signed 32-bit range)<br>
</li>
<li><code>R02 = 0x12345678</code><br>
</li>
</ul>
<p><strong>Instruction:</strong> <code>0x29020000</code></p>
<p><strong>Expected Result</strong></p>
<ul>
<li><code>R02 = 0x12345678</code> (unchanged)</li>
</ul>
<h5 data-heading="10.5.3 Memory Operations">10.5.3 Memory Operations</h5>
<h6 data-heading="MEM-001 — Register-Indirect Load">MEM-001 — Register-Indirect Load</h6>
<p><strong>Instruction:</strong> <code>0x1C000101</code></p>
<p><strong>Initial state</strong></p>
<ul>
<li><code>PC = 0x100</code><br>
</li>
<li><code>R01 = 0x200</code><br>
</li>
<li><code>R00 = 0x00000000</code><br>
</li>
<li><code>M[0x200] = 0x12345678</code><br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li><code>R00 = 0x12345678</code><br>
</li>
<li><code>PC = 0x101</code><br>
</li>
<li>Memory is unchanged.<br>
</li>
</ul>
<h6 data-heading="MEM-002 — Register-Indexed Load">MEM-002 — Register-Indexed Load</h6>
<p><strong>Instruction:</strong> <code>0x1C000102</code></p>
<p><strong>Initial state</strong></p>
<ul>
<li><code>PC = 0x100</code><br>
</li>
<li><code>R01 = 0x200</code><br>
</li>
<li><code>R02 = 0x00000003</code><br>
</li>
<li><code>R00 = 0</code><br>
</li>
<li><code>M[0x203] = 0xA1B2C3D4</code><br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>Effective address is <code>0x203</code>.<br>
</li>
<li><code>R00 = 0xA1B2C3D4</code><br>
</li>
<li><code>PC = 0x101</code><br>
</li>
</ul>
<h6 data-heading="MEM-003 — Immediate-Address Store">MEM-003 — Immediate-Address Store</h6>
<p><strong>Instruction words:</strong></p>
<ul>
<li>Base: <code>0x1D410010</code><br>
</li>
<li>Immediate: <code>0x12345678</code><br>
</li>
</ul>
<p><strong>Initial state</strong></p>
<ul>
<li><code>PC = 0x100</code><br>
</li>
<li><code>R01 = 0xCAFEBABE</code><br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li><code>M[0x12345678] = 0xCAFEBABE</code><br>
</li>
<li><code>PC = 0x102</code><br>
</li>
<li><code>R01</code> is unchanged.<br>
</li>
</ul>
<h6 data-heading="MEM-004 — PC-Indexed Load">MEM-004 — PC-Indexed Load</h6>
<p><strong>Instruction:</strong> <code>0x1C4A0024</code></p>
<p><strong>Initial state</strong></p>
<ul>
<li><code>PC = 0x100</code><br>
</li>
<li><code>R04 = 0x00000003</code><br>
</li>
<li><code>R0A = 0</code><br>
</li>
<li><code>M[0x103] = 0x87654321</code><br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>The PC-relative base is the address of the current instruction, <code>0x100</code>.<br>
</li>
<li>Effective address is <code>0x103</code>.<br>
</li>
<li><code>R0A = 0x87654321</code><br>
</li>
<li><code>PC = 0x101</code><br>
</li>
</ul>
<h6 data-heading="MEM-005 — Indexed-Indirect Store">MEM-005 — Indexed-Indirect Store</h6>
<p><strong>Instruction:</strong> <code>0x1D432102</code></p>
<p><strong>Initial state</strong></p>
<ul>
<li><code>PC = 0x100</code><br>
</li>
<li><code>R01 = 0x200</code><br>
</li>
<li><code>R02 = 0x00000004</code><br>
</li>
<li><code>R03 = 0xDEADBEEF</code><br>
</li>
<li><code>M[0x204] = 0x300</code><br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>First address: <code>EA1 = R01 + R02 = 0x204</code>.<br>
</li>
<li>Final address: <code>EA = M[0x204] = 0x300</code>.<br>
</li>
<li><code>M[0x300] = 0xDEADBEEF</code><br>
</li>
<li><code>PC = 0x101</code><br>
</li>
</ul>
<h6 data-heading="MEM-006 — L16 Store">MEM-006 — L16 Store</h6>
<p><strong>Instruction:</strong> <code>0x1D003112</code></p>
<p><strong>Initial state</strong></p>
<ul>
<li><code>PC = 0x100</code><br>
</li> 
<li><code>R02 = 0x0 </code><br>
</li>
</li>
<li><code>R01 = 0x200</code><br>
</li>
<li><code>R00 = 0x12345678</code><br>
</li>
<li><code>M[0x200] = 0xAABBCCDD</code><br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>The operation uses the <code>L16</code> access mode, selecting the low 16 bits.<br>
</li>
<li><code>M[0x200] = 0xAABB5678</code><br>
</li>
<li><code>PC = 0x101</code><br>
</li>
<li><code>R00</code> and <code>R01</code> are unchanged.</li>
</ul>
<h6 data-heading="MEM-007 — Super Update After Load">MEM-007 — Super Update After Load</h6>
<p><strong>Instruction:</strong> <code>0x180001C2</code></p>
<p><strong>Initial state</strong></p>
<ul>
<li><code>PC = 0x100</code><br>
</li>
<li><code>R01 = 0x200</code><br>
</li>
<li><code>R02 = 0x00000003</code><br>
</li>
<li><code>R00 = 0</code><br>
</li>
<li><code>M[0x200] = 0x13579BDF</code><br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>Effective address is the original <code>R01</code>, <code>0x200</code>.<br>
</li>
<li><code>R00 = 0x13579BDF</code><br>
</li>
<li><code>R01 = 0x203</code><br>
</li>
<li><code>PC = 0x101</code><br>
</li>
</ul>
<h6 data-heading="MEM-008 — Immediate-Indexed Store">MEM-008 — Immediate-Indexed Store</h6>
<p><strong>Instruction words:</strong></p>
<ul>
<li>Base: <code>0x1941C003</code><br>
</li>
<li>Immediate: <code>0x12345678</code><br>
</li>
</ul>
<p><strong>Initial state</strong></p>
<ul>
<li><code>PC = 0x100</code><br>
</li>
<li><code>R01 = 0x200</code><br>
</li>
<li><code>R03 = 0xA5A5A5A5</code><br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>Effective address is <code>R01 + sign_extend(0x12345678)</code> using 32-bit signed addition.<br>
</li>
<li>The word at that effective address becomes <code>0xA5A5A5A5</code>.<br>
</li>
<li><code>PC = 0x102</code><br>
</li>
<li><code>R01</code> and <code>R03</code> are unchanged.<br>
</li>
</ul>
<h6 data-heading="MEM-009 — Store-to-Subsequent-Load Visibility">MEM-009 — Store-to-Subsequent-Load Visibility</h6>
<p><strong>Setup</strong></p>
<ol>
<li>Arrange for a CPU store to complete at address <code>0x200</code>, writing <code>0x11223344</code>.</li>
<li>After that store has completed, arrange for a subsequent read of address <code>0x200</code> by the CPU, DMA, or VU.</li>
<li>Ensure the read is ordered after the completed store, rather than simultaneous or contending with it.</li>
</ol>
<p><strong>Expected result</strong></p>
<ul>
<li>The subsequent read observes <code>0x11223344</code>.<br>
</li>
</ul>
<p>The test harness must establish the required ordering and verify the read result. It must not assume a particular arbitration policy or cache implementation.</p>
<h6 data-heading="MEM-010 — Store-to-Subsequent-Instruction-Fetch Visibility">MEM-010 — Store-to-Subsequent-Instruction-Fetch Visibility</h6>
<p><strong>Setup</strong></p>
<ol>
<li>Arrange for a CPU, DMA, or VU store to complete at an address containing an instruction word.</li>
<li>Ensure a subsequent instruction fetch reads that address after the store has completed.</li>
<li>Use a valid instruction encoding for the written word so the test can observe its execution.</li>
</ol>
<p><strong>Expected result</strong></p>
<ul>
<li>The subsequent instruction fetch observes the completed store's value.<br>
</li>
<li>The CPU behaves according to the instruction encoded by that value.<br>
</li>
</ul>
<p>The test harness must control execution so the fetch occurs after the store completes. No particular cache or arbitration implementation is required.</p>
<h6 data-heading="MEM-011 — Bounceback Bank Restoration">MEM-011 — Bounceback Bank Restoration</h6>
<p><strong>Instruction:</strong> <code>0x7F000101</code></p>
<p><strong>Initial state</strong></p>
<ul>
<li><code>PC = 0x100</code><br>
</li>
<li>Set the current data bank to a known bank, <code>B_ORIG</code>.<br>
</li>
<li>Set <code>R3F</code> to a different valid bank, <code>B_TARGET</code>.<br>
</li>
<li>Set <code>R01 = 0x200</code>.<br>
</li>
<li>Set <code>M[B_TARGET:0x200] = 0x12345678</code>.<br>
</li>
<li>Set <code>R00 = 0</code>.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>The load reads from <code>B_TARGET:0x200</code>.<br>
</li>
<li><code>R00 = 0x12345678</code>.<br>
</li>
<li>The current data bank is restored to <code>B_ORIG</code>.<br>
</li>
<li><code>PC = 0x101</code>.<br>
</li>
</ul>
<p>Use a successful memory access for this test; failure behavior remains unspecified by the ISA.</p>
<h5 data-heading="10.5.4 control flow">10.5.4 control flow</h5>
<h6 data-heading="CTL-001 — STJ Register Target">CTL-001 — STJ Register Target</h6>
<p><strong>Instruction:</strong> <code>0x1A010000</code></p>
<p><strong>Initial state</strong></p>
<ul>
<li><code>PC = 0x100</code><br>
</li>
<li><code>R01 = 0x12345678</code><br>
</li>
<li><code>JR</code> initialized to zero.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li><code>JR</code> receives the target specified by <code>R01</code>, using the architecture's extended-address rules.<br>
</li>
<li><code>PC</code> advances to <code>0x101</code>.<br>
</li>
</ul>
<h6 data-heading="CTL-002 — STJ Immediate Target">CTL-002 — STJ Immediate Target</h6>
<p><strong>Instruction words</strong></p>
<ul>
<li>Base: <code>0x1A400000</code><br>
</li>
<li>Immediate: <code>0x12345678</code><br>
</li>
</ul>
<p><strong>Initial state</strong></p>
<ul>
<li><code>PC = 0x100</code><br>
</li>
<li><code>JR</code> initialized to zero.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li><code>JR</code> receives the immediate target, using the architecture's extended-address rules.<br>
</li>
<li><code>PC = 0x102</code>.<br>
</li>
</ul>
<h6 data-heading="CTL-003 — STJ PC Target">CTL-003 — STJ PC Target</h6>
<p><strong>Instruction:</strong> <code>0x1A800000</code></p>
<p><strong>Initial state</strong></p>
<ul>
<li><code>PC = 0x100</code><br>
</li>
<li><code>JR</code> initialized to zero.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li><code>JR</code> receives the address of the current instruction, as specified by the <code>PC</code> base mode.<br>
</li>
<li><code>PC = 0x101</code>.<br>
</li>
</ul>
<h6 data-heading="CTL-004 — STJ Short Pointer, Positive Offset">CTL-004 — STJ Short Pointer, Positive Offset</h6>
<p><strong>Instruction:</strong> <code>0x1D000013</code></p>
<p><strong>Initial state</strong></p>
<ul>
<li><code>PC = 0x100</code><br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>
<p>The signed 16-bit short-pointer offset is <code>+19</code>.<br>
<code>JR</code> receives the calculated target <code>0x113</code>, with the appropriate extended-address bank.</p>
</li>
<li>
<p>The calculated target is relative to the current instruction address: <code>0x100 + 19 = 0x113</code>.<br>
</p>
</li>
<li>
<p><code>PC</code> advances according to normal instruction completion.<br>
</p>
</li>
</ul>
<h6 data-heading="CTL-005 — STJ Short Pointer, Negative Offset">CTL-005 — STJ Short Pointer, Negative Offset</h6>
<p><strong>Instruction:</strong> <code>0x1D00FFFF</code></p>
<p><strong>Initial state</strong></p>
<ul>
<li><code>PC = 0x100</code><br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>The signed 16-bit short-pointer offset is <code>-1</code>.<br>
</li>
<li>The calculated target is relative to the current instruction address: <code>0x100 - 1 = 0xFF</code>.<br>
<code>JR</code> receives the calculated target <code>0xFF</code>, with the appropriate extended-address bank.</li>
<li><code>PC</code> advances according to normal instruction completion.<br>
</li>
</ul>
<h6 data-heading="CTL-006 — CAL Immediate Target and Return Address">CTL-006 — CAL Immediate Target and Return Address</h6>
<p><strong>Instruction words</strong></p>
<ul>
<li>Base: <code>0x1F400000</code><br>
</li>
<li>Immediate: <code>0x12345678</code><br>
</li>
</ul>
<p><strong>Initial state</strong></p>
<ul>
<li><code>PC = 0x100</code><br>
</li>
<li>Call stack initialized to a known state.<br>
</li>
<li><code>JR</code> initialized to zero.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>The call target is calculated from the immediate operand.<br>
</li>
<li>The return address saved by <code>CAL</code> is the full 64-bit extended address of the instruction following <code>CAL</code>, including its immediate word.<br>
</li>
<li>The saved return address corresponds to <code>PC = 0x102</code> in the current program bank.<br>
</li>
</ul>
<h6 data-heading="CTL-007 — CAL Register Target">CTL-007 — CAL Register Target</h6>
<p><strong>Instruction:</strong> <code>0x1F010000</code></p>
<p><strong>Initial state</strong></p>
<ul>
<li><code>PC = 0x100</code><br>
</li>
<li><code>R01 = 0x200</code><br>
</li>
<li>Call stack initialized to a known state.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>The call target is calculated from <code>R01</code>.<br>
</li>
<li>The full 64-bit extended return address of the instruction following <code>CAL</code> is saved.<br>
</li>
<li>The call proceeds to the calculated target.<br>
</li>
</ul>
<h6 data-heading="CTL-008 — Return to Saved Address">CTL-008 — Return to Saved Address</h6>
<p><strong>Setup</strong></p>
<ol>
<li>Execute a successful <code>CAL</code> from a known extended program address.</li>
<li>Execute <code>RET</code> at the call target.</li>
</ol>
<p><strong>Expected result</strong></p>
<ul>
<li>Execution resumes at the full extended return address saved by <code>CAL</code>.<br>
</li>
<li>The return must preserve the program bank as well as the 32-bit PC component.<br>
</li>
</ul>
<h6 data-heading="CTL-009 — Jxx Unconditional Jump">CTL-009 — Jxx Unconditional Jump</h6>
<p><strong>Setup</strong></p>
<ul>
<li>Initialize <code>JR</code> to a known valid target.<br>
</li>
<li>Execute the <code>JMP</code> condition.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>The branch is taken unconditionally.<br>
</li>
<li>Execution transfers to the target held in <code>JR</code>.<br>
</li>
</ul>
<h6 data-heading="CTL-010 — Jxx Signed Comparison">CTL-010 — Jxx Signed Comparison</h6>
<p><strong>Setup</strong></p>
<ul>
<li>Execute <code>JLT X,Y</code> with signed 32-bit operands where <code>X &#x3C; Y</code>.<br>
</li>
<li>Repeat with operands where <code>X >= Y</code>.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>The first case takes the branch.<br>
</li>
<li>The second case does not take the branch.<br>
</li>
</ul>
<h6 data-heading="CTL-011 — Jxx Unsigned Comparison">CTL-011 — Jxx Unsigned Comparison</h6>
<p><strong>Setup</strong></p>
<ul>
<li>Execute <code>JLT.U X,Y</code> with <code>X = 0xFFFFFFFF</code> and <code>Y = 1</code>.<br>
</li>
<li>Repeat with <code>X = 0</code> and <code>Y = 1</code>.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>The first case does not take the branch.<br>
</li>
<li>The second case takes the branch.<br>
</li>
</ul>
<h6 data-heading="CTL-012 — Jxx Carry Conditions">CTL-012 — Jxx Carry Conditions</h6>
<p><strong>Setup</strong></p>
<ul>
<li>Execute <code>JCC</code> with Carry clear, then with Carry set.<br>
</li>
<li>Execute <code>JCS</code> with Carry set, then with Carry clear.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li><code>JCC</code> branches exactly when Carry is clear.<br>
</li>
<li><code>JCS</code> branches exactly when Carry is set.<br>
</li>
</ul>
<h6 data-heading="CTL-013 — Jxx Float Validity Conditions">CTL-013 — Jxx Float Validity Conditions</h6>
<p><strong>Setup</strong></p>
<ul>
<li>Test <code>JVF</code> with a finite value, infinity, and NaN.<br>
</li>
<li>Test <code>JFN</code> with a finite value, infinity, and NaN.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li><code>JVF</code> branches for values that are not NaN.<br>
</li>
<li><code>JFN</code> branches for values that are neither NaN nor positive or negative infinity.<br>
</li>
</ul>
<h6 data-heading="CTL-014 — Jxx Equality and Inequality">CTL-014 — Jxx Equality and Inequality</h6>
<p><strong>Setup</strong></p>
<ul>
<li>Test <code>JEQ</code> with equal and unequal operands.<br>
</li>
<li>Test <code>JNE</code> with equal and unequal operands.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li><code>JEQ</code> branches exactly when its operands compare equal.<br>
</li>
<li><code>JNE</code> branches exactly when its operands compare unequal.</li>
</ul>
<h5 data-heading="10.5.5 Interrupts">10.5.5 Interrupts</h5>
<h6 data-heading="IRQ-001 — Single Interrupt Acceptance">IRQ-001 — Single Interrupt Acceptance</h6>
<p><strong>Initial state</strong></p>
<ul>
<li>No interrupt is currently being handled.<br>
</li>
<li>Configure one channel with a valid IVR bank and base.<br>
</li>
<li>Assert that channel's ping.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>The CPU accepts the interrupt.<br>
</li>
<li>The channel's interrupted flag is set.<br>
</li>
<li>Execution transfers to the address configured by the channel's IVR.<br>
</li>
</ul>
<h6 data-heading="IRQ-002 — Lowest-ID Priority">IRQ-002 — Lowest-ID Priority</h6>
<p><strong>Initial state</strong></p>
<ul>
<li>No interrupt is currently being handled.<br>
</li>
<li>Configure two channels with valid, distinct handlers.<br>
</li>
<li>Assert both channels before the CPU checks for interrupts.<br>
</li>
<li>Use channel IDs where channel A has a lower ID than channel B.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>Channel A is accepted first.<br>
</li>
<li>Channel B does not interrupt while the CPU is handling channel A's interrupt.<br>
</li>
</ul>
<h6 data-heading="IRQ-003 — Interrupts Do Not Nest">IRQ-003 — Interrupts Do Not Nest</h6>
<p><strong>Initial state</strong></p>
<ul>
<li>Accept an interrupt from one channel.<br>
</li>
<li>While its handler is executing, assert ping on a different channel.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>The second interrupt is not accepted before <code>IRET</code>.<br>
</li>
<li>The CPU continues handling the first interrupt.<br>
</li>
</ul>
<h6 data-heading="IRQ-004 — Return to the Interrupted Instruction">IRQ-004 — Return to the Interrupted Instruction</h6>
<p><strong>Initial state</strong></p>
<ul>
<li>Place a known instruction at the address that would execute next.<br>
</li>
<li>Arrange for an interrupt to be accepted immediately before that instruction executes.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>The saved PC identifies the instruction that would otherwise have executed.<br>
</li>
<li>After <code>IRET</code>, execution resumes at that instruction.<br>
</li>
</ul>
<h6 data-heading="IRQ-005 — CPU State Restoration">IRQ-005 — CPU State Restoration</h6>
<p><strong>Initial state</strong></p>
<ul>
<li>Initialize relevant CPU state to known values.<br>
</li>
<li>Accept an interrupt.<br>
</li>
<li>Have the handler modify ordinary CPU state that is saved by the interrupt mechanism.<br>
</li>
<li>Execute <code>IRET</code>.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>All saved CPU state is restored to its pre-interrupt values.<br>
</li>
<li>Execution resumes at the saved PC.<br>
</li>
</ul>
<h6 data-heading="IRQ-006 — IVR Registers Are Not Automatically Saved">IRQ-006 — IVR Registers Are Not Automatically Saved</h6>
<p><strong>Initial state</strong></p>
<ul>
<li>Initialize an IVR to a known value.<br>
</li>
<li>Accept an interrupt.<br>
</li>
<li>Modify an IVR during the handler.<br>
</li>
<li>Execute <code>IRET</code>.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>The IVR is not restored automatically as part of the saved CPU state.<br>
</li>
<li>Its post-handler value remains in effect unless handler software explicitly restores it.<br>
</li>
</ul>
<h6 data-heading="IRQ-007 — Accelerator Registers Are Not Automatically Saved">IRQ-007 — Accelerator Registers Are Not Automatically Saved</h6>
<p><strong>Initial state</strong></p>
<ul>
<li>Initialize accelerator registers to known values.<br>
</li>
<li>Accept an interrupt.<br>
</li>
<li>Modify an accelerator register during the handler.<br>
</li>
<li>Execute <code>IRET</code>.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>Accelerator registers are not restored automatically as part of the saved CPU state.<br>
</li>
<li>Their post-handler values remain in effect unless handler software explicitly restores them.<br>
</li>
</ul>
<h6 data-heading="IRQ-008 — Held-High Ping Reasserts After IRET">IRQ-008 — Held-High Ping Reasserts After IRET</h6>
<p><strong>Initial state</strong></p>
<ul>
<li>Assert ping on one channel.<br>
</li>
<li>Accept that interrupt.<br>
</li>
<li>Keep ping asserted throughout the handler.<br>
</li>
<li>Execute <code>IRET</code>.<br>
</li>
<li>Do not assert any higher-priority interrupt.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>The same channel can interrupt again after <code>IRET</code>.<br>
</li>
<li>The held-high ping is not treated as automatically deasserted.<br>
</li>
</ul>
<h6 data-heading="IRQ-009 — Deasserted Ping Does Not Reassert">IRQ-009 — Deasserted Ping Does Not Reassert</h6>
<p><strong>Initial state</strong></p>
<ul>
<li>Accept an interrupt.<br>
</li>
<li>Deassert the channel's ping before executing <code>IRET</code>.<br>
</li>
<li>Ensure no other channel is asserting an interrupt.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>The deasserted channel does not trigger another interrupt after <code>IRET</code>.<br>
</li>
</ul>
<h6 data-heading="IRQ-010 — Interrupt State Storage Survives Until IRET">IRQ-010 — Interrupt State Storage Survives Until IRET</h6>
<p><strong>Initial state</strong></p>
<ul>
<li>Accept an interrupt.<br>
</li>
<li>Have the handler execute instructions and modify ordinary CPU state.<br>
</li>
<li>Execute <code>IRET</code>.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>The interrupt mechanism's saved state remains available and unmodified until restoration.<br>
</li>
<li>The pre-interrupt CPU state is restored as specified.<br>
</li>
</ul>
<h6 data-heading="IRQ-011 — All Interrupted Flags Clear on IRET">IRQ-011 — All Interrupted Flags Clear on IRET</h6>
<p><strong>Initial state</strong></p>
<ul>
<li>Arrange for interrupted flags to be set on channels as permitted by the implementation's interrupt mechanism.<br>
</li>
<li>Execute <code>IRET</code>.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>All interrupted flags are cleared by <code>IRET</code>.<br>
</li>
</ul>
<p><strong>Note:</strong> This test must respect the architecture's non-nesting rule. It must not assume that multiple interrupts can be accepted during one handler.</p>
<h5 data-heading="10.5.6 DMA">10.5.6 DMA</h5>
<h6 data-heading="DMA-001 — Single-Word Transfer">DMA-001 — Single-Word Transfer</h6>
<p><strong>Setup</strong></p>
<ul>
<li>Set source and destination banks and bases to identify a source word and a destination word.<br>
</li>
<li>Set source and destination strides to zero.<br>
</li>
<li>Set count to one.<br>
</li>
<li>Place <code>0x12345678</code> at the source address.<br>
</li>
<li>Start DMA with the configured destination, source, and count.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>The destination word becomes <code>0x12345678</code>.<br>
</li>
<li>The operation completes.<br>
</li>
</ul>
<h6 data-heading="DMA-002 — Multi-Word Transfer with Unit Strides">DMA-002 — Multi-Word Transfer with Unit Strides</h6>
<p><strong>Setup</strong></p>
<ul>
<li>Configure source and destination banks and bases.<br>
</li>
<li>Set both strides to <code>+1</code>.<br>
</li>
<li>Set count to four.<br>
</li>
<li>Initialize source words with <code>0x11111111</code>, <code>0x22222222</code>, <code>0x33333333</code>, and <code>0x44444444</code>.<br>
</li>
<li>Start DMA.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>The four destination words contain those values in order.<br>
</li>
<li>The operation completes.<br>
</li>
</ul>
<h6 data-heading="DMA-003 — Signed Strides">DMA-003 — Signed Strides</h6>
<p><strong>Setup</strong></p>
<ul>
<li>Configure source and destination bases to the highest-addressed word of their respective four-word regions.<br>
</li>
<li>Set both strides to <code>-1</code>.<br>
</li>
<li>Set count to four.<br>
</li>
<li>Initialize the source words with distinct values.<br>
</li>
<li>Start DMA.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>Source and destination addresses advance by one word in the negative direction for each element.<br>
</li>
<li>The destination region receives the source values in the corresponding transfer order.<br>
</li>
<li>The operation completes.<br>
</li>
</ul>
<h6 data-heading="DMA-004 — Overlapping Transfer Uses memmove Semantics">DMA-004 — Overlapping Transfer Uses memmove Semantics</h6>
<p><strong>Setup</strong></p>
<ul>
<li>Place distinct values in a source region that overlaps the destination region.<br>
</li>
<li>Configure source and destination bases and strides to create an overlapping transfer.<br>
</li>
<li>Set count to the number of words to transfer.<br>
</li>
<li>Start DMA.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>All source words are read before any destination writes occur.<br>
</li>
<li>The resulting destination contents match word-based <code>memmove</code> semantics, including for non-unit or negative strides.<br>
</li>
</ul>
<h6 data-heading="DMA-005 — Zero Count">DMA-005 — Zero Count</h6>
<p><strong>Setup</strong></p>
<ul>
<li>Configure valid source and destination banks and bases.<br>
</li>
<li>Set count to zero.<br>
</li>
<li>Start DMA.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>The job completes immediately.<br>
</li>
<li>No source words are read and no destination words are written.<br>
</li>
</ul>
<h6 data-heading="DMA-006 — GETCOUNT Reports Words Not Yet Read">DMA-006 — GETCOUNT Reports Words Not Yet Read</h6>
<p><strong>Setup</strong></p>
<ul>
<li>Start a DMA operation with a nonzero count.<br>
</li>
<li>Read <code>DMA.GETCOUNT</code> during the transfer and again after completion.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>The returned value represents the number of source words not yet read.<br>
</li>
<li>Once all source words have been read, the count reaches zero, even if destination writes remain pending.<br>
</li>
<li>After completion, the count is zero.<br>
</li>
</ul>
<h6 data-heading="DMA-007 — CPU Executes While DMA Is Active">DMA-007 — CPU Executes While DMA Is Active</h6>
<p><strong>Setup</strong></p>
<ul>
<li>Start a DMA operation that overlaps CPU execution.<br>
</li>
<li>Execute independent CPU instructions while DMA operates.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>The CPU continues executing while DMA is in progress.<br>
</li>
</ul>
<h6 data-heading="DMA-008 — Completed DMA Write Is Visible to a Subsequent Read">DMA-008 — Completed DMA Write Is Visible to a Subsequent Read</h6>
<p><strong>Setup</strong></p>
<ul>
<li>Arrange for DMA to complete a write to a known address.<br>
</li>
<li>Perform a subsequent read from that address, ordered after the completed write.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>The subsequent read observes the completed DMA write, consistent with Section 4.5.</li>
</ul>
<h5 data-heading="10.5.7 Vector Unit">10.5.7 Vector Unit</h5>
<h6 data-heading="VU-001 — Element Address Calculation">VU-001 — Element Address Calculation</h6>
<p><strong>Setup</strong></p>
<ul>
<li>Set <code>BASE</code> to a known address.<br>
</li>
<li>Set <code>STRIDE</code> to <code>+2</code>.<br>
</li>
<li>Set <code>COUNT</code> to four.<br>
</li>
<li>Initialize memory at <code>BASE</code>, <code>BASE + 2</code>, <code>BASE + 4</code>, and <code>BASE + 6</code> with distinct values.<br>
</li>
<li>Configure a valid operation and start it.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>Element addresses are calculated as <code>BASE + (i × STRIDE)</code>, with <code>i</code> starting at zero.<br>
</li>
<li>The operation processes up to <code>min(capacity, count)</code> elements.<br>
</li>
</ul>
<h6 data-heading="VU-002 — Negative Stride">VU-002 — Negative Stride</h6>
<p><strong>Setup</strong></p>
<ul>
<li>Set <code>BASE</code> to the highest-addressed word of a four-word region.<br>
</li>
<li>Set <code>STRIDE</code> to <code>-1</code>.<br>
</li>
<li>Set <code>COUNT</code> to four.<br>
</li>
<li>Initialize the four words with distinct values.<br>
</li>
<li>Configure and start a valid operation.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>Element addresses descend by one word per element.<br>
</li>
<li>The operation processes elements in the specified address order, up to <code>min(capacity, count)</code> elements.<br>
</li>
</ul>
<h6 data-heading="VU-003 — Minimum Operation Set">VU-003 — Minimum Operation Set</h6>
<p>Run an independent test for each required operation: <code>ADD</code>, <code>SUB</code>, <code>MUL</code>, <code>AND</code>, <code>OR</code>, <code>XOR</code>, <code>SHL</code>, and <code>SHR</code>.</p>
<p><strong>Setup</strong></p>
<ul>
<li>Configure the selected operation with known input values.<br>
</li>
<li>Use <code>LDVA</code> to load the vector accumulator.<br>
</li>
<li>Configure memory operands and use <code>GO</code>.<br>
</li>
<li>Choose values that make each expected result unambiguous.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>Each operation produces the expected 32-bit result for every processed element.<br>
</li>
<li>Arithmetic results wrap at 32 bits.<br>
</li>
<li><code>SHL</code> and <code>SHR</code> are logical shifts.<br>
</li>
<li>Shift amounts are reduced modulo 32.<br>
</li>
<li>All eight operations are supported regardless of the implementation's vector capacity.<br>
</li>
</ul>
<h6 data-heading="VU-004 — LDVA Loads the Vector Accumulator">VU-004 — LDVA Loads the Vector Accumulator</h6>
<p><strong>Setup</strong></p>
<ul>
<li>Configure <code>BASE</code>, <code>BANK</code>, <code>STRIDE</code>, and <code>COUNT</code>.<br>
</li>
<li>Initialize the addressed memory elements with distinct values.<br>
</li>
<li>Execute <code>LDVA</code>.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>The accumulator receives the addressed values in element order.<br>
</li>
<li>The number of elements loaded is <code>min(capacity, count)</code>.<br>
</li>
</ul>
<h6 data-heading="VU-005 — GO Updates Accumulator but Does Not Write Memory">VU-005 — GO Updates Accumulator but Does Not Write Memory</h6>
<p><strong>Setup</strong></p>
<ul>
<li>Initialize accumulator elements to known values.<br>
</li>
<li>Initialize corresponding memory elements to distinct values.<br>
</li>
<li>Configure an operation and execute <code>GO</code>.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>Memory supplies the left-hand operand.<br>
</li>
<li>The vector accumulator supplies the right-hand operand.<br>
</li>
<li>Results are written back to the vector accumulator.<br>
</li>
<li><code>GO</code> does not write results to memory.<br>
</li>
</ul>
<h6 data-heading="VU-006 — STVA Stores the Vector Accumulator">VU-006 — STVA Stores the Vector Accumulator</h6>
<p><strong>Setup</strong></p>
<ul>
<li>Initialize accumulator elements to distinct known values.<br>
</li>
<li>Configure <code>BASE</code>, <code>BANK</code>, <code>STRIDE</code>, and <code>COUNT</code>.<br>
</li>
<li>Execute <code>STVA</code>.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>Accumulator values are written to the addressed memory elements in element order.<br>
</li>
<li>The number of elements stored is <code>min(capacity, count)</code>.<br>
</li>
</ul>
<h6 data-heading="VU-007 — Capacity Limits the Number of Elements">VU-007 — Capacity Limits the Number of Elements</h6>
<p><strong>Setup</strong></p>
<ul>
<li>Use an implementation whose vector capacity is known to the test harness.<br>
</li>
<li>Set <code>COUNT</code> to a value greater than that capacity.<br>
</li>
<li>Initialize all potentially addressed memory words with distinct values.<br>
</li>
<li>Run a valid operation.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>No operation processes more elements than the implementation's capacity.<br>
</li>
<li>The number processed is <code>min(capacity, count)</code>.<br>
</li>
</ul>
<h6 data-heading="VU-008 — GO Busy Status">VU-008 — GO Busy Status</h6>
<p><strong>Setup</strong></p>
<ul>
<li>Start a VU operation with a nonzero workload.<br>
</li>
<li>Poll <code>GETGO</code> during execution and after completion.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>Bit 0 is set while the VU is busy.<br>
</li>
<li>Bit 0 clears after all elements have completed.<br>
</li>
</ul>
<h6 data-heading="VU-009 — New Orders While Busy Are Ignored">VU-009 — New Orders While Busy Are Ignored</h6>
<p><strong>Setup</strong></p>
<ul>
<li>Start a VU operation.<br>
</li>
<li>While it is active, issue another VU order other than <code>GETGO</code>.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>The new order is ignored.<br>
</li>
<li>The original operation continues according to its configured parameters.<br>
</li>
<li><code>GETGO</code> remains available while the VU is busy.<br>
</li>
</ul>
<h6 data-heading="VU-010 — CPU Executes While VU Is Active">VU-010 — CPU Executes While VU Is Active</h6>
<p><strong>Setup</strong></p>
<ul>
<li>Start a VU operation that overlaps CPU execution.<br>
</li>
<li>Execute independent CPU instructions while the VU operates.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>The CPU continues executing while the VU operation is in progress.<br>
</li>
</ul>
<h6 data-heading="VU-011 — Completed VU Write Is Visible to a Subsequent Read">VU-011 — Completed VU Write Is Visible to a Subsequent Read</h6>
<p><strong>Setup</strong></p>
<ul>
<li>Arrange for the VU to complete a write to a known address, for example through <code>STVA</code>.<br>
</li>
<li>Perform a subsequent read from that address, ordered after the completed write.<br>
</li>
</ul>
<p><strong>Expected result</strong></p>
<ul>
<li>The subsequent read observes the completed VU write, consistent with Section 4.5.</li>
</ul><!--EndFragment-->
</body>
</html>