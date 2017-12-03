**SubtractWithC**

Rd <- Rd - Rr - C

Syntax:

`SubtractWithC Rd,Rr`

Opcode:

`0000 1000 dddd rrrr`

Status Reg:

`- T - S V N Z C`

`- - - x x x x x`

Example:

```s
; subtract 16bit values 0x00f0 from 0x0210  
LoadImm      	r10,0x10 ; low byte	
LoadImm      	r11,0x02 ; high byte
LoadImm      	r12,0xf0 ; low byte
LoadImm      	r13,0x00 ; high byte
Subtract     	r10,r12
SubtractWithC 	r11,r13 ; result  r10=20 r11=01 
```

