**LoadIndY**

Operation:

(1) Rd <- Y
(2) Rd <- Y  Y++
(3) Y--  Rd <- Y

Syntax:

`LoadIndY Rd,Y`
`LoadIndY Rd,Y+`
`LoadIndY Rd,-Y`

Opcode:

(1) `1001 0000 dddd 1000`
(2) `1001 0000 dddd 1001`
(3) `1001 0000 dddd 1010`

Status Reg:

`- T - S V N Z C`

`- - - - - - - -`

**Additional Notes:**

This operation loads register with value pointed to 
by Y (registers r15:r14). The operation can post 
increment or pre increment the Y registers.


Example:

```s
LoadIndY	r0,Y+ 	; load r0 with value pointed to by r15:r14
Compare		r0,r1
```




