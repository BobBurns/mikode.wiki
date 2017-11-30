**Compare**

Operation:

Rd - Rr

Syntax:

`Compare Rd,Rr `

Opcode:

`0001 0100 dddd rrrr`

Status Reg:

`- T - S V N Z C`

`- - x x x x x x`

**Additional Notes:**

Registers are not changed after instruction

Example:

```s
Compare 	r1,r12
BranchEqual	do_something ; branch if zero flag is set
```


