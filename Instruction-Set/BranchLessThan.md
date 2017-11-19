**BranchLessThan**

Operation:

If S = 1 then PC <- PC + K

Syntax:

`BranchLessThan`

Opcode:

`1111 01kk kkkk k100`

Status Reg:

`- T - S V N Z C`

`- - - - - - - -`

**Additional Notes:**

Branch if less than (signed).

Example:

```s
BranchLessThan loop
```