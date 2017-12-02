**Or**

Operation:

Rd <- Rd &#8744 Rr

Syntax:

`Or Rd,Rr`

Opcode:

`0010 1000 dddd rrrr`

Status Reg:

`- T - S V N Z C`

`- - - x 0 x x -`

Example:

```s
LoadImm  r0,0x03
LoadImm  r1,0x06
Or      r0,r1 ; result r0 = 0x07
```

