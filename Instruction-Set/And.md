**And**

Operation:

Rd <- Rd ∧ Rr

Syntax:

`And Rd,Rr`

Opcode:

`0010 0000 dddd rrrr`

Status Reg:

`- T - S V N Z C`

`- - - x 0 x x -`

Example:

```s
LoadImm  r0,0x02
LoadImm  r1,0x06
And      r0,r1
```