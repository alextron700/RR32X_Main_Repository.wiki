#### 6.0 DMA Mk.2
N.B: Both of these units are asynchronous. you can do other work while these do their thing, and have them both running at the same time.
 Guaranteed same logic as memmove. (But word-based instead of byte-based). 
 ADDRESS[i] = BASE + (i * STRIDE)
 Final Address: (BANK << 32) | ADDRESS.
 if count is initialized to zero, DMA completes immediately. 
 NOTE: these Bank registers will increment if the base overflows
Direct Memory Access Is controlled by seven registers:
```
SOURCE STRIDE
SOURCE BASE
SOURCE BANK

DESTINATION STRIDE
DESTINATION BASE
DESTINATION BANK

COUNT
```
Their functionality should be obvious from their naming. The register values are treated as a snapshot.
#### 6.1 VU Mk.3 (AKA Vector unit Mk.3)
this thing's whole flow is bulk arithmetic. Capacity is implementation-defined. Implementations encouraged to provide at least 256 entries. This unit must be able to run while the main CPU does something else. Issuing new orders  while the vector unit operates is PROHIBITED. (Will ignore new orders.)(Applies to every operation in this section, except GETGO). if count is 0, VU operation completes immediately.
Address[i] = base + (i * stride)
Final Address: (BANK << 32) | ADDRESS
NOTE: these Bank registers will increment if the base overflows
Vector Unit has these registers:
```
STRIDE
BASE
BANK
COUNT
OPERATION SELECT
VECTOR ACCUMULATOR
GO - if VU is working or not
```
 Pretty minimal here, but it's important that we cover these. The register values are treated as a snapshot (except VECTOR ACCUMULATOR).