**BranchNotEqu**

Operation:

If Z = 0 then PC <- PC + K

Syntax:

`BranchNotEqu`

Opcode:

`1111 01kk kkkk k001`

Status Reg:

`- T - S V N Z C`

`- - - - - - - -`

**Additional Notes:**

Branch if Zero flag is cleared

Example:

```s
BranchNotEqu loop
```
