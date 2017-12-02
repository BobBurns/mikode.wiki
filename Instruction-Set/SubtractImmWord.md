**SubtractImmWord**

Rd+1:Rd <- Rd+1:Rd - K

Syntax:

`SubtractImmWord Rd+1:Rd,K`

Opcode:

`1001 0111 KKdd KKKK`

Status Reg:

`- T - S V N Z C`

`- - - x x x x x`

**Additional Notes:**

Immediate value cannot be greater than 63

Example:

```s
; subtract immediate value from r10
LoadImm      	r10,0x10 ; low byte	
LoadImm		r11,0x02
SubtractImmWord r11:r10,0x20 ; result  r10=f0 r11=0x01
```



