**BranchCarryClr**

Operation:

If C = 0 then PC <- PC + K

Syntax:

`BranchCarryClr`

Opcode:

`1111 01kk kkkk k000`

Status Reg:

`- T - S V N Z C`

`- - - - - - - -`

Example:

```s
BranchCarryClr loop
```