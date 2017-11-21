**BranchOverSet**

Operation:

If V = 1 then PC <- PC + K

Syntax:

`BranchOverSet`

Opcode:

`1111 00kk kkkk k011`

Status Reg:

`- T - S V N Z C`

`- - - - - - - -`

**Additional Notes:**

Branch if Overflow flag is set. 

Example:

```s
BranchOverSet loop
```

