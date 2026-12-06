#### 9.0 Overview
in-line with the main philosophy, the ABI is very simplistic and permissive. It does not ask the programmer much. But it provides a simple way for functions to be able to communicate
#### 9.1 Argument and return buffers
under this convention, you place your arguments into an argument buffer, your returns in a return buffer, and grab a pointer to both in your registers ( both buffers must remain valid throughout the function. Caller must allocate and manage these). Should the callee need to know how much argument data there is, place it IN THE ARGUMENT DATA ITSELF, then callee can look for said data. 
```
MEMORY
Arg0: Argument 0 ; first word of argument data
Argument 1 ; argument data may be any number of words
Argument 2 
... and so on
Ret0: Return 0 ;first word of return data 
Return 1
Return 2
... and so on
REGISTERS
R00: Arg0 Bank 
R01: Arg0 Base
M$[R00:R01]: Address of Arg0
R02: Ret0 Bank
R03: Ret0 Base
M$[R02:R03]: Address of Ret0
```
R00 -R03 are by no means the required registers, but they serve as an illustrative example. 
Note: For smaller functions, it may be an acceptable optimization to use registers instead.
#### 9.2 Register preservation
we do not consider any particular registers "must save" or "for scratch". Save what you want to guarantee won't get clobbered. 

#### 9.3 Full ABI
RR32X ABI:
&#x20;char: 8 bits (Unsigned by default, signed char needs explicit handling)\
bool: 1 byte ( == 0: false, != 0: true ) 
short: 16 bits
int: 32 bits
long: 32 bits
long long: 64 bits
Endianness: Big-endian only
Alignment: Not required. 
Struct packing:
Members to be placed in declaration order. Struct size is the exact sum of member sizes (Rounded up to the nearest 32-bit word) 
Stack layout:
Stack not mandated to exist (Return address stack is internal. No memory beyond the call and return instruction are required)
Nested structs: All rounded to these word boundaries. 
Register usage:
All registers are available for any purpose. Simply save as needed, though caller is responsible for saving important registers. (Why does this not say "save everything"? Because that's dumb. Nobody would use this machine if it had to save all the registers. So this way, just save important values)\
Returns: The existing convention supports aggregate returns, even in it's stock configuration.
arguments arrive in an argument buffer (caller passes the function a pointer to the argument buffer)
returns go in a return buffer (caller passes a pointer to a return buffer, callee writes return data to it, buffers are allowed to, but not encouraged to, overlap, callee can write to argument buffer) 
ARGUMENT BUFFERS:OWNED AND ALLOCATED BY CALLER OR ALLOCATED AT ASSEMBLE-TIME.
RETURN BUFFER:ALLOCATED EITHER BY CALLER OR AT ASSEMBLE TIME. SIZE APPROPRIATELY TO FUNCTION RETURN VALUE. 
DO NOT ALLOCATE A RETURN BUFFER IF FUNCTION IS `void`
DO NOT ALLOCATE A ARGUMENT BUFFER IF FUNCTION TAKES NO ARGUMENTS. 
Though suboptimal, for simplicity sake, just use the buffers. 
Integer representation: two's complement
Variadics: Buffer system naturally supports that. (Also pass the number of arguments, and a format specifier. ) 
Function pointers: No separate representation. Just standard or extended pointers. Can use either. 
STANDARD POINTER: 32 bits
EXTENDED POINTER: 64 bits

sizeof(*void): STANDARD POINTER (enough for most workloads)



Floating point: Natively supports single-precision floating point. (IEEE Binary32) 
Doubles: IEEE Binary64 (Not supported natively in hardware. An extension may add it though. Software emulation can help.)

Argbuffer layout: Same order as function definition, padded appropriately.
Pointer arithmetic is in WORDS. (use BYTESEL to extract individual bytes)

Stack unwinding: runtime extension
Note: No separate float registers. You can pack floats among their integer counterparts.