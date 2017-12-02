**RotateRight.md**

Operation:

b7 <- C Rd >> 1 C <- b0

Syntax:

`RotateRight Rd`

Opcode:

`1001 0100 dddd 0111`

Status Reg:

`- T - S V N Z C`

`- - - x x x x x`

**Additional Notes:**

Carry flag shifted into bit 0 and bit 7 shifted into Carry flag.
This op uses ADC Rd,Rd

Example:

```s
LoadImm		r12,0x01
SetCarryF
RotateRight	r12 ; result r12 = 0x80 with carry flag set
```


