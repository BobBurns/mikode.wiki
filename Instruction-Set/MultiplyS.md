**MultiplyS**

Operation:

R1:R0 <- Rd (Signed) * Rr (Signed)

Syntax:

`Multiply Rd,Rr`

Opcode:

`1001 1100 dddd rrrr`

Status Reg:

`- T - S V N Z C`

`- - - - - - x x`

**Additional Notes:**

Operation performs 8 x 8 bit to 16 bit multiplication signed.
Result is stored in R1:R0

Example:

```s
LoadImm		r10,0xff
LoadImm		r11,0x03
MultiplyS	r10,r11 ; result r1 = 0xff r0 = 0xfd 
```
