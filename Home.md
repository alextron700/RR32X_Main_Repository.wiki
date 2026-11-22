Welcome to the RR32X_Main_Repository wiki!
#### RR32X Mk.9.1- Documentation.

Full formal name: Revoltech "Redstone" 32-bit Series Extended CPU (Mark 9.1 Specification) 



RR32X Mk.9 is a 32-bit CPU designed to be an upgrade over it's predecessor. As such, it will have both new and returning capabilities. 

## Contents:
#### 0 OVERVIEW, WHAT IS THIS?!
- 0.0 Main overview
- 0.1 Definitions
- 0.2 "Something's missing!"
- 0.3 RR16X Compatibility:
- 0.4 Conformance and extensions
#### 1 REGISTERS: RR32's inventory
- 1.0 General purpose registers
- 1.1 Special purpose registers
- 1.2 Address calculation and reset state
#### 2 INSTRUCTION ENCODING: THE NUMBERS, MASON
- 2.0 Main Encoding
- 2.1 Mixed-width arithmetic
#### 3 INSTRUCTION SET: You want me to do what now?
- 3.0 Basic Opcodes
- 3.1 Advanced opcodes
- 3.2 Special-case opcodes
- 3.3 FPU MK.1 (Minimum Floating point instruction set) Opcodes
- 3.4 DMA Mk.2 Opcodes
- 3.5 Vector Unit Mk.3 Opcodes
- 3.6 Important Extras
- 3.7 Special case LDM
- 3.8 Special case STM
- 3.9 Unallocated Opcodes
#### 4 LDM, STM: Yes, that combination is legal
- 4.0 Overview
- 4.1 Bank modes
- 4.2 Base modes
- 4.3 Access modes
- 4.4 Extra modes
- 4.5 Memory Ordering and Visibility
#### 5 STJ, CAL, RET, Jxx: The four musketeers of RR32's control flow
- 5.0 BASE MODES
- 5.1 OFFSET MODES
- 5.2 Jxx conditions
#### 6 DMA Mk.2 AND VU Mk.3: Medic, delete this workload
- 6.0 DMA Mk.2
- 6.1 VU Mk.3 (AKA Vector unit Mk.3)
#### 7 INTERRUPT SYSTEM: when you really, really need the CPU's attention
- 7.0 How to use interrupts
- 7.1 How it works
- 7.2 Ping!
- 7.3 Interrupt Data Storage
#### 8 EXECUTION MODEL: The meat and potatoes of it all
- 8.0 main points
#### 9 ABI: Functions exist, you know!
- 9.0 Overview
- 9.1 Argument and return buffers
- 9.2 register preservation
#### 10 COMPLIANCE TESTING: How do I know I didn't screw this up?
- 10.0 Purpose
- 10.1 Testing parameters
- 10.2 Test format
- 10.3 Categories of test
- 10.4 Test outcomes
- 10.5 The actual tests
#### 11 ASSEMBLER DOCUMENTATION ‐ How do I make it do stuff?
- 11.0 assembler features
- 11.1 Assembler CLI