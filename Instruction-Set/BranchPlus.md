**BranchPlus**

Operation:

If N = 0 then PC <- PC + K

Syntax:

`BranchPlus`

Opcode:

`1111 01kk kkkk k010`

Status Reg:

`- T - S V N Z C`

`- - - - - - - -`

**Additional Notes:**

Branch if Negative flag is cleared

Example:

```s
BranchPlus loop
```

