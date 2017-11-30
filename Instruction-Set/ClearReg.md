**ClearReg**

Operation:

Rd <- Rd &#8891; Rd

Syntax:

`ClearReg Rd `

Opcode:

`0010 0100 dddd dddd`

Status Reg:

`- T - S V N Z C`

`- - - 0 0 0 1 -`

**Additional Notes:**

Clears all bits in register by xor with itself


Example:

```s
ClearReg r0 ;set all bits to zero in r0
```



