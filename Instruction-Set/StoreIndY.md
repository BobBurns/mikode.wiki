**StoreIndY**

Operation:

(1) (Y) <- Rr
(2) (Y) <- Rr  X++
(3) Y--  (Y) <- Rr

Syntax:

`StoreIndX 	Y,Rr`
`StoreIndX	Y+,Rr`
`StoreIndX 	-Y,Rr`

Opcode:

(1) `1001 0010 rrrr 1000`
(2) `1001 0010 rrrr 1001`
(3) `1001 0010 rrrr 1010`

Status Reg:

`- T - S V N Z C`

`- - - - - - - -`

**Additional Notes:**

This operation stores register value into address
pointed to by Y (registers r15:r14). The operation can post 
increment or pre increment the Y registers.


Example:

```s
StoreIndY	Y+,r0 	; store contents of r0 into address
			; pointed to by Y
Compare		r0,r1
BranchEqu	collision
```

