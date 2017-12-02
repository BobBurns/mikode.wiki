**SetBitsReg**

Operation:

Rd <- Rd &#8744 k

Syntax:

`SetBitsReg Rd,k`

Opcode:

`0110 KKKK dddd KKKK`

Status Reg:

`- T - S V N Z C`

`- - - x 0 x x -`

**Additional Notes:**


Example:

```s
SetBitsReg r0,0x80 ; set bit 7
```


