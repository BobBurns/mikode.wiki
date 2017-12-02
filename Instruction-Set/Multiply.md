**Multiply**

Operation:

R1:R0 <- Rd * Rr

Syntax:

`Multiply Rd,Rr`

Opcode:

`1001 1100 dddd rrrr`

Status Reg:

`- T - S V N Z C`

`- - - - - - x x`

**Additional Notes:**

Operation performs 8 x 8 bit to 16 bit multiplication unsigned.
Result is stored in R1:R0

Example:

```s
LoadImm		r10,0xa0
LoadImm		r11,0x03
Multiply	r10,r11 ; result r1 = 01 r0 = e0 
```



