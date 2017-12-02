**LogicalShiftLt**

Operation:

C <- b7 Rd << 1

Syntax:

`LogicalShiftLt Rd`

Opcode:

`0000 1100 dddd dddd`

Status Reg:

`- T - S V N Z C`

`- - - x x x x x`

**Additional Notes:**

Uses Add Rd,Rd for same result

Example:

```s
LoadImm		r0,0x82
LogicalShiftLt 	r0 	; result is 0x04 in r0 and Carry Set
```




