**MoveWord**

Operation:

Rd+1:Rd <- Rr+1:Rr

Syntax:

`Move Rd+1:Rd,Rr+1:Rr`

Opcode:

`0000 0001 dddd rrrr`

Status Reg:

`- T - S V N Z C`

`- - - - - - - -`

**Additional Notes:**

Rd must be even.

Example:

```s
Move 		r1:r0,r13:r12
Call		collision
```


