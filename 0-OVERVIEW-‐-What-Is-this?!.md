
#### 0.0 Main overview
Note: RR32, RR32X, and other variations may be used interchangeably. They all refer to the same architecture
RR32X is a RISC/CISC Hybrid von Neumann general-purpose processor, featuring 32-bit words, as implied by the designation RR32.
it's primary principles are based around making it easy for the programmer to use, while still being capable of serious workloads. 
#### 0.1 Definitions
for the purposes of this architecture, here are the important definitions:
**WORD** - One Addressable unit of memory (Here, 32 bits)
**BANK** - One fixed-size division of the RR32's total address space. All banks are the same size
**ADDRESS**: An integer that refers to a specific word in memory
**WIDTH** - the number of bits something is
**OPERAND** - an individual input to something
**RESULT** - the output of something
**Extended Address** - A complete bank/base pair
**Instruction word** - a word belonging to an instruction
**immediate** - a word encoding a constant
**zero-extend** - widening a value by filling the missing bits with 0
**sign-extend** - widen a value with bits according to it's sign. 
**truncate** -To reduce a value's width by discarding bits outside the retained width.
**unallocated opcode** - an opcode not yet allocated to a function. 
**Implementation-defined** - left for an implementation to decide. 
**Base** - the low 32 bits of an extended address
#### 0.2 "Something's missing!"
If this document does not specify an aspect of the architecture, that aspect is implementation-defined. Implementations MUST document such behavior where it affects program correctness or interoperability.

An implementation-defined aspect may also be explicitly identified as such in this document. Where applicable, the document specifies the permitted range of implementation freedom.

Programs MUST NOT rely on implementation-defined behavior unless they are intended for the implementation in question. All other behavior specified by this document MUST be consistent with the requirements of the architecture.

Unallocated opcodes MUST be treated as NOP instructions (Unless your implementation allocates them a function). They MUST NOT cause an illegal-instruction exception solely because the opcode is unallocated.
Unallocated opcodes MAY have imm32, much like the rest of the opcode system.
#### 0.3 RR16X Compatibility:
RR32 is not expected to be binary-compatible with RR16X. 
#### 0.4 Conformance and extensions
An implementation is **RR32-compliant** if it satisfies all mandatory requirements of this specification.

An implementation MUST NOT alter the defined behavior of any instruction, register, or architectural mechanism specified by the base architecture.

An implementation MAY provide extensions that allocate currently unallocated opcodes or add additional hardware functionality, provided that those extensions do not violate base architectural requirements.

Extensions MUST document their behavior, compatibility requirements, and any architectural resources they allocate or modify.

Because unallocated opcodes are NOPs under the base architecture, software MUST NOT assume that an unallocated opcode has extension-specific behavior unless the relevant extension is known to be supported.

Implementations SHOULD provide a documented means for software to determine which optional features and extensions are supported. The mechanism used for feature discovery is implementation-defined unless specified by an applicable platform standard.

An implementation MAY document implementation-defined behavior more precisely, but MUST NOT contradict any behavior explicitly mandated by this specification.

Extensions SHOULD use a documented identification and versioning scheme to reduce conflicts between independently developed extensions.