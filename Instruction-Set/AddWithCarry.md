**AddWithCarry**

Rd <- Rd + Rr + C

Syntax:

`AddWithCarry Rd,Rr`

Opcode:

`0001 1100 dddd rrrr`

Status Reg:

`- T - S V N Z C`

`- - - x x x x x`

Example:

```s
; add 16bit values 0x0240 0x00f0
LoadImm      r10,0x40
LoadImm      r11,0x02
LoadImm      r12,0xf0
LoadImm      r13,0x00
Add          r10,r12
AddWithCarry r11,13
```
