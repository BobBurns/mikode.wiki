**ClearBitsReg**

Operation:

Rd <- Rd &#2227 ~k

Syntax:

`ClearBitsReg Rd,k`

Opcode:

`1100 kkkk dddd kkkk`

Status Reg:

`- T - S V N Z C`

`- - - x 0 x x -`

**Additional Notes:**

Uses AndImm to clear bits in register

Example:

```s
ClearBitsReg r0,0x80
```

