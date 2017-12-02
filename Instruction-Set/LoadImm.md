**LoadImm**

Operation:

Rd <- K

Syntax:

`LoadImm Rd,K`

Opcode:

`1110 KKKK dddd KKKK`

Status Reg:

`- T - S V N Z C`

`- - - - - - - -`

**Additional Notes:**

This operation loads register with value K

Example:

```s
LoadImm		r0,0xff+ 	; load r0 with value 0xff
Compare		r0,r1
BranchEqu	loop		
```





