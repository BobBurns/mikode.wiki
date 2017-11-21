**BranchMinus**

Operation:

If N = 1 then PC <- PC + K

Syntax:

`BranchMinus`

Opcode:

`1111 00kk kkkk k010`

Status Reg:

`- T - S V N Z C`

`- - - - - - - -`

**Additional Notes:**

Branch if Negative flag is set

Example:

```s
BranchMinus loop
```
