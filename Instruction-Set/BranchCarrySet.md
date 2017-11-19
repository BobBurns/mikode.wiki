**BranchCarrySet**

Operation:

If C = 1 then PC <- PC + K

Syntax:

`BranchCarrySet`

Opcode:

`1111 00kk kkkk k000`

Status Reg:

`- T - S V N Z C`

`- - - - - - - -`

Example:

```s
BranchCarrySet loop
```