**StoreIndX**

Operation:

(1) (X) <- Rr
(2) (X) <- Rr  X++
(3) X--  (X) <- Rr

Syntax:

`StoreIndX 	X,Rr`
`StoreIndX	X+,Rr`
`StoreIndX 	-X,Rr`

Opcode:

(1) `1001 0010 rrrr 1100`
(2) `1001 0010 rrrr 1101`
(3) `1001 0010 rrrr 1110`

Status Reg:

`- T - S V N Z C`

`- - - - - - - -`

**Additional Notes:**

This operation stores register value into address
pointed to by X (registers r13:r12). The operation can post 
increment or pre increment the X registers.


Example:

```s
StoreIndX	X+,r0 	; store contents of r0 into address
			; pointed to by X
Compare		r0,r1
```




