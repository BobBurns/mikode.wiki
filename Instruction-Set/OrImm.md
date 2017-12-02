**OrImm**

Operation:

Rd <- Rd &#8744 K

Syntax:

`OrImm Rd,K`

Opcode:

`0110 KKKK dddd KKKK`

Status Reg:

`- T - S V N Z C`

`- - - x 0 x x -`

Example:

```s
LoadImm	r0,0x06
OrImm 	r0,0x03 ; result r0 = 0x07
```


