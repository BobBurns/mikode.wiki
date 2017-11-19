**BranchGrEqu**

Operation:

If S = 0 then PC <- PC + K

Syntax:

`BranchCarryClr`

Opcode:

`1111 01kk kkkk k100`

Status Reg:

`- T - S V N Z C`

`- - - - - - - -`

**Additional Notes:**

Branch if greater or Equal (Signed)

Example:

```s
BranchGrEqu loop
```