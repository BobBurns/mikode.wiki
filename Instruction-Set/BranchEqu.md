**BranchEqu**

Operation:

If Z = 1 then PC <- PC + K

Syntax:

`BranchEqu`

Opcode:

`1111 00kk kkkk k001`

Status Reg:

`- T - S V N Z C`

`- - - - - - - -`

Example:

```s
BranchEqu loop
```