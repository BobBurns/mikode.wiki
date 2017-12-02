**LogicalShiftRt**

Operation:

C <- b0 Rd >> 1

Syntax:

`LogicalShiftRt Rd`

Opcode:

`1001 0100 dddd 0110`

Status Reg:

`- T - S V N Z C`

`- - - x x x x x`

**Additional Notes:**


Example:

```s
LoadImm		r0,0x23
LogicalShiftRt 	r0 	; result is 0x11 in r0 and Carry Set
```



