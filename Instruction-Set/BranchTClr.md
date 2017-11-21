**BranchTClr**

Operation:

If T = 0 then PC <- PC + K

Syntax:

`BranchTClr`

Opcode:

`1111 01kk kkkk k110`

Status Reg:

`- T - S V N Z C`

`- - - - - - - -`

**Additional Notes:**

Branch if T flag is cleared. 

Example:

```s
BranchTClr loop
```



