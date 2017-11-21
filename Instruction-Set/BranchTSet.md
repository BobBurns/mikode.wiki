**BranchTSet**

Operation:

If T = 1 then PC <- PC + K

Syntax:

`BranchTClr`

Opcode:

`1111 00kk kkkk k110`

Status Reg:

`- T - S V N Z C`

`- - - - - - - -`

**Additional Notes:**

Branch if T flag is set. 

Example:

```s
BranchTSet loop
```




