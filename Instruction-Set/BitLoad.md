**BitLoad**

Operation:

Rd(b) <- T

Syntax:

`BitLoad Rd,b`

Opcode:

`1111 1000 dddd 0bbb`

Status Reg:

`- T - S V N Z C`

`- - - - - - - -`

**Additional Notes:**

Bit Load from the Transfer Flag to a bit in register


Example:

```s
SetTranF
BitLoad r0,5 ; will set bit 5 in Register 0
```