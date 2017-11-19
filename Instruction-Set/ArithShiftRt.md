**ArithShiftRt**

Operation:

Rd <- |b7| (b6 b5 b4 b3 b2 b1 b0 >> 1) -> C

Syntax:

`ArithShiftRt Rd`

Opcode:

`1001 0100 dddd 0101`

Status Reg:

`- T - S V N Z C`

`- - - x x x x x`

**Additional Notes:**

Most Significant Bit stays the same. LSb gets shifted into Carry.

Example:

```s
LoadImm      r0,0x81
ArithShiftRt r0 ; result 0x80 with carry set
```