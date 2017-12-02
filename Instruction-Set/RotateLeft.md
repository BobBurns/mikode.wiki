**RotateLeft.md**

Operation:

C <- b7 Rd << 1 b0 <- C

Syntax:

`RotateLeft Rd`

Opcode:

`0001 1100 dddd dddd`

Status Reg:

`- T - S V N Z C`

`- - - x x x x x`

**Additional Notes:**

Carry flag shifted into bit 0 and bit 7 shifted into Carry flag.
This op uses ADC Rd,Rd

Example:

```s
LoadImm		r12,0x80
SetCarryF
RotateLeft	r12 ; result r12 = 0x01 with carry flag set
```

