**BranchOverClr**

Operation:

If V = 0 then PC <- PC + K

Syntax:

`BranchOverClr`

Opcode:

`1111 01kk kkkk k011`

Status Reg:

`- T - S V N Z C`

`- - - - - - - -`

**Additional Notes:**

Branch if Overflow flag is clear. 

Example:

```s
BranchOverClr loop
```





