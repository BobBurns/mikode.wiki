**AndImm**

Operation:

Rd <- Rd ∧ K

Syntax:

`And Rd,K`

Opcode:

`0111 KKKK dddd KKKK`

Status Reg:

`- T - S V N Z C`

`- - - x 0 x x -`

Example:

```s
LoadImm r0,0x02
AndImm  r0,0x08
```