**Move**

Operation:

Rd <- Rr

Syntax:

`Move Rd,Rr`

Opcode:

`0010 1100 dddd rrrr`

Status Reg:

`- T - S V N Z C`

`- - - - - - - -`

**Additional Notes:**

Source register Rr is unchanged

Example:

```s
Move 		r0,r12
Call		collision
```

