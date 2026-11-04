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