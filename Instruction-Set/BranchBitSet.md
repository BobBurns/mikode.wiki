**BranchBitSet**

Operation:

If SREG(b) = 1 then PC <- PC + K

Syntax:

`BranchBitClr`

Opcode:

`1111 00kk kkkk kbbb`

Status Reg:

`- T - S V N Z C`

`- - - - - - - -`

Example:

```s
BranchBitSet loop
```