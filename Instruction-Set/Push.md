**Push**

Operation:

Stack <- Rd

Syntax:

`Push Rd`

Opcode:

`1001 0010 dddd 1111`

Status Reg:

`- T - S V N Z C`

`- - - - - - - -`

**Additional Notes:**

Register is pushed onto the stack.  Stack pointer is
decremented after the operation.

Example:

```s
Push	r12
```




