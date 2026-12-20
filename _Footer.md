The first byte tells us what operands to expect. 
If this opcode has no operands, the instruction stops here
If this opcode needs one operand:
and it is D:
Consume the next byte, then that's the end of the instruction
and it is X or Y:
if the next byte is 0xFF, consume the following four bytes as an immediate, then the instruction ends.
IMPORTANT: Use big-endian byte ordering! 
If the next byte is not 0xFF, consume it as a register ID and the instruction ends there. 

If this opcode has more than one operand, use the destination's width to decide immediate size
(W08) - 1 byte
(L16),(H16),(W16) - 2 bytes
{W32) - 4 bytes
64-bit mode only: 
(W64) - 8 bytes (Special case)
if the first source byte is 0xFF and we are using the (W64) access width, consume the next 8 bytes as an immediate. If the second source also uses 0xFF, read it as R3F(W64)  instead of imm64. 
Otherwise, if source X or Y byte has value 0xFF, use the above table to figure out how many bytes the immediate is. Otherwise, consume it as a register ID/Width combo.