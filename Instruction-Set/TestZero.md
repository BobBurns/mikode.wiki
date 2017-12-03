**TestZero**

Rd <- Rd ∧ Rd

Syntax:

`TestZero Rd`

Opcode:

`0010 0000 dddd dddd`

Status Reg:

`- T - S V N Z C`

`- - - x 0 x x -`

**Additional Notes:**

This operation uses And to test for zero.

Example:

```s
TestZero	r11
BranchEqu	collision
```

