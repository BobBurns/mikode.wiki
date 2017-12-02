**LoadIndX**

Operation:

(1) Rd <- X
(2) Rd <- X  X++
(3) X--  Rd <- X

Syntax:

`LoadIndX Rd,X`
`LoadIndX Rd,X+`
`LoadIndX Rd,-X`

Opcode:

(1) `1001 0000 dddd 1100`
(2) `1001 0000 dddd 1101`
(3) `1001 0000 dddd 1110`

Status Reg:

`- T - S V N Z C`

`- - - - - - - -`

**Additional Notes:**

This operation loads register with value pointed to 
by X (registers r13:r12). The operation can post 
increment or pre increment the X registers.


Example:

```s
LoadIndX	r0,X+ 	; load r0 with value pointed to by r13:r12
Compare		r0,r1
```



