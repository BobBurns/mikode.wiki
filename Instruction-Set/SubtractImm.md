**SubtractImm**

Rd <- Rd - K

Syntax:

`SubtractImm Rd,K`

Opcode:

`0101 KKKK dddd KKKK`

Status Reg:

`- T - S V N Z C`

`- - - x x x x x`

Example:

```s
; subtract immediate value from r10
LoadImm      	r10,0x10 ; low byte	
SubtractImm 	r11,0xf0 ; result  r10=20 carry clear
```



