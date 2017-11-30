**CompareCarry**

Operation:

Rd - Rr - C

Syntax:

`CompareCarry Rd,Rr `

Opcode:

`0000 0100 dddd rrrr`

Status Reg:

`- T - S V N Z C`

`- - - x x x x x`

**Additional Notes:**

Like Compare but includes value of previous carry

Example:

```s
CompareCarry 	r11,r12
BranchNotEqu	do_someth	; branch if Zero cleared
```


