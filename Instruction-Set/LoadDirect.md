**LoadDirect**

Operation:

Rd <- (k)

Syntax:

`LoadDirect Rd,k`

Opcode:

`1001 0000 dddd 0000`
`kkkk kkkk kkkk kkkk`

Status Reg:

`- T - S V N Z C`

`- - - - - - - -`

**Additional Notes:**

This operation loads register with value
pointed to by k. This is a 32 bit operation. 

Example:

```s
LoadDirect	r0,data 	; load r0 with value at data
Compare		r0,r1
BranchEqu	loop		
```

