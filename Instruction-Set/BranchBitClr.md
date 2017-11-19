**BranchBitClr**

Operation:

If SREG(b) = 0 then PC <- PC + K

Syntax:

`BranchBitClr`

Opcode:

`1111 01kk kkkk kbbb`

Status Reg:

`- T - S V N Z C`

`- - - - - - - -`

Example:

```s
BranchBitClr loop
```